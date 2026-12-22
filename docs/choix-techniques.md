# Choix techniques

| Choix | Raison | Alternative écartée |
|---|---|---|
| dlt pour la collecte | simple bibliothèque Python : pagination, schémas et chargement incrémental inclus | Meltano : un connecteur et un chargeur à maintenir, plus une étape de chargement |
| Historique par `offer_sightings` | la règle de clôture reste en SQL et peut être rejouée | snapshot dbt : une collecte partielle fausse l'historique de façon durable |
| BigQuery | sans serveur, usage gratuit mensuel suffisant pour ce volume | PostgreSQL : une base à héberger |
| Un seul projet GCP, datasets `dev` et `prod` | assez isolé pour un projet à une personne | un projet par environnement : infrastructure et CI doublées |
| Terraform pour les datasets et les droits, jamais pour les tables | dlt et dbt gèrent leurs propres schémas | tables dans Terraform : conflit à chaque évolution |
| `terraform apply` manuel | la CI n'a pas besoin de droits d'administration | déploiement automatique |
| Connexion GitHub ↔ Google par Workload Identity Federation | aucune clé à stocker | clé JSON d'un compte de service |
| GitHub Actions pour la planification | suffisant pour une collecte par jour | Airflow, Dagster : un service à héberger |
| Référentiel de métiers et de compétences propre au projet | comparable entre pays et entre langues | codes ROME seuls : propres à la France |

## Reporté

À étudier une fois le rapport en ligne : extraction des compétences par LLM, couche sémantique, signaux précoces comme les téléchargements PyPI.
