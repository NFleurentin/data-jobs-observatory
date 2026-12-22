# Sources de données

## France : API Offres d'emploi de France Travail

| Point | Détail |
|---|---|
| Accès | compte sur francetravail.io, authentification OAuth2 |
| Contenu | offres actives au moment de l'appel, sans historique |
| Limite | 3 150 résultats par requête ; au-delà, découper par département |

### Périmètre

Recherche par **métiers** (data engineer, data analyst, data scientist, BI…), et non par outils. Chercher `sql` ou `dbt` gonflerait artificiellement la part de ces compétences dans les résultats.

### Limites d'interprétation

- Beaucoup d'offres data ne passent pas par France Travail : les résultats décrivent cette source, pas tout le marché.
- Les compétences renseignées par l'API sont incomplètes : la description de l'offre doit aussi être analysée.
- Une offre d'emploi est un signal tardif, publié après l'adoption d'un outil par l'entreprise.

### Données personnelles

Les champs `contact` et `agence` (nom, e-mail, téléphone) sont retirés avant le chargement dans BigQuery.

## Autres pays

Envisagés : États-Unis, Luxembourg, Chine. Pour chacun, vérifier l'accès, les conditions d'utilisation et la présence de descriptions complètes avant tout développement.

Les comparaisons entre pays portent sur des **parts d'offres**, jamais sur des volumes bruts, et les écarts peuvent venir de la source plutôt que du marché.
