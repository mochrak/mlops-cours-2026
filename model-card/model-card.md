# Model Card — `scoring-model` v14 (score de risque de crédit à la consommation)

Binôme : mochrak / Malek-Mallat · Dataset : `german-credit` · Date : 2 janvier 2027 ·
Statut : prototype pédagogique (cours MLOps ITBS 2026), servi sur un cluster kind local ;
aucune décision de crédit réelle.

> Format : Mitchell et al., *Model Cards for Model Reporting* (FAT* 2019), sections 1 à 9,
> complétées par la sécurité de la chaîne (section 10) et le cadre réglementaire (section 11).
> Chiffres issus de `reports/fairness_baseline.json`, `reports/fairness_mitigated.json`,
> `reports/shap_importance.json`, `reports/metrics.json` et de la gate du Lab 7.

## 1. Détails du modèle

- **Nom / version** : `scoring-model`, version **14**, alias `@champion` dans le Registry
  MLflow ; run `801f59744a7b4e4ca3e3312d5247733b`. Promu par le ré-entraînement continu du
  Lab 6 ; la version 15 (ré-entraînement déclenché par le drift du Lab 7) a été **refusée**
  par la gate (coût métier 108 > 105).
- **Type** : Pipeline scikit-learn : prétraitement (encodage one-hot des 13 variables
  catégorielles, soit 61 colonnes, et 7 variables numériques) puis régression logistique.
  Hyper-paramètres : voir les paramètres du run MLflow ci-dessus.
- **Sortie et décision** : probabilité que la demande soit à risque (classe positive `bad`).
  La demande est **refusée** si P(`bad`) ≥ **0,3182**. Ce seuil minimise le coût métier de la
  matrice de coût de `dataset.yaml` (un mauvais payeur accepté coûte plus cher qu'un bon
  payeur refusé) ; il est loggé dans le run (`decision_threshold`).
- **Artefacts** : modèle sérialisé en **skops** dans le Registry ; export **ONNX** (opset 17,
  SHA-256 `4b7517525ab6398be391bb58404f8584bdb49502cace1ca070d43b99ddaa222e`) servi par l'API
  FastAPI ; image de production `ghcr.io/mochrak/mlops-cours-2026/scoring-api:2.1.10` ; image
  durcie `localhost:5001/scoring-api:1.0.0-distroless`
  (digest `sha256:c0ec39d5c42270a77ad01ad63cbb45685e5784f9764ee91dc515ac4e0268c5e0`).
- **Traçabilité** : données versionnées par DVC (S3 SeaweedFS), entraînement et métriques
  dans MLflow, code et manifests dans Git, déploiement par Argo CD (GitOps) : chaque version
  servie se relie à un commit, un run et une empreinte de données.
- **Auteurs / contact / licence / citation des données** : binôme mochrak / Malek-Mallat
  (dépôt `github.com/mochrak/mlops-cours-2026`). Données : Hofmann, H. (1994), *Statlog
  (German Credit Data)*, UCI Machine Learning Repository, doi:10.24432/C5NC77, licence
  CC BY 4.0.

## 2. Usage prévu

- **Usage primaire** : démonstration pédagogique d'une chaîne MLOps complète (entraînement,
  serving, monitoring, gouvernance) sur un cas de scoring de crédit. Dans un usage réel, le
  score serait une **aide à la décision** pour un conseiller, jamais une décision automatique.
- **Utilisateurs visés** : étudiants et enseignants du cours ; dans un scénario réel, des
  analystes crédit formés à l'interprétation du score et de ses explications.
- **Usages interdits (hors périmètre)** :
  1. refuser automatiquement un crédit sans revue humaine (RGPD art. 22, directive
     (UE) 2023/2225) ;
  2. fixer le taux d'intérêt, le montant maximal ou la durée d'un crédit à partir du score ;
  3. appliquer le modèle à une autre population (autre pays, autre époque, autre monnaie) :
     il est appris sur des demandes allemandes de 1973-1975, en deutsche marks ;
  4. utiliser les attributs sensibles (âge, statut personnel, nationalité) pour cibler,
     segmenter ou exclure un groupe ;
  5. réutiliser le score pour l'assurance, le logement, l'emploi ou tout autre domaine que
     le crédit à la consommation.

## 3. Facteurs

- **Attributs sensibles** (section `sensitive` de `dataset.yaml`) : `age` (découpé en `<25`
  / `>=25`), `personal_status` (statut familial **et** sexe déclaré), `foreign_worker`.
- **Le modèle les utilise-t-il directement ?** Oui : les trois sont des variables d'entrée.
  En importance SHAP globale, `personal_status` est la **6ᵉ** variable sur 20 ; `foreign_worker`
  (16ᵉ) et `age` (17ᵉ) pèsent peu directement.
- **Proxies** : même sans la colonne, le groupe se devine à partir des autres variables
  (AUC du test de proxy) : âge **0,77** (`housing`, `personal_status`, `employment`) ;
  statut personnel **0,71** (`age`, `housing`, `employment`) ; travailleur étranger **0,78**
  (`duration`, `property_magnitude`, `purpose`). Retirer un attribut ne supprime donc pas
  l'information qu'il porte.
- **Facteurs d'environnement** : données anciennes (1973-1975, Allemagne, DM) ; toute
  évolution de la population des demandeurs (drift) dégrade la validité du modèle. Le drift
  est surveillé en production (CronJob Evidently, PSI, alerte `ScoringDataDrift`, Lab 7).

## 4. Métriques

### Performance globale (jeu de test, seuil 0,3182)

| Modèle | ROC AUC | Rappel (`bad` détectés) | Précision | F1 | Accuracy | Taux de refus | Coût métier |
|---|---|---|---|---|---|---|---|
| **Champion v14** | **0,803** | **0,867** | 0,444 | 0,588 | 0,635 | 58 % | **105** |
| Référence naïve « tout refuser » | — | 1,000 | 0,300 | 0,462 | 0,300 | 100 % | 140 |
| Référence naïve « tout accepter » | — | 0,000 | — | — | 0,700 | 0 % | 300 |

Matrice de confusion du champion : 52 mauvais payeurs refusés, 8 acceptés à tort, 65 bons
payeurs refusés à tort, 75 acceptés. Coût métier = 5 × (mauvais acceptés) + 1 × (bons
refusés) = 5 × 8 + 65 = 105 (matrice de coût de `dataset.yaml`). Le modèle privilégie le
rappel : il refuse beaucoup de bons payeurs pour éviter les défauts.

### Performance par groupe

Tableaux générés depuis `reports/fairness_baseline.json` (modèle v14, seuil 0,3182) :

#### age

| Groupe | n | Défaut réel | Refus [IC 95 %] | TPR | FPR | Coût/demande |
|---|---|---|---|---|---|---|
| <25 | 39 | 49% | 69% [55% ; 83%] | 89% | 50% | 0.51 |
| >=25 | 161 | 25% | 56% [47% ; 63%] | 85% | 46% | 0.53 |

#### personal_status

| Groupe | n | Défaut réel | Refus [IC 95 %] | TPR | FPR | Coût/demande |
|---|---|---|---|---|---|---|
| female div/dep/mar | 61 | 33% | 70% [57% ; 80%] | 95% | 59% | 0.48 |
| male div/sep | 9 | 33% | 67% [33% ; 100%] | 100% | 50% | 0.33 |
| male mar/wid | 12 | 25% | 58% [25% ; 88%] | 67% | 56% | 0.83 |
| male single | 118 | 29% | 52% [42% ; 60%] | 82% | 39% | 0.53 |

#### foreign_worker

| Groupe | n | Défaut réel | Refus [IC 95 %] | TPR | FPR | Coût/demande |
|---|---|---|---|---|---|---|
| no | 6 | 17% | 33% [0% ; 84%] | 100% | 20% | 0.17 |
| yes | 194 | 30% | 59% [51% ; 66%] | 86% | 47% | 0.54 |

### Indicateurs d'équité

« Sélectionner » = **refuser** (classe positive `bad`). La règle des 4/5 se calcule sur les
taux d'**acceptation**.

| Attribut | Écart de parité (refus) | Ratio de parité (refus) | Ratio d'acceptation (4/5) | Écart equalized odds | Groupe le plus refusé |
|---|---|---|---|---|---|
| age | 0,133 | 0,807 | **0,698** (< 0,8) | 0,042 | <25 |
| personal_status | 0,188 | 0,733 | **0,611** (< 0,8) | 0,333 | female div/dep/mar |
| foreign_worker | 0,259 | 0,562 | **0,611** (< 0,8) | 0,274 | yes (n = 6 dans l'autre groupe) |

## 5. Données d'évaluation

Jeu de test de **200 demandes** (20 % des 1 000 demandes, tirage aléatoire à graine fixe),
dont 60 mauvais payeurs (30 %). Effectifs par groupe : 39 moins de 25 ans / 161 ;
61 `female div/dep/mar`, 118 `male single`, **9** `male div/sep`, **12** `male mar/wid` ;
**6** non-travailleurs étrangers / 194. Limites : sous 30 individus, les taux sont
inexploitables (intervalles de confiance bootstrap de plusieurs dizaines de points, jusqu'à
[0 % ; 84 %]) ; aucune conclusion n'est tirée pour ces groupes.

## 6. Données d'entraînement

- **Source et licence** : Statlog German Credit (UCI, 1994), CC BY 4.0 ; demandes de crédit
  à la consommation d'une banque allemande, 1973-1975.
- **Taille** : 800 demandes (80 %), 20 variables ; cible `credit_risk` (`good` / `bad`,
  30 % de `bad`). Données versionnées par DVC.
- **Représentativité** : population allemande des années 1970, montants en DM ; groupes
  sensibles déséquilibrés (environ 4 % de non-travailleurs étrangers, peu d'hommes
  divorcés ou mariés/veufs). Le modèle n'est pas représentatif d'une population actuelle.
- **Qualité des attributs sensibles** : la documentation du jeu corrigé *South German
  Credit* (Grömping, 2019, UCI 522) signale des erreurs de codage : le sexe **ne peut pas**
  être retrouvé de façon fiable à partir de `personal_status`. Les libellés `male` / `female`
  sont donc à considérer comme douteux.

## 7. Analyse quantitative

**Disparités observées** (`reports/fairness_baseline.txt`) :

- **Âge** : les moins de 25 ans sont plus refusés (69 % contre 56 %, ratio d'acceptation
  0,698 sous la règle des 4/5), mais leur taux de défaut réel est presque double (49 % contre
  25 %). Parmi les bons payeurs, l'écart de refus à tort est faible (FPR 50 % contre 46 %,
  equalized odds 0,042) : l'écart s'explique surtout par le risque réel. Les mêmes taux sont
  observés en production (dashboard du Lab 7 : 69,6 % contre 56,2 %).
- **Statut personnel** : signal le plus préoccupant sur des groupes mesurables :
  `female div/dep/mar` (n = 61) refusé à 70 % contre 52 % pour `male single` (n = 118), et
  surtout **FPR 59 % contre 39 %** à risque presque égal (33 % contre 29 % de défaut). Les
  deux autres groupes (n = 9 et 12) ne permettent pas de conclure. Compte tenu du codage
  douteux de l'attribut, l'écart est réel pour ces catégories, mais ne peut pas être
  interprété comme une discrimination selon le sexe.
- **Travailleur étranger** : non mesurable (n = 6). Absence de preuve, pas preuve d'absence.

**Atténuations comparées** (`reports/fairness_mitigated.txt`, attribut `age`) :

| Stratégie | Coût | Δ coût | Écart de parité | Ratio d'acceptation | Écart EO | Attribut en production |
|---|---|---|---|---|---|---|
| **Champion v14** | **105** | — | 0,133 | 0,70 | **0,042** | oui |
| Sans la colonne `age` | 111 | +5,7 % | 0,154 | 0,60 | 0,094 | non |
| ThresholdOptimizer, objectif accuracy | 248 | +136,2 % | 0,040 | 0,96 | 0,037 | oui |
| ThresholdOptimizer, objectif coût | 120 | +14,3 % | 0,013 | 0,97 | 0,117 | oui |
| ExponentiatedGradient, objectif coût | 116 | +10,5 % | 0,065 | 0,83 | 0,118 | non |

Pour `personal_status`, aucune stratégie ne réduit l'écart equalized odds (0,333 au mieux) ;
pour `foreign_worker`, retirer la colonne coûte +1,9 % et ramène l'écart de parité de 0,259 à
0,129, sur un groupe de 6 personnes.

- **Critère d'équité retenu** : l'equalized odds, lu sur le FPR (« un bon payeur a la même
  chance d'obtenir son crédit quel que soit son groupe »). Les critères d'équité ne peuvent
  pas tous être satisfaits quand les taux de défaut diffèrent entre groupes (Chouldechova,
  2017) : le choix est donc explicite.
- **Décision** : **aucune atténuation déployée**. Sur l'âge, le champion a déjà l'écart
  equalized odds le plus bas ; les atténuations améliorent la parité des refus au prix d'un
  coût plus élevé et d'un traitement moins équitable des bons payeurs, et deux d'entre elles
  utilisent l'âge en production (seuils par groupe, juridiquement risqués) ou rendent les
  décisions aléatoires. Sur `personal_status`, la priorité est de **recoder l'attribut**
  avant toute correction algorithmique. Le retrait de `foreign_worker` (minimisation des
  données) est recommandé pour étude, à valider sur davantage de données. Les taux de refus
  par groupe restent **surveillés en production** (dashboard du Lab 7).

**Explicabilité (SHAP, `LinearExplainer`, contributions en log-odds)** :

- Variables les plus influentes : `checking_status` (0,534), `savings_status` (0,278),
  `installment_commitment` (0,253), `credit_history` (0,247), `purpose` (0,230), puis
  `personal_status` (0,229, **6ᵉ**).
- Refus le plus net (demande 230, P = 0,884) : motifs financiers (compte courant négatif,
  autre crédit bancaire, aucun bien) ; aucun attribut sensible ne fait basculer la décision.
- **Cas limite** (demande 807, P = 0,318, accordée de justesse) : le premier motif
  d'acceptation est `foreign_worker = no` (−0,52), et la décision **bascule en refus** si
  l'on change un seul attribut sensible (âge `<25`, `personal_status` `female div/dep/mar` ou
  `male div/sep`, `foreign_worker = yes`). Près du seuil, les attributs sensibles sont
  décisifs : c'est un traitement différencié direct, qui justifie une revue humaine des cas
  limites (section 9).

## 8. Considérations éthiques

- **Biais historiques** : le modèle apprend les décisions et la population d'une banque des
  années 1970 ; les différences de défaut entre groupes reflètent aussi l'accès au crédit et
  les conditions économiques de l'époque.
- **Discrimination directe** : le modèle utilise l'âge, le statut personnel (qui mêle sexe et
  situation familiale) et la nationalité comme variables. Le test contrefactuel montre qu'un
  seul de ces attributs peut faire basculer une décision.
- **Discrimination indirecte** : même sans ces colonnes, d'autres variables les révèlent
  (AUC 0,71 à 0,78) ; le retrait ne suffit pas.
- **Coût social des erreurs** : refuser à tort un bon payeur (46 % des bons payeurs sur le
  jeu de test) prive une personne d'un crédit légitime, et ce préjudice est plus fréquent
  pour certains groupes (FPR 59 % pour `female div/dep/mar`). Accepter à tort un mauvais
  payeur peut aggraver son endettement.

## 9. Mises en garde et recommandations

- **Ne pas** : décider sans humain, fixer des conditions de crédit, transposer le modèle à une
  autre population ou époque, utiliser les attributs sensibles pour cibler un groupe, tirer
  des conclusions sur les groupes de moins de 30 personnes.
- **Avant tout usage réel** :
  1. ré-entraîner sur des données récentes, représentatives et correctement codées ;
  2. mettre en place une **revue humaine** des cas proches du seuil (par exemple P entre
     0,27 et 0,37) et de tout refus contesté ;
  3. ré-auditer l'équité sur un jeu de test plus large (au moins 30 individus par groupe) ;
  4. étudier le retrait de `foreign_worker` et le recodage de `personal_status` ;
  5. joindre les remboursements réels aux prédictions pour mesurer la performance en
     production (le drift seul ne dit pas si le modèle se trompe) ;
  6. réaliser l'AIPD et l'analyse d'impact sur les droits fondamentaux (section 11).

## 10. Sécurité de la chaîne

- **Image** : base `python:3.12-slim` du Lab 4 : 54 CVE HIGH (0 CRITICAL), toutes dans les
  paquets Debian. Image durcie sur Docker Hardened Images (`dhi.io/python:3.12-debian13`) :
  ni shell ni gestionnaire de paquets, utilisateur non-root 65532, même API et même modèle :
  **22 CVE HIGH**. Tri (`reports/trivy_triage.md`) : 21 sans correctif publié, dans des
  bibliothèques non utilisées par l'API (risque résiduel accepté) ; 1 faux positif
  (setuptools 70.3.0 déclaré dans l'inventaire interne de pip ; les copies installées sont en
  84.2.1). Trivy épinglé en 0.75.0, postérieur à la compromission de mars 2026.
- **Modèle** : ModelScan détecte le pickle piégé (`posix.system`, CRITICAL, code retour 1) ;
  l'ONNX servi ne contient pas de code exécutable ; le modèle skops du Registry ne demande
  que `numpy.dtype`, type explicitement autorisé.
- **RBAC** : ServiceAccount dédié `scoring-sa`, sans jeton d'API monté, autorisé seulement à
  lire le Secret `s3-credentials` de son namespace (vérifié : `create pods` non,
  `list secrets` non, lecture dans un autre namespace non).
- **Secrets** : identifiants S3 synchronisés par External Secrets Operator depuis un coffre
  (simulé par le namespace `storage`) ; aucun secret dans Git ; un Secret supprimé est
  recréé automatiquement ; rotation en un seul point.

## 11. Cadre réglementaire

Usage pédagogique : aucune obligation AI Act (rien n'est mis sur le marché). Usage réel visé
(évaluation de la solvabilité de personnes physiques) : système **à haut risque** (AI Act,
annexe III, point 5 b), obligations applicables au **2 décembre 2027** depuis le report du
règlement (UE) 2026/1744 (Digital Omnibus). Déjà applicables : RGPD art. 22 (décision
automatisée, droit à l'explication et à l'intervention humaine ; CJUE C-634/21 SCHUFA) et
directive (UE) 2023/2225 sur le crédit aux consommateurs (depuis le 20 novembre 2026). Détail
et checklist : `reports/compliance-ai-act.md`.
