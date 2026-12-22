---
paths:
  - "infra/**"
---

# Terraform

## Périmètre

- Terraform gère les API activées, les datasets, les buckets, les comptes de service, les droits, la connexion GitHub ↔ Google et les garde-fous de coût.
- **Aucune table ni vue** : elles appartiennent à dlt et à dbt.
- Une ressource créée à la main est importée ou supprimée.

## Code

- Pas de module tant qu'un même ensemble de ressources n'est pas utilisé deux fois.
- Noms Terraform en `snake_case`, sans répéter le type (`google_bigquery_dataset.raw`, pas `raw_dataset`). Noms GCP en `kebab-case`, sauf les datasets.
- Chaque variable a un `type` et une `description`. Aucun identifiant de projet, région ou e-mail en dur.
- Versions fixées avec `~>`. Une montée de version de provider fait l'objet d'une PR dédiée.
- `terraform fmt -recursive` et `terraform validate` passent avant chaque commit.

## Sécurité

- State distant, dans un bucket versionné. Il contient des valeurs sensibles en clair : ne jamais l'afficher ni le versionner.
- Droits au niveau le plus bas possible (dataset, bucket), jamais `owner` ni `editor`. Un commentaire dit pourquoi chaque rôle est nécessaire.
- Uniquement `google_*_iam_member` : `_iam_policy` et `_iam_binding` suppriment les droits qu'ils ne déclarent pas.
- La connexion GitHub ↔ Google est limitée à ce dépôt par une `attribute_condition`.
- `prevent_destroy` sur ce qui contient des données impossibles à reconstituer.

## Garde-fous pour l'agent

- Après chaque plan : résumer ce qui est créé, modifié et détruit, en signalant les remplacements (`-/+`), les droits et les coûts.
- Un plan qui annonce plus que le diff : s'arrêter et comprendre.
- `apply` sur confirmation, uniquement à partir d'un plan enregistré (`plan -out=tfplan`).
- Interdit : `destroy`, `-auto-approve`, `-target`, modification du state en ligne de commande, retrait d'un `prevent_destroy` pour faire passer un plan. Pour renommer ou adopter une ressource : blocs `moved` et `import`.
