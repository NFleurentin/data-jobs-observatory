---
paths:
  - "transformation/**"
---

# dbt

Le projet suit le guide *How we structure our dbt projects* de dbt Labs. Seuls les écarts et les garde-fous sont listés ici. Coût et types : `bigquery.md`.

## Modèles

- Seul le staging lit les sources. Le rapport ne lit que les marts.
- Chaque modèle déclare son grain dans sa description, et un test d'unicité le vérifie.
- `source` et `country_code` sont présents dans chaque modèle au grain de l'offre. La clé combine la source et l'identifiant d'origine.
- Matérialisation la plus simple d'abord : `view` en staging, `table` en mart. `incremental` seulement si un coût mesuré le justifie.
- Marts : liste de colonnes explicite, colonnes décrites et contrat (`contract: enforced`).
- Aucune valeur métier en dur dans le SQL (seuils, listes de codes) : `vars` ou `seeds`.

## Nommage

- Colonnes en anglais, descriptions en français. Horodatages en `_at`, dates en `_date`, colonnes techniques préfixées par `_`.
- Commentaire d'en-tête sur le pourquoi, pas sur ce que fait le SQL.

## dbt v2

- Vérifier la version (`dbt --version`) et sa documentation avant de proposer une syntaxe : beaucoup d'exemples visent encore la v1.
- Tests sous `data_tests:`, avec leurs paramètres sous `arguments:`.
- Versions de dbt et des paquets fixées. Une montée de version majeure fait l'objet d'une PR dédiée.

## Garde-fous pour l'agent

- Libre : `parse`, `compile`, `ls`, `format`, `lint`.
- Sur confirmation : `build`, `run`, `test`, `seed`, `show`, toujours avec un `--select` ciblé et sur dev.
- Interdit : `--target prod` depuis un poste local, `--full-refresh` sans accord explicite, relever `maximum_bytes_billed`.
- Test en échec : déterminer d'abord si c'est la donnée ou le modèle qui est en faute. Ne jamais affaiblir un test pour obtenir du vert.
