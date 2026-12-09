# Plan de données

Une ligne par chiffre voulu. Ce fichier est la source de vérité du tableau de bord : un chiffre qui n'a pas de ligne ici n'apparaît pas à l'écran, et chaque chiffre à l'écran renvoie à sa ligne.

Moyens possibles, un seul par ligne :
- **MCP** : connecteur officiel de Claude. Sert aux tests et aux questions ponctuelles, pas à la synchronisation automatique.
- **Clé API** : une clé en lecture seule, rangée dans le coffre.
- **Export CSV** : un fichier exporté de l'outil, planifié si l'outil le permet, sinon déposé à la main.
- **Main** : saisie à la main dans le tableau de bord.

Statuts : `à brancher`, `branchée et testée`, `remplacée par CSV`, `remplacée par saisie à la main`, `abandonnée`.

| N° | Chiffre voulu (tes mots) | Outil source | Moyen | Nom de la clé (pas la valeur) | Fréquence | Décision que ça éclaire | Ce qui n'est pas récupérable | Statut | Test fait le |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Mes factures impayées, par client | (outil de facturation) | Clé API | NOM_DE_LA_CLE | 30 minutes | Qui je relance | | à brancher | |
| 2 | Dépense et résultats pub, par client | (outil de pub) | Clé API | NOM_DE_LA_CLE | 30 minutes | Où je mets le budget | | à brancher | |
| 3 | Abonnés et vues de mon profil | (réseau social) | Export CSV | | 1 fois par semaine | Quel contenu je refais | Pas d'API pour un profil personnel : export manuel | à brancher | |

## Ce que le test de chaque ligne doit montrer (phase 3)

Pour chaque ligne : la commande ou la requête lancée, le nombre de lignes lues, et trois valeurs réelles que le client reconnaît (un nom de client, un montant, une date). Pas de valeur affichée pour une clé. Une ligne n'est « branchée et testée » que quand le client a reconnu les valeurs.

## Règles

- Une ligne = un chiffre. Si un même chiffre vient de deux outils qui peuvent se contredire (par exemple un encaissement vu dans l'outil de facturation et à la banque), écris les deux lignes et dis lequel fait foi.
- En général, la banque fait foi pour savoir qui a payé, et l'outil de facturation dit ce qui est dû. Écris ce choix dans le plan.
- Aucune valeur réelle, aucune clé dans ce modèle : le plan du client est dans `mon-cockpit/`, hors du dépôt.
