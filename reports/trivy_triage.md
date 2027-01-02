# Tri des vulnérabilités de l'image durcie (Lab 8)

Image : `localhost:5001/scoring-api:1.0.0-distroless` (base `dhi.io/python:3.12-debian13`).
Scan Trivy 0.75.0, HIGH/CRITICAL : 22 avant tri, contre 54 pour `python:3.12-slim` (Lab 4).

| Constat | Nombre | Décision |
|---|---|---|
| libc6, libexpat1, libsqlite3-0, libuuid1, ncurses (paquets Debian de la base DHI) | 21 HIGH | Aucun correctif publié. Code non utilisé par l'API (ni XML, ni SQLite, ni terminal) et aucun shell dans l'image : risque résiduel accepté, à revoir au prochain scan. |
| setuptools 70.3.0 (CVE-2025-47273) | 1 HIGH | Faux positif : la version est lue dans l'inventaire interne de pip (`pip/_vendor/bom.cdx.json`, qui embarque seulement `pkg_resources`) ; le module vulnérable `package_index` est absent, et pip n'est pas exécuté en production. Les copies installées de setuptools sont en 84.2.1 (le venv a été mis à jour, commit 35fbd2b). |

Piste d'amélioration : retirer pip du venv de production, et formaliser ces décisions dans un document VEX.
