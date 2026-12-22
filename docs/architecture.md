# Architecture

> Architecture cible, à mettre à jour au fil du développement.

## Parcours des données

1. **Collecte** : dlt interroge l'API une fois par jour et charge les offres actives dans BigQuery.
2. **Transformation** : dbt nettoie les offres, classe les métiers et rattache les compétences.
3. **Restitution** : Data Studio lit uniquement les marts.

GitHub Actions enchaîne la collecte, `dbt build` et les tests dans un seul workflow.

## Données brutes

Une paire de tables par source :

| Table | Une ligne par | Chargement |
|---|---|---|
| `offers` | version d'une offre (`id` + `dateActualisation` pour France Travail) | ajout des nouvelles versions |
| `offer_sightings` | offre et jour de collecte | ajout quotidien |

L'API ne signale pas les offres retirées. `offer_sightings` permet de calculer la date de clôture en SQL, avec une règle que l'on peut modifier puis rejouer sur tout l'historique.

**Règle de clôture** : une offre est close après deux collectes consécutives sans elle. Une seule absence est le plus souvent un trou de collecte.

## Marts

| Table | Une ligne par |
|---|---|
| `fct_offers` | offre, dans son dernier état connu |
| `dim_skills` | compétence du référentiel |
| `bridge_offers_skills` | offre et compétence |

Chaque offre porte `source` et `country_code`. Sa clé combine `source` et l'identifiant d'origine.

## Contrôles

- Une collecte incomplète ou anormalement petite est refusée, pour ne pas clore des offres à tort.
- Une panne de collecte ou de test doit faire échouer le workflow de façon visible.
