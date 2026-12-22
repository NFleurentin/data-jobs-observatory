# data-jobs-observatory

Pipeline de données qui suit les compétences demandées dans les offres d'emploi data, en commençant par la France. Objectif et avancement : [README.md](README.md). Détails : [docs/](docs/README.md).

Consulter `docs/choix-techniques.md` avant de proposer une alternative : elle a peut-être déjà été écartée.

## Principes

- **Seul ce qui existe est documenté.** `docs/` ne décrit aucune solution à venir. Un chapitre sans contenu réel reste « À compléter ».
- La documentation, les choix techniques et l'avancement se mettent à jour **dans la même PR que le code**.
- La solution la plus simple qui répond au besoin actuel. Pas d'abstraction pour un futur pays, une future source ou un futur environnement.
- Changer les critères de collecte crée une rupture dans les tendances : la date et la raison du changement sont notées dans `docs/sources.md`.

## Langue

- En français : documentation, commentaires de code, docstrings, descriptions de PR et d'issues.
- En anglais : identifiants (variables, fonctions, tables, colonnes), noms de branches, messages de commit, titres de PR et d'issues.

## Sécurité et données

- Le dépôt est public : aucun secret, identifiant de facturation, e-mail personnel, export ou résultat de requête versionné.
- Aucune clé JSON de service account.
- Les coordonnées de recruteurs (nom, e-mail, téléphone) ne sont ni affichées, ni journalisées, ni copiées dans une fixture de test.
- Un blocage (permission refusée, contrôle en échec) se signale : ne pas chercher à le contourner.

## Règles par outil

Les règles sont dans `.claude/rules/`. Celles d'un outil portent une clé `paths:`, pour n'être chargées que sur ses fichiers :

| Dossier | Règles |
|---|---|
| `infra/` | `terraform.md` |
| `ingestion/` | `dlt.md`, `python.md`, `bigquery.md` |
| `transformation/` | `dbt.md`, `bigquery.md` |
| `.github/workflows/` | `github-actions.md` |
| tout le dépôt | `git.md` |

Une règle ne contient que ce qui est propre à ce dépôt, s'écarte de l'usage courant ou sert de garde-fou. Elle dit quoi faire, avec une raison courte ; l'historique des décisions va dans `docs/`.

Les autorisations de commandes sont dans `.claude/settings.json`.
