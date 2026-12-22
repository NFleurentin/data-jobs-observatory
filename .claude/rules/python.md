---
paths:
  - "**/*.py"
  - "**/pyproject.toml"
---

# Python

- Python sert à la collecte et à l'outillage. Les transformations de données se font en SQL, dans dbt.
- `uv` gère Python, l'environnement et les dépendances. `pyproject.toml` fait référence, pas de `requirements.txt`.
- `ruff format`, `ruff check` et `mypy` passent avant chaque commit. Annotations de type sur toutes les signatures.
- Configuration par variables d'environnement ou fichiers dédiés, jamais en dur.
- Requêtes SQL paramétrées, jamais de valeur externe dans une f-string : l'équivalent des bind variables.
- Délai maximal sur tout appel réseau. Nouvelle tentative, avec attente croissante, sur les erreurs transitoires seulement.
- Aucun secret ni donnée personnelle dans les logs.

## Tests

- `pytest`, sans réseau ni GCP : les réponses d'API sont des fixtures fictives.
- Un correctif s'accompagne d'un test qui échouait avant.

## Garde-fous pour l'agent

- Avancer par étapes relisibles : une fonction et son test, pas un script complet d'un bloc.
- Ajouter ou mettre à jour une dépendance sur confirmation, en justifiant le paquet.
- `# noqa` et `# type: ignore` portent leur justification sur la même ligne.
