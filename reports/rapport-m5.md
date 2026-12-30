# Rapport — Lab 5 : serving avec KServe

Binôme : Malek Mallat & Mochrak Khardeni · Dataset : german-credit · Modèle : `scoring-model` v12 ·
Seuil de décision servi : 0.3182

## 1. Résumé

Le modèle est servi par un InferenceService KServe `scoring-model` en mode Knative, qui exécute l'image FastAPI + ONNX du Lab 4 (`localhost:5001/scoring-api`) ; il est joint depuis le poste par la passerelle Kourier (`localhost:30080` + en-tête `Host`) et depuis le cluster par son adresse interne. L'autoscaler Knative (KPA) ajuste le nombre de pods sur le débit (cible 200 requêtes/s par pod, de 0 à 5 pods, avec scale-to-zero). À la fin du lab, la version 2.0.0 de l'image sert 100 % du trafic après un canary 90/10 réussi, avec le même modèle (version 12) et le même seuil (0,3182) que le run d'entraînement du champion.

## 2. Benchmark de latence

| Run | Requêtes | RPS | P50 (ms) | P95 (ms) | P99 (ms) | Erreurs (%) |
|---|---|---|---|---|---|---|
| run_100 | 53975 | 495.2 | 7 | 40 | 110 | 0.00 |
| run_500 | 172397 | 1046.8 | 260 | 620 | 1200 | 0.00 |
| run_1000 | 188337 | 1143.2 | 670 | 1200 | 2600 | 0.06 |

Point de saturation : entre 500 et 1 000 utilisateurs, le débit ne progresse que de 9 % (1 047 puis 1 143 requêtes/s) alors que le P99 double (1,2 s puis 2,6 s) et que des erreurs 502 apparaissent. Le RPS maximal est donc d'environ 1 100 requêtes/s avec 5 pods : au-delà, les requêtes supplémentaires attendent dans les files des pods.

## 3. Scale-up observé

| Run | Pods (max observé) | CPU moyen par pod | Temps pour atteindre ce nombre de pods |
|---|---|---|---|
| run_100 | ≈ 3 (estimé : 495 req/s pour une cible effective d'environ 140 req/s par pod ; non chronométré) | non mesuré | non mesuré |
| run_500 | 5 (maxReplicas), mesure dédiée : 4 pods voulus à 12 s, 5 à 16 s | non mesuré (`kubectl top` sans réponse) | 21 s (1 à 5 pods prêts) |
| run_1000 | 5 (plafond maxReplicas, déjà atteint à 500 utilisateurs) | non mesuré | ≈ 21 s, comme au run 500 |

Scale-to-zero : délai observé avant 0 pod : ≈ 120 s (fenêtre de 60 s, délai de réduction de 30 s et délai de grâce) · démarrage à froid (`curl -w`) : 3,67 s, contre 0,0037 s à chaud.

## 4. Analyse canary

- Répartition observée sur 200 requêtes : 180 × 1.0.0 / 20 × 2.0.0.
- Le split est exactement de 90/10 sur cet échantillon. Avec 200 requêtes, une variation de 12 à 28 requêtes vers la v2 aurait aussi été normale : l'exactitude obtenue est en partie due au hasard. Les adresses dédiées `latest-…` et `prev-…` ont confirmé que chaque révision servait bien sa version (2.0.0 et 1.0.0).
- Décision : promotion de la v2.0.0 à 100 %. La nouvelle version embarque le même modèle (version 12) et le même seuil, et elle a répondu correctement pendant le canary ; la révision 1.0.0 reste disponible pour un retour arrière immédiat (`canaryTrafficPercent: 0`).

## 5. Points d'amélioration

- Plusieurs workers uvicorn par pod : le goulot d'un pod est son worker unique, saturé bien avant sa limite d'un CPU.
- Augmenter `maxReplicas` au-delà de 5 pour dépasser le plafond d'environ 1 100 requêtes/s, ou passer à la métrique `concurrency`, plus directement liée aux files d'attente.
- Garder `minReplicas: 1` aux heures ouvrées pour éviter les 3,7 s de démarrage à froid au premier client.
- Batching des demandes (jusqu'à 1 000 par requête) pour les traitements de nuit.
- Automatiser le canary : surveillance des métriques et rollback automatique (Labs 6 et 7).

## 6. (Optionnel) Comparatif des serveurs et bonus batch

Non réalisé : l'étape 8 (Triton, BentoML sur KServe) et le bonus batch sont optionnels et n'ont pas été faits dans ce lab.
