---
paths:
  - ".github/workflows/**"
  - ".github/dependabot.yml"
---

# GitHub Actions

Un workflow exécute du code avec accès au cloud : il se relit comme du code de production.

## Sécurité

- Chaque action est épinglée par son SHA complet, avec le tag en commentaire. Obtenir le SHA avec `git ls-remote`, sans jamais l'inventer.
- Les réglages du dépôt n'autorisent que les actions de GitHub, `astral-sh/setup-uv` et `google-github-actions/*`. Pour le reste, préférer quelques lignes de shell.
- `permissions: contents: read` au niveau du workflow. Droits supplémentaires sur le seul job qui en a besoin.
- Accès à Google par Workload Identity Federation. Installer les dépendances **avant** l'authentification.
- Jamais de donnée externe (titre de PR, nom de branche) interpolée dans un `run` : passer par `env`.
- Pas de `pull_request_target` ni de `workflow_run` pour exécuter le code d'une PR.

## Écriture

- `runs-on` avec une version explicite, `timeout-minutes` sur chaque job, `concurrency` sur ce qui écrit des données.
- La logique va dans le code Python ou dbt, pas dans le YAML : la même commande se lance en local et en CI.
- Un échec est visible : pas de `continue-on-error` ni de `|| true`.
- Un job ajouté comme contrôle obligatoire se déclare dans `.github/settings/ruleset-main.json`.

## Garde-fous pour l'agent

- Exposer le plan et les impacts de sécurité avant d'écrire ou de modifier un workflow.
- Ne pas déclencher un workflow qui écrit en production.
