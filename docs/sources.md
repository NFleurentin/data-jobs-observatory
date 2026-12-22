# Sources de données

## France : API Offres d'emploi de France Travail

| Point | Détail |
|---|---|
| Accès | compte sur francetravail.io, authentification OAuth2 |
| Contenu | offres actives au moment de l'appel, sans historique |
| Limite | 3 150 résultats par requête, le total étant dans l'en-tête `Content-Range` |
| Pagination | paramètre `range`, par pages de 150 offres au plus |
| Codes de réponse | 206 : il reste des pages ; 204 : aucun résultat |
| Offres fermées | non signalées, elles disparaissent simplement des résultats |
| Doublons | une même offre peut sortir de plusieurs requêtes |

### Périmètre

_À compléter._

### Limites d'interprétation

- Beaucoup d'offres data ne passent pas par France Travail : les résultats décrivent cette source, pas tout le marché.
- Une offre d'emploi est un signal tardif, publié après l'adoption d'un outil par l'entreprise.

### Données personnelles

L'API peut renvoyer les coordonnées d'un recruteur (nom, e-mail, téléphone).

_Traitement à compléter._

## Autres pays

_À compléter._
