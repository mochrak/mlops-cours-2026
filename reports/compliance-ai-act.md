# Rapport de conformité — AI Act et RGPD — `scoring-model` v14

Binôme : mochrak / Malek-Mallat · Date : 2 janvier 2027 · Système : API FastAPI de scoring
(modèle ONNX), InferenceService KServe `scoring-model`, namespace `scoring` (cluster kind
`mlops-lab`), déployé par Argo CD (Application `scoring-prod`).

## 1. Classification du risque

- **Usage pédagogique (ce projet)** : aucune obligation au titre de l'AI Act. Le système
  n'est ni mis sur le marché ni mis en service pour décider de vrais crédits ; les données
  sont publiques (UCI, 1973-1975).
- **Usage réel visé (évaluer la solvabilité de particuliers)** : système **à haut risque**.
  L'annexe III, point 5 b), du règlement (UE) 2024/1689 vise les systèmes destinés à évaluer
  la solvabilité des personnes physiques ou à établir leur note de crédit (hors détection de
  fraude).
- **Échéances à la date du rapport** : interdictions (art. 5) applicables depuis le
  2 février 2025 ; modèles d'IA à usage général depuis le 2 août 2025 ; transparence (art. 50)
  depuis le 2 août 2026. Le règlement (UE) 2026/1744 (« Digital Omnibus on AI »), publié au
  Journal officiel le 24 juillet 2026 et entré en vigueur le 27 juillet 2026, reporte les
  obligations des systèmes à haut risque de l'annexe III au **2 décembre 2027** (2 août 2028
  pour l'annexe I).
- **Textes déjà applicables, indépendamment du report** : RGPD, notamment l'art. 22 (décision
  fondée exclusivement sur un traitement automatisé) : la CJUE a jugé qu'un score de crédit
  sur lequel le prêteur s'appuie de manière déterminante est une telle décision (C-634/21,
  SCHUFA, 7 décembre 2023), et que l'explication de la logique sous-jacente doit être
  compréhensible par la personne (C-203/22, 27 février 2025). Directive (UE) 2023/2225 sur le
  crédit aux consommateurs, applicable depuis le 20 novembre 2026 : droit à une intervention
  humaine en cas d'évaluation automatisée de la solvabilité.

## 2. Checklist AI Act

| Obligation (système à haut risque) | Comment le projet y répond | Preuve |
|---|---|---|
| Gestion des risques (art. 9) | Risques identifiés et mesurés : sécurité de l'image et du modèle, disparités entre groupes, drift, régression de version. Mesures : image durcie, formats sans code, gate de promotion sur le coût métier, canary analysé par garde-fous, alertes. Pas encore de processus formel tout au long du cycle de vie. | `reports/trivy_*.txt`, `reports/trivy_triage.md`, `reports/modelscan_*`, `reports/fairness_*`, `reports/m7/canary-analysis*.md`, `monitoring/scoring-alerts.yaml` |
| Données et gouvernance des données (art. 10) | Contrat de données (`dataset.yaml`, attributs sensibles déclarés), validation Great Expectations, versionnement DVC, examen des biais par groupe. Limites documentées : données de 1973-1975, groupes sous-représentés, `personal_status` mal codé. | `dataset.yaml`, `gx/`, `dvc.lock`, `reports/fairness_baseline.txt`, Model Card sections 5 et 6 |
| Documentation technique (art. 11) | Model Card complète (11 sections), rapports de labs, historique Git des changements. | `model-card/model-card.md`, `reports/rapport-m*.md` |
| Journalisation (art. 12) | Chaque prédiction est journalisée (JSON : entrées, score, décision, version) et centralisée dans Loki ; métriques Prometheus par révision ; runs MLflow ; historique Git et Argo CD. **Rétention actuelle de 72 h**, insuffisante pour un usage réel (voir écarts). | `packaging/app/serve.py`, `monitoring/values-monitoring.yaml`, MLflow, Git |
| Transparence (art. 13) | Model Card (usage prévu, usages interdits, performances, limites) ; explications locales rédigées en clair pour chaque décision. | `model-card/model-card.md`, `reports/explanations_local.md`, `reports/shap_*.png` |
| Contrôle humain (art. 14) | Non implémenté dans l'API (décision automatique au seuil). Recommandé : revue humaine des cas proches du seuil et des refus contestés ; les explications SHAP outillent ce contrôle. | `reports/explanations_local.md` (cas limite 807) ; écart n° 1 |
| Exactitude, robustesse, cybersécurité (art. 15) | Exactitude mesurée et comparée à des références naïves ; robustesse : drift surveillé (PSI, CronJob Evidently), canary avec rollback automatique ; cybersécurité : image distroless non-root, scans Trivy et ModelScan, RBAC minimal, secrets gérés par External Secrets Operator. | `reports/metrics.json`, `monitoring/`, `reports/m7/`, `packaging/Dockerfile.distroless`, `k8s/rbac-scoring.yaml`, `k8s/mlflow-creds-source.yaml` |

## 3. Preuves produites

| Fichier | Ce qu'il prouve |
|---|---|
| `reports/trivy_full.txt`, `reports/trivy_critical.txt` | État de l'image du Lab 4 : 255 vulnérabilités dont 54 HIGH, 0 CRITICAL, presque toutes dans les paquets Debian |
| `reports/trivy_distroless.txt`, `reports/trivy_triage.md` | Image durcie : 22 HIGH, triées (21 sans correctif et non utilisées par l'API, 1 faux positif), correctif appliqué à setuptools |
| `packaging/Dockerfile.distroless` | Image sans shell, non-root, base épinglée par digest au build |
| `reports/modelscan_pickle.txt`, `.json`, `reports/modelscan_onnx.txt` | Le pickle piégé est détecté ; l'ONNX servi ne contient pas de code |
| `reports/fairness_baseline.txt`, `.json` | Disparités par groupe, au seuil de décision réel, avec intervalles de confiance |
| `reports/fairness_mitigated.txt`, `.json` | Trois atténuations comparées (coût et équité), test de proxy |
| `reports/shap_summary_bar.png`, `shap_beeswarm.png`, `shap_importance.json` | Variables les plus influentes, rang des attributs sensibles |
| `reports/shap_waterfall_*.png`, `reports/explanations_local.md` | Motifs de trois décisions, test contrefactuel sur les attributs sensibles |
| `model-card/model-card.md` | Documentation du modèle, usages interdits, décision d'atténuation |
| `k8s/rbac-scoring.yaml`, `k8s/overlays/prod/kustomization.yaml` | Identité minimale de l'API, appliquée par Git (GitOps) |
| `k8s/mlflow-creds-source.yaml` | Secrets synchronisés depuis un coffre, aucune valeur dans Git |
| `reports/rapport-m7.md`, `monitoring/` | Surveillance en production : métriques, drift, alertes, logs |

## 4. Écarts identifiés

1. **Contrôle humain** : l'API décide seule au seuil. Aucun circuit de revue humaine, de
   contestation ni de réponse motivée n'existe.
2. **Équité** : ratio d'acceptation sous la règle des 4/5 pour les trois attributs ; écart de
   FPR de 20 points pour `female div/dep/mar` ; décision qui bascule sur un seul attribut
   sensible pour un cas limite ; aucune atténuation déployée (décision documentée dans la
   Model Card, section 7).
3. **Données** : données anciennes, non représentatives d'une population actuelle ; groupes
   trop petits pour conclure (n = 6, 9, 12) ; attribut `personal_status` mal codé.
4. **Journalisation** : rétention de 72 h dans Loki, alors qu'un usage réel impose de
   conserver les journaux au moins six mois ; aucune pseudonymisation des lignes
   journalisées.
5. **Documentation et organisation** : pas de comité d'éthique, pas de responsable désigné
   de la validation des décisions d'équité, pas de conservation de la documentation technique
   pendant 10 ans, pas d'analyse d'impact (AIPD, droits fondamentaux).
6. **Sécurité** : 21 CVE HIGH sans correctif dans l'image de base ; pas encore de signature
   d'image (Cosign) ni de blocage automatique en CI sur les CVE corrigeables.

## 5. Recommandations

Pour passer à un usage réel à haut risque (avant le 2 décembre 2027) :

1. réaliser une **AIPD** (RGPD art. 35) et l'**analyse d'impact sur les droits
   fondamentaux** (AI Act art. 27, obligatoire pour les déployeurs d'un système de scoring de
   crédit) ;
2. mettre en place le **contrôle humain** : revue des cas proches du seuil, procédure de
   contestation, réponse motivée à partir des explications locales ;
3. ré-entraîner et ré-auditer sur des données récentes, représentatives et correctement
   codées ; étudier le retrait de `foreign_worker` ;
4. porter la **rétention des journaux** à au moins six mois, avec pseudonymisation et accès
   restreint ; conserver la documentation technique 10 ans ;
5. établir un système de gestion de la qualité, l'**enregistrement dans la base de données de
   l'UE** et un **audit annuel** (équité, sécurité, performance) ;
6. en CI : signer les images (Cosign), bloquer les CVE CRITICAL corrigeables, générer la Model
   Card à chaque nouveau champion.

## Sources

- Règlement (UE) 2024/1689 (AI Act) : <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- Règlement (UE) 2026/1744 (Digital Omnibus on AI), synthèses :
  <https://cdp.cooley.com/digital-ai-omnibus-delays-key-deadlines-introduces-new-rules/> ;
  <https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act>
- Règlement (UE) 2016/679 (RGPD) : <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- Directive (UE) 2023/2225 (crédit aux consommateurs) : <https://eur-lex.europa.eu/eli/dir/2023/2225/oj>
- CJUE, C-634/21, SCHUFA Holding (7 décembre 2023) : <https://curia.europa.eu/juris/liste.jsf?num=C-634/21>
- CJUE, C-203/22, Dun & Bradstreet Austria (27 février 2025) : <https://curia.europa.eu/juris/liste.jsf?num=C-203/22>
- Grömping, U. (2019), *South German Credit Data: Correcting a Widely Used Data Set*, UCI 522 :
  <https://archive.ics.uci.edu/dataset/522/south+german+credit>
- Mitchell et al. (2019), *Model Cards for Model Reporting*, FAT* 2019.
- Chouldechova, A. (2017), *Fair prediction with disparate impact*, Big Data 5(2).
