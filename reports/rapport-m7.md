# Rapport — Lab 7 : monitoring du modèle de scoring

Binôme : mochrak / Malek-Mallat · cluster kind `mlops-lab` · 1er janvier 2027

## 1. Architecture déployée

```
                 Argo CD (GitOps, Lab 6) ── applique k8s/overlays/{staging,prod}
                          │
                          ▼
  traffic.py ──► Kourier :30080 ──► InferenceService scoring-model (KServe / Knative)
                                     révisions predictor-0000N (stable / canary)
                                     API FastAPI 2.1.10 : /predict, /metrics
                                     │                         │
                          /metrics   │                         │ stdout : 1 ligne JSON
                       (PodMonitor,  │                         │ par prédiction
                        port 8000,   ▼                         ▼
                        label revision)                  Alloy ──► Loki (72 h)
                          Prometheus ◄── Pushgateway ◄──┐        │
                           │   │                        │        │ LogQL (1 h de demandes)
           règles scoring.*│   │ PromQL                 │        ▼
                           ▼   ▼                   CronJob scoring-drift (*/15 min, Evidently PSI)
                Alertmanager   Grafana                  │  référence : train.csv versionné par DVC (S3)
                    │          (scoring-overview,       │  rapport HTML : s3://monitoring/drift-reports/
                    ▼           ConfigMap versionnée)   │
          « Slack » (webhook.site)                      └─► (depuis le poste) webhook CT :8095 (Lab 6)
                                                              └─► run KFP ct-pipeline ─► gate ─► GitOps
  canary_analysis.py ── PromQL par révision ──► décision ──► commit gitops(prod) ──► Argo CD
```

- **Instrumentation** : l'API expose `/metrics` (prometheus-client) ; le PodMonitor `scoring-api`
  scrape directement les pods (le Service Knative n'expose que le queue-proxy) et ajoute les labels
  `revision` et `isvc` à toutes les séries.
- **Logs** : Alloy lit les logs de tous les pods via l'API Kubernetes et les envoie à Loki.
  Les prédictions journalisées sont des données personnelles : rétention de 72 h.
- **Drift** : le CronJob compare les demandes réelles (Loki) aux données d'entraînement et pousse
  ses métriques au Pushgateway, car un job de quelques secondes ne peut pas être scrapé.

## 2. Instrumentation et dashboard

| Métrique | Type | Labels (hors revision/isvc/pod) | Question à laquelle elle répond |
|---|---|---|---|
| `http_requests_total` | compteur | handler, méthode, code | Combien de requêtes, et combien en erreur 5xx ? (trafic, disponibilité) |
| `ml_inference_latency_seconds` | histogramme | — | Le modèle répond-il assez vite ? (P95 / P99) |
| `ml_predictions_total` | compteur | outcome | Combien d'acceptations et de refus ? |
| `ml_prediction_score` | histogramme | — | La distribution des probabilités change-t-elle ? |
| `ml_predictions_by_group_total` | compteur | attribut sensible, groupe, outcome | Le taux de refus diffère-t-il selon les groupes (âge, sexe, travailleur étranger) ? |
| `ml_model_info` | jauge (info) | api_version, model, model_version, threshold | Quelle version du code et du modèle est servie, avec quel seuil ? |

Les labels restent **bornés** (pas d'identifiant client ni de montant en label) pour ne pas
exploser le nombre de séries.

**Trafic normal** (20 req/s, lignes réelles de `test.csv`) :

![Dashboard en trafic normal](../docs/captures/m7-dashboard-normal.png)

- environ 20 req/s sur une seule révision ; latence P95 ≈ 4,8 ms ; taux de succès 100 % ;
- taux de décisions « bad » (refus) ≈ 58 à 60 % ; score médian ≈ 0,40 ;
- drift (PSI) : 0/20 variable en dérive ; la plus instable est `credit_amount` (PSI 0,140),
  sous le seuil de 0,25 ;
- taux de refus par groupe sensible : moins de 25 ans **69,6 %** contre 56,2 % pour les 25 ans
  et plus ; `personal_status = female…` **71,2 %** contre 51,6 % pour `male single` ;
  `foreign_worker = no` 35,5 % contre 59,6 % pour `yes`. Ces écarts seront analysés au Lab 8
  (fairness).

![Taux de refus par groupe sensible et rangée Drift en trafic normal](../docs/captures/m7-dashboard-groupes-drift.png)

**Pendant le drift** :

![Dashboard pendant le drift](../docs/captures/m7-dashboard-drift.png)

- PSI de `age` et `credit_amount` en rouge, 2/20 variables en dérive ;
- taux de refus en hausse (≈ 67 %), heatmap des scores décalée vers le haut.

## 3. Alertes

| Alerte | Condition (PromQL) | Sévérité | Runbook |
|---|---|---|---|
| ScoringHighLatency | `scoring:latency_p95:5m{namespace="scoring"} > 0.2` pendant 5 min | warning | `monitoring/runbooks.md#scoringhighlatency` |
| ScoringErrorBudgetBurn | ratio 5xx > 14,4 × 0,5 % sur 1 h **et** 5 min, ou > 6 × 0,5 % sur 6 h **et** 30 min, pendant 2 min | critical | `#scoringerrorbudgetburn` |
| ScoringDataDrift | `ml_drift_detected == 1` (× `ml_drift_share`) pendant 5 min | warning (`ct_trigger="true"`) | `#scoringdatadrift` |
| ScoringPositiveRateShift | \|taux de refus 5 min − taux 6 h\| > 0,10 avec du trafic, pendant 5 min | warning | `#scoringpositiverateshift` |
| ScoringNoReplicaAvailable | aucune réplique disponible en prod pendant 2 min | critical | `#scoringnoreplicaavailable` |
| ScoringDriftJobStale | `time() - push_time_seconds{job="scoring-drift"} > 2700` pendant 5 min | warning | `#scoringdriftjobstale` |

Routage (AlertmanagerConfig `scoring-slack`) : équipe `ml-platform` → receiver `slack-ml`
(`#ml-alerts`), sévérité `critical` → `slack-ml-critical`. L'URL du webhook est dans le Secret
`slack-webhook`, jamais dans Git. Test de la route : `[FIRING] ScoringTestSlack3` reçu par
webhook.site (user-agent `Alertmanager/0.34.1`).

**Pourquoi un burn rate plutôt qu'un seuil brut ?** Le SLO vise 99,5 % de requêtes `/predict`
sans 5xx sur 30 jours, soit un budget de 0,5 % d'erreurs. Un seuil brut (« plus de 1 %
d'erreurs ») réveille l'astreinte pour un pic d'une minute sans conséquence sur le SLO. Le burn
rate mesure la vitesse à laquelle le budget est consommé : à 14,4×, 2 % du budget mensuel part en
une heure, ce qui justifie une alerte critique. La double fenêtre (1 h **et** 5 min) confirme
que le problème est durable et encore en cours : l'alerte s'éteint vite une fois l'incident fini.

## 4. Démo drift → alerte → ré-entraînement

Scénario : une campagne attire des demandeurs plus jeunes qui empruntent plus (âge × 0,6,
montant × 2,5), 20 req/s pendant 20 minutes.

| Horodatage (heure locale) | Événement |
|---|---|
| 18:23:05 | début du trafic dérivé (`--mode drift --drift age=0.6 --drift credit_amount=2.5`) |
| 18:30 | CronJob planifié `scoring-drift-29980410` : dérive détectée sans intervention humaine |
| 18:31:27 | `ScoringDataDrift` passe `pending` (une alerte pour `age`, une pour `credit_amount`) |
| 18:34:48 | job manuel `manual-run-2` : `age` PSI **4,218**, `credit_amount` PSI **1,397**, 18 autres variables < 0,1 ; **2/20 variables en dérive (part 0,10)** |
| 18:36:42 | `ScoringDataDrift` **firing**, notification `[FIRING:2] ScoringDataDrift` reçue (webhook.site), avec le lien du runbook |
| 18:38:56 | calcul relancé depuis le poste : webhook CT → **HTTP 202**, run_id `59f9f0b9-4fe5-45a9-af09-ec6d86576c3b` |
| 18:39:29 | run KFP `ct-evidently-drift-20270101-183926` démarré (expérience `scoring-ct`) |
| 18:43 | fin du trafic dérivé : 23 408 demandes, 0 erreur, 67,6 % de « bad », score moyen 0,486 |
| 18:52:22 | run **SUCCEEDED** ; gate de promotion : **version 15 REFUSÉE** |

Délais : détection automatique environ 7 min après le début du drift, notification environ
14 min après. Ils viennent de la fréquence du CronJob (15 min) et du `for: 5m` de l'alerte, qui
évite les faux positifs.

Rapport Evidently : `s3://monitoring/drift-reports/drift-20270101T173507Z.html`.

![Notification ScoringDataDrift](../docs/captures/m7-webhook-drift.png)

**Décision de la gate :**

| Modèle | roc_auc | Coût métier | Règle roc_auc ≥ 0,7 | Règle coût ≤ champion |
|---|---|---|---|---|
| challenger v15 | 0,8094 | 108 | OK | **ÉCHEC** |
| champion v14 | 0,8026 | 105 | — | — |

![Gate v15 refusée](../docs/captures/m7-gate-v15.png)

Analyse :

- La gate fait passer le **coût métier** avant le roc_auc : v15 classe un peu mieux mais coûte
  plus cher, elle est donc refusée et v14 reste en production. C'est le rôle d'une gate.
- v15 obtient **exactement** les métriques du v13 du Lab 6 (0,8094 et 108). Le ré-entraînement a
  utilisé les **mêmes données étiquetées** (`train.csv`) et les mêmes paramètres : l'entraînement
  est déterministe et reproduit le même modèle. Les demandes dérivées n'ont pas encore de
  **label réel** (on ne sait pas si ces emprunteurs rembourseront). Un ré-entraînement ne sert
  donc à rien sans nouvelles données étiquetées.
- `ScoringPositiveRateShift` ne s'est **pas** déclenchée : le taux de refus est passé d'environ
  58 % à 67 % (≈ +9 points), sous le seuil de 10 points. Le drift des données était massif (PSI
  > 4), mais son effet sur les décisions est resté modéré.
- Écart avec l'énoncé : il annonçait un taux de refus de 78 à 80 % ; notre modèle v14 réagit
  moins fort à ce scénario.

## 5. Analyse du canary

**Préparation.** La gate ayant refusé v15, il n'y avait pas de nouvelle image : la staging
servait la même image que la prod (2.1.10). Un premier `deploy --canary 10` n'a créé **aucune
nouvelle révision** et a réparti le trafic entre les deux révisions existantes (90 % sur
`00006`, l'ancienne 2.1.8 sans `/metrics`). Nous avons aussitôt rétabli 100 % sur `00007`
(commit `cc882a1`), puis publié la **même image** sous un autre nom
(`localhost:5001/scoring-api:2.1.10-canary`) pour obtenir une vraie révision `00008` : même
modèle v14 et même seuil des deux côtés.

**Promotion (10 % → 50 % → 100 %).** Stable `scoring-model-predictor-00007`, canary
`scoring-model-predictor-00008`, fenêtre de 5 min.

| Garde-fou | Palier 10 % (19:16:22) | Palier 50 % (19:19:52) | Limite |
|---|---|---|---|
| observabilité | PASS (up=1) | PASS (up=1) | canary scrapé |
| volume | PASS : stable 5 679 / canary 357 | PASS : stable 4 348 / canary 1 633 | ≥ 100 requêtes |
| erreurs | PASS : 0,00 % / 0,00 % | PASS : 0,00 % / 0,00 % | ≤ max(1 %, 2 × stable) |
| latence P95 | PASS : 4,8 ms / 4,8 ms | PASS : 4,8 ms / 4,8 ms | ≤ 30 ms |
| scores (PSI) | PASS : 0,071 | PASS : 0,011 | < 0,25 |
| décisions | PASS : 61,4 % vs 58,3 % (+3,0) | PASS : 59,1 % vs 58,8 % (+0,2) | ±10 points |
| **Décision** | **CONTINUE → canary 50** | **PROMOTE** | |

Commits appliqués par `canary_analysis.py --apply --push` : `4408e6c` (canary 10 %),
`5af91a7` (canary 50 %), `f639ed2` (promote 100 %). À 50 %, le canary reçoit quatre fois plus
de requêtes et l'écart avec la stable disparaît presque (PSI 0,011, +0,2 point) : les écarts du
palier 10 % venaient de la taille de l'échantillon, pas du modèle.

**Canary défectueux (rollback).** Déploiement par erreur de l'image du Lab 5
(`localhost:5001/scoring-api:2.0.0`, sans `/metrics`) en canary 10 % (commit `e698a37`) :

| Garde-fou | Statut | Détail |
|---|---|---|
| observabilité | **FAIL** | canary non scrapé (up=0) : /metrics absent ou en erreur |
| volume | WAIT | stable 6 092 / canary 0 requêtes /predict |
| erreurs | WAIT | 5xx canary 0,00 % (stable 0,00 %) |
| latence | WAIT | P95 indisponible |
| scores | WAIT | histogramme des scores indisponible |
| décisions | WAIT | aucune décision sur une des révisions |

Décision **ROLLBACK** à 19:24:59 (code retour **1**, utilisable en CI), commit `3d2e281` :
100 % du trafic revient sur la révision stable `00008`, encore chaude. L'outil n'a pas modifié
l'alias `@champion` (le canary servait le modèle v12, différent du champion v14). La mauvaise
version n'a reçu que 10 % du trafic pendant environ 3 minutes.

**État final.** Redéploiement de l'image de staging à 100 % (commit `ef03d73`) :

```
NAME            READY   PREV   LATEST   LATESTREADYREVISION
scoring-model   True           100      scoring-model-predictor-00010
prod : ghcr.io/mochrak/mlops-cours-2026/scoring-api:2.1.10 · servi : version 2.1.10, modèle 14
```

Traces écrites : `reports/m7/canary-analysis-promote.md` (promotion) et
`reports/m7/canary-analysis.{md,json}` (rollback).

## 6. Améliorations à prévoir

1. **Fenêtres de burn rate réalistes** : nos fenêtres (5 min à 6 h) sont adaptées à un cluster
   de TP. En production, calculer le budget sur 30 jours glissants et générer les règles avec un
   outil comme Sloth ou Pyrra.
2. **Ré-entraînement automatique dans le cluster** : faire tourner le service CT dans le cluster
   et le brancher sur Alertmanager (`webhookConfigs` sur `ct_trigger="true"`), au lieu de
   relancer le calcul depuis le poste. Une alerte mise en silence suspendrait aussi le
   ré-entraînement.
3. **Labels réels retardés** : joindre les remboursements réels (connus des mois plus tard) aux
   prédictions journalisées, pour mesurer la vraie performance et ré-entraîner sur de nouvelles
   données. Notre démo le montre : sans nouveaux labels, la gate refuse un modèle identique.
4. **Dashboards par équipe** : une vue SLO pour l'exploitation, une vue modèle et fairness pour
   les data scientists et la conformité (taux de refus par groupe sensible, Lab 8).
5. **Journaux et données personnelles** : garder la rétention de 72 h, pseudonymiser ou retirer
   les champs les plus sensibles des lignes journalisées, et documenter l'accès à Loki.
6. **Canary plus long et automatique** : garder chaque palier des heures sur le vrai trafic, et
   confier l'analyse à Flagger ou aux `AnalysisTemplate` d'Argo Rollouts.
7. **Stabilité de Grafana** : fixer requests et limites CPU de Grafana dans
   `values-monitoring.yaml` (voir l'incident ci-dessous).

### Incidents rencontrés

| Incident | Cause | Solution |
|---|---|---|
| Interfaces inaccessibles depuis Windows (`localhost:9090`, `:3000`) | tunnels `kubectl port-forward` qui s'arrêtent ou ports interceptés côté Windows | tunnels sur d'autres ports (9095, 3005, 8082), relancés en boucle (`while true; do … port-forward …; sleep 2; done`) |
| Grafana à 4 à 10 cœurs de CPU, pod 2/3, redémarrages | boucle interne non identifiée (hors utilisation), qui saturait le nœud `worker2` | `rollout restart`, puis limite CPU à 1 cœur (`kubectl set resources`, correctif à chaud à reporter dans les values) |
| `docker build` : `error getting credentials` | WSL n'arrivait plus à lancer le programme Windows `docker-credential-desktop.exe` (délai dépassé) | suppression de `credsStore` dans `~/.docker/config.json` (images publiques : aucun identifiant nécessaire) |
| Alerte de test non reçue (`Notify for alerts failed`) | l'intégration Slack d'Alertmanager exige la réponse `ok` ; webhook.site renvoyait sa page HTML | réponse de webhook.site configurée à `ok` (text/plain) |
| Canary sans nouvelle révision | même image en staging et en prod après le refus de la gate | image jumelle `2.1.10-canary` dans le registry local (section 5) |
