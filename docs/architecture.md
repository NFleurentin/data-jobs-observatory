# Architecture

## Parcours des données

1. **Collecte** : dlt interroge l'API une fois par jour et charge les offres actives dans BigQuery.
2. **Transformation** : dbt nettoie les offres, classe les métiers et rattache les compétences.
3. **Restitution** : Data Studio lit uniquement les marts.

## Données brutes

_À compléter._

## Marts

_À compléter._

## Contrôles

_À compléter._
