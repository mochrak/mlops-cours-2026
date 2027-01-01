# Rapport — Lab 6 : CI/CD/CT de bout en bout

Binôme : Malek Mallat & Mochrak Khardeni · Fork : `mochrak/mlops-cours-2026` · Dataset : german-credit ·
Image en prod à la fin du lab : `ghcr.io/mochrak/mlops-cours-2026/scoring-api:2.1.8` · `@champion` : v14

## 1. Architecture

```text
 Poste (mochrak)                 GitHub                          Cluster kind
 ---------------                 ------                          ------------
 git push / fusion de PR  ──►  main (code, modèle, k8s/)  ◄──(tire /60 s)── Argo CD
                                 │                                     │ applique
                                 ▼                                     ▼
                           GitHub Actions ── push ──► GHCR ◄──(tire)── KServe staging / prod
                           (ruff, pytest, image,
                            test de fumée)
                                 │ commit du tag
                                 └──► main (k8s/overlays/staging)

 Evidently (detect) ── POST + jeton ──► webhook CT (127.0.0.1:8095)
                                           │ crée un run
                                           ▼
                                  KFP ct-pipeline ── lit le lot ──► MLflow (scoring-drift)
                                           │ enregistre / promeut
                                           ▼
                                  MLflow Registry (@challenger, @champion)
                                           │ si promu : export ONNX
                                           ▼
                              bot gitops ── push ──► main (packaging/model/, k8s/overlays/prod)
```

Qui pousse, qui tire : le poste et le bot poussent dans Git ; GitHub Actions pousse l'image sur GHCR et commite le tag de staging ; Argo CD tire Git (GitHub ne peut pas joindre le cluster kind) ; les nœuds tirent l'image publique sur GHCR ; KFP lit le lot de dérive dans MLflow, sans identifiant S3.

## 2. Temps du cycle

Démo de l'étape 9 (dérive x 1,5), horodatages du run MLflow de dérive, du run KFP et de `git log --format='%ci %s'`.

| Étape | Début | Fin | Durée |
|---|---|---|---|
| Dérive détectée → run KFP lancé | 14:26:59 | 14:27:02 | 3 s |
| Pipeline CT (ingest → gate) | 14:27:02 | 14:31:25 | 4 min 23 s |
| Commit du modèle → image publiée (CI) | 14:31:43 | 14:33:48 | 2 min 05 s |
| Image publiée → staging servi | 14:33:48 | 14:35:46 | 1 min 58 s |
| Canary 10 % → promotion 100 % | 14:35:46 | 14:36:33 | 47 s |
| **Cycle complet** | 14:26:59 | 14:36:33 | **9 min 34 s** |

Le pipeline CT domine (46 % du cycle), puis la CI (22 %) et l'attente de la synchronisation d'Argo CD, qui interroge Git toutes les 60 s. Pour raccourcir : activer le cache KFP sur les étapes de données inchangées, un runner CI plus proche ou avec cache des couches Docker, et un webhook GitHub vers Argo CD au lieu du polling (impossible ici, le cluster n'est pas joignable depuis GitHub).

## 3. Gates et décisions

- Gate de promotion, run de l'étape 7 (dérive x 1,5) : challenger v13 roc_auc 0,8094 et coût métier 108, contre champion v12 roc_auc 0,8050 et coût 124 sur les mêmes données récentes. Règles roc_auc ≥ 0,70 et coût non dégradé respectées : v13 PROMUE. Run de l'étape 9 : v14 PROMUE de la même façon.
- Contrat de données : une première démo avec une dérive x 2 a été refusée par `validate-data` (suite Great Expectations du Lab 3, valeurs hors des bornes de l'entraînement) ; le run a échoué en 1 min 50 s, avant tout entraînement, et rien n'a été poussé.
- Canary manuel (étape 8) : 10 % vers 2.1.7, 180 réponses 2.0.0 et 20 réponses 2.1.7 sur 200, puis promotion à 100 % par commit. Canary automatique (étape 9) : 10 % vers 2.1.8, analyse naïve de 50 prédictions sans erreur, puis promotion automatique à 100 %.

## 4. Points d'attention

- Webhook : il exige un jeton (401 sans jeton, 202 avec), rangé dans `.env` et jamais commité, et n'écoute que sur 127.0.0.1. Il limite les déclenchements (seuil de 10 % de variables en dérive, un run à la fois, 10 min minimum entre deux).
- Gate automatique : elle protège contre un modèle moins bon, mais pas contre des étiquettes fausses. Pour un modèle de crédit (haut risque), une validation humaine resterait nécessaire avant la prod.
- Retour arrière : `gitops canary 0` renvoie tout le trafic vers la révision précédente, toujours chaude ; `gitops rollback` restaure aussi le `@champion` (tag `previous_champion`). Toute la prod est tracée dans `git log -- k8s/overlays/prod`.
- Secrets : jeton du webhook et identifiants S3 dans `.env` (poste) ; mot de passe admin d'Argo CD dans un Secret du cluster ; `GITHUB_TOKEN` éphémère côté CI ; le bot pousse avec la clé SSH du poste. Le package GHCR est public : l'image ne doit contenir aucun secret.
- Piège rencontré : dans ce cluster, `kubectl … app` désigne la ressource `applications.app.k8s.io` de Kubeflow ; il faut écrire `applications.argoproj.io`.

## 5. Différences avec la prod

- Secrets dans un gestionnaire dédié (Vault, secrets du cloud), jamais sur un poste.
- Bot de ré-entraînement dans le cluster, avec un jeton Git limité, plutôt que sur le poste avec la clé d'un étudiant.
- Pull request ouverte par le bot et validée par un humain, au lieu d'un commit direct sur `main`.
- Analyse de canary sur de vraies métriques (erreurs, latence, distribution des scores, Lab 7) au lieu de 50 prédictions.
- Données récentes réellement collectées et étiquetées, et métriques métier suivies (taux de défaut, coût réel).
- Environnements et clusters séparés pour staging et prod, journal d'audit et plan de reprise.

## 6. Captures d'écran

Dans `docs/captures/` :
- `m6-argocd-synced.png` : Applications scoring-prod et scoring-staging Synced / Healthy ;
- `m6-gate-kfp.png` : run CT réussi dans KFP et rapport de la gate ;
- `m6-actions.png` : onglet Actions, runs CI scoring au vert ;
- `m6-canary.png` : canary 180 / 20 puis 200 réponses 2.1.8 ;
- `m6-webhook-cycle.png` : journal du webhook, cycle complet jusqu'à « 2.1.8 promue à 100 % ».
