---
paths:
  - "ingestion/**"
---

# dlt

## Périmètre

- dlt collecte et charge. Aucune logique métier ici : nettoyage, typage métier et classement se font dans dbt.
- Une source par API, avec ses propres tables brutes. Pas de code commun avant d'avoir deux sources réelles.
- Les coordonnées de recruteurs sont retirées **avant** le chargement.

## Écriture

- `primary_key` et `write_disposition` explicites sur chaque ressource, avec un commentaire qui justifie le choix.
- Une collecte est idempotente : la relancer ne crée pas de doublon.
- Une collecte incomplète échoue et ne charge rien : des offres manquantes passeraient pour closes.
- Configuration non sensible dans `.dlt/config.toml`. Secrets dans `.dlt/secrets.toml` en local (non versionné), en variables d'environnement dans la CI.
- Pour essayer en local, viser la destination DuckDB : ni coût, ni risque pour BigQuery.

## API France Travail

Lire `docs/sources.md` avant de modifier la collecte : pagination, limites et comportement de l'API.

- Au-delà de la limite de résultats, découper la requête, ne jamais tronquer en silence.
- Dédoublonner les offres sur leur identifiant.

## Garde-fous pour l'agent

- Lancer un pipeline sur confirmation : il consomme le quota de l'API et peut écrire dans BigQuery.
- Interdit sans accord explicite : `dlt pipeline ... drop`, `refresh`, et `write_disposition="replace"` sur une table qui porte de l'historique.
- Un changement de critères de collecte se note dans `docs/sources.md`.
