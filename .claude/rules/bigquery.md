---
paths:
  - "ingestion/**"
  - "transformation/**"
---

# BigQuery

## Coût

- Estimer avant d'exécuter (`bq query --dry_run`) et annoncer les octets lus. Toute requête manuelle porte un `maximum_bytes_billed`.
- `LIMIT` ne réduit pas le coût. Pour regarder des données : `bq head`, gratuit.
- Filtrer la colonne de partition avec une constante ou un paramètre : une sous-requête empêche l'élagage.
- Éviter de lire les colonnes de texte volumineuses (description, réponse brute) hors du staging : la colonne entière est facturée.

## Tables

- Toutes les ressources dans une seule région : des datasets de régions différentes ne se joignent pas.
- `TIMESTAMP` en UTC pour les instants, `DATE` pour les jours, `NUMERIC` pour les montants, jamais `FLOAT64`.
- Clés primaires et étrangères non vérifiées par BigQuery : l'intégrité repose sur les tests dbt.

## Garde-fous pour l'agent

- Afficher le projet et le dataset visés avant toute commande.
- Toute requête exécutée, et tout ordre qui écrit, sur confirmation.
- Ne jamais écrire à la main dans les données brutes ni en production.
- Datasets et droits : par Terraform uniquement.
