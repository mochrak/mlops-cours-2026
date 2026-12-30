# Rapport — Lab 4 : packaging du modèle

Binôme : Malek Mallat & Mochrak Khardeni · Dataset : german-credit · Modèle : `scoring-model` v12

## 1. Comparatif des tailles

| Image | Taille | CVE HIGH + CRITICAL |
|---|---|---|
| `scoring-api:naive` | 1,51 Go | 458 (452 HIGH + 6 CRITICAL) |
| `scoring-api:optimized` | 374 Mo | 53 (53 HIGH + 0 CRITICAL) |
| `scoring-api:bentoml` | 979 Mo | 213 (210 HIGH + 3 CRITICAL) |

## 2. Comparatif des latences

Mesures de `reports/benchmark.md` (Windows 11 + WSL2, 12 CPU logiques, 16 Go RAM).

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 3.812 | 5.094 | 6.064 |
| onnx_python | 0.081 | 0.153 | 0.197 |
| onnx_batch_100 | 0.303 | 0.367 | 0.499 |

ONNX est 46,8 fois plus rapide que scikit-learn pour une demande (P50). Test de charge Locust sur l'image optimisée (100 utilisateurs, 30 s) : 24 509 requêtes, 0 échec, environ 920 requêtes/s, P50 = 69 ms et P95 = 120 ms.

## 3. Interprétation

- **Taille** : l'image optimisée part de `python:3.12-slim` au lieu de `python:3.12` complet ; le build multi-stage ne copie que les dépendances installées (`/deps`), sans pip ni outils de compilation ; la liste blanche du `.dockerignore` n'envoie que le code nécessaire (455 octets de contexte), sans `.git`, `data/` ni `.env` ; enfin l'API n'embarque ni MLflow ni scikit-learn, seulement ONNX Runtime.
- **Vitesse** : pour une seule demande, le pipeline scikit-learn passe l'essentiel de son temps en surcoût fixe (validation du DataFrame, sélection des colonnes par nom, un appel Python par transformateur), alors qu'ONNX Runtime exécute un graphe compilé en C++. Le lot de 100 lignes descend à 0,003 ms par ligne. Sous charge, la latence (P95 = 120 ms) vient surtout de la file d'attente de l'unique worker uvicorn, pas du modèle (0,08 ms).
- **Scans** : Trivy trouve 8,6 fois moins de failles dans l'image optimisée que dans la naïve, et aucune critique, car elle contient moins de paquets système. ModelScan n'a rien à analyser dans l'ONNX (un graphe sans code) ; il détecte en revanche la commande cachée (`posix.system`) dans le pickle piégé : charger un pickle revient à exécuter du code.

## 4. Choix recommandé

Nous retenons `scoring-api:optimized` pour la production : c'est la plus légère (374 Mo), la moins exposée (53 failles, aucune critique), elle tourne sans root avec un healthcheck, et son modèle ONNX est à la fois le plus rapide et sûr par construction. BentoML est plus rapide à mettre en place, mais son image est 2,6 fois plus lourde, plus exposée, et son modèle est un pickle. L'image naïve est à exclure : elle embarque le fichier `.env` et tourne en root.

## 5. Pistes d'amélioration

- Image distroless ou basée sur Chainguard pour réduire encore les failles et la taille.
- Quantization INT8 du modèle ONNX (gain surtout utile pour des modèles plus gros que notre régression logistique).
- Plusieurs workers uvicorn, ou plusieurs réplicas avec autoscaling (Lab 5), pour réduire la file d'attente sous charge.
- Scan Trivy automatique dans la CI (Lab 6), qui bloque une image contenant une faille CRITICAL.
