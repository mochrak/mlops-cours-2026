# Rapport comparatif — Kubeflow Pipelines vs Airflow (Lab 2)


**Binôme :** Mochrak khardeni · **Date :** 20/12/2026 · **Machine :**  (12CPU,16go RAM,WSL2 Ubuntu 24.04 Docker desktop 4.103 ) ·
**Dataset :** german-credit

## 1. Contexte


## 2. Résultats quantitatifs

| Mesure | KFP | Airflow |
|---|---|---|
| Installation de zéro (min) |  15 (14 pods ; délai de 10 min dépassé au premier télégement, relance nécessaire) | ≈ 5 (Docker Compose, 7 services) |
| Temps jusqu'au premier run réussi (min) |  ≈ 60 (4 fichiers à écrire, image à construire, compilation, upload) | ≈ 10 (un seul fichier DAG) |
| Durée d'un run complet (min) |≈ 3,5 (premier run, avec le téléchargement de l'image) | 1,2 (1 min 11 s) |
| Relance avec les mêmes paramètres (min) |  ≈ 1 (ingest, validate et prepare servis par le cache) | ≈ 1,2 (aucun cache : tout est relancé) |
| Hot-reload : modifier un step et voir le résultat (min) | nm/nm |
| Lignes de code propres à l'orchestrateur |  283 (components.py 193 + scoring_pipeline.py 90) | 71 (scoring_dag.py) |
| Mémoire consommée par l'outil (Go, `docker stats`) |  ≈ 4,4 pour les 3 nœuds kind (KFP, MLflow, SeaweedFS et Kubernetes, non séparables) | ≈ 2,3 (7 conteneurs) |

## 3. Analyse qualitative

### Developer experience

KFP demande plus de travail au départ : écrire des composants typés, compiler le pipeline en YAML, puis l'uploader à chaque modification. En échange, il transporte lui-même les fichiers entre les étapes grâce aux entrées et sorties typées. Airflow est plus rapide à prendre en main : un seul fichier Python, lu automatiquement dans `dags/`. Mais c'est à nous de gérer le passage des données, par un dossier S3 et par XCom pour les petites valeurs.

### Scaling

Les deux outils lancent une étape par pod, ce qui permet de profiter des ressources du cluster. KFP ajoute des pods « driver » à chaque étape, ce qui rallonge un run court. Airflow consomme en permanence environ 2,3 Go pour ses propres services, même sans run en cours. Sur notre machine, faire tourner les deux en même temps a saturé la mémoire et bloqué WSL.


### Debugging
KFP est plus pratique pour retrouver l'origine d'un résultat : un clic sur un artefact affiche son md5 (le même que dans `dvc.lock`), ses métriques et la matrice de confusion. Avec Airflow, il faut lire les logs de chaque tâche et parcourir le préfixe S3 du run. Les deux interfaces affichent clairement les logs d'une étape en échec.


## 4. Recommandation

Nous choisirions KFP pour une équipe ML qui ré-entraîne souvent ses modèles : le cache, les artefacts typés et le lineage font gagner du temps à chaque itération. Il faut cependant disposer d'un cluster Kubernetes et de compétences pour l'administrer. Airflow conviendrait mieux à une entreprise qui orchestre déjà de nombreuses tâches data variées (ETL, rapports), avec une équipe qui le connaît, à condition de gérer soi-même le stockage des fichiers intermédiaires.

## 5. Limites de la comparaison

Ce lab ne dit pas comment les outils se comportent à grande échelle : un seul petit dataset (1 000 lignes), un cluster local kind et non un cluster cloud (GKE, EKS), un seul utilisateur. Airflow tournait avec Docker Compose et non avec son KubernetesExecutor. Le hot-reload n'a pas été mesuré, la mémoire propre à KFP n'a pas pu être isolée, et chaque mesure n'a été faite qu'une fois.
