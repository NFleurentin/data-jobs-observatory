# Git et GitHub

## Branches et commits

- Jamais de commit sur `main`. Une branche = un sujet, créée depuis un `main` à jour.
- Branche : `<type>/<description>`, 2 à 5 mots en kebab-case (`feat/france-travail-offers`).
- Commit : Conventional Commits, `<type>(<scope>): <sujet>`. Sujet en anglais, à l'impératif, 72 caractères maximum, sans majuscule ni point final. Il décrit l'effet, pas l'activité.
- Types : `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `ci`, `chore`, `revert`. Scopes : `dlt`, `dbt`, `terraform`, `ci`, `docs`, facultatifs.
- Un corps explique le pourquoi quand le diff ne suffit pas.
- Un commit = un changement logique. Ne pas mélanger refactoring et changement fonctionnel.
- Ajouter les fichiers par leur nom, jamais `git add .` ni `git add -A`. Relire `git diff --staged` avant de committer.
- Les fichiers de verrouillage (`uv.lock`, `.terraform.lock.hcl`, `package-lock.yml`) sont versionnés.

## Pull requests

- Une PR = un sujet, de petite taille. Squash merge uniquement : le titre devient le commit sur `main`, donc au format ci-dessus.
- Description : suivre `.github/pull_request_template.md`, y compris pour une PR créée par `gh`.
- Une PR liée à une issue la ferme (`Closes #<numéro>`).

## Issues

- Suivre `.github/ISSUE_TEMPLATE/issue.md`, y compris pour une issue créée par `gh`.
- Titre préfixé par un scope (`[dbt] ...`), omis si le problème est transverse.

## Garde-fous pour l'agent

- Avant un commit : proposer le message et la liste des fichiers. Avant une PR ou une issue : proposer le titre et la description.
- Push forcé : `--force-with-lease`, sur sa propre branche seulement. Jamais de réécriture d'un historique partagé.
- Jamais de `--no-verify` ni de contrôle affaibli : corriger la cause.
- Ne pas modifier la configuration Git, les réglages du dépôt ou ses protections, y compris par `gh api`. Signaler tout écart relevé par `.github/settings/check.sh`.
- Aucune mention d'outil dans les commits, les PR et les issues.
- Conflit de rebase ou de merge : expliquer l'origine et proposer une résolution, sans l'appliquer seul.
