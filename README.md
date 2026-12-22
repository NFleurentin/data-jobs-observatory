# Data Jobs Observatory

**Quelles compétences recrute-t-on vraiment dans la data ?**

Ce projet collecte chaque jour des offres d'emploi, en extrait les compétences demandées et suit leur évolution. Il commence par la France, puis s'étendra à d'autres pays pour repérer les outils qui n'y sont pas encore arrivés.

> 🚧 **En construction.** L'architecture ci-dessous est la cible ; l'avancement indique ce qui existe.

## Questions

- Quelles compétences sont les plus demandées pour chaque métier de la data ?
- Lesquelles progressent, lesquelles reculent ?
- Quels outils apparaissent à l'étranger avant d'arriver en France ?

## Architecture

```mermaid
flowchart LR
    API[API France Travail] -->|dlt| RAW[(BigQuery<br/>brut)]
    RAW -->|dbt| MARTS[(BigQuery<br/>marts)]
    MARTS --> DASH[Data Studio]
```

| Rôle | Outil |
|---|---|
| Collecte | dlt (Python) |
| Entrepôt | BigQuery |
| Transformation et tests | dbt |
| Rapport | Data Studio |
| Infrastructure | Terraform |
| Exécution quotidienne | GitHub Actions |

## Avancement

- [ ] Infrastructure et collecte des offres françaises
- [ ] Exécution quotidienne automatique
- [ ] Modèles dbt : offres et compétences
- [ ] Rapport public
- [ ] Deuxième pays

## Documentation

Pour en savoir plus, voir le dossier [`docs/`](docs/) :

- [Architecture](docs/architecture.md) : parcours des données et modèle
- [Choix techniques](docs/choix-techniques.md) : décisions et alternatives écartées
- [Sources de données](docs/sources.md) : périmètre, limites et données personnelles

La configuration du dépôt GitHub est décrite dans [`.github/settings/`](.github/settings/README.md).
