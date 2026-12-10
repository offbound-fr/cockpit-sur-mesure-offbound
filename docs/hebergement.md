# Hébergement et accès : tout sur Cloudflare

Le tableau de bord, ses données et sa mise à jour automatique vivent sur le compte Cloudflare du client. Un seul fournisseur, rien à maintenir. Relevé le **09/12/2026** sur les pages officielles citées. Les prix et les limites changent : relis la page avant de donner un chiffre au client, et dis-lui la date de lecture.

## Les règles de sécurité

1. **Aucune clé dans le dépôt**, ni dans le code du tableau de bord, ni dans un message de commit. Les clés vivent dans le coffre de l'ordinateur (`~/.config/secrets/api-keys.env`, droits `600`) et dans les secrets du Worker, saisis par la fenêtre masquée.
2. **Jamais de tableau de bord en ligne sans connexion.** Si la protection ne marche pas, la page refuse de s'ouvrir : on ne contourne pas ce refus.
3. **Clés en lecture seule** chaque fois que l'outil le permet.
4. **Les données du client restent chez lui** : son compte Cloudflare, jamais celui d'Offbound.
5. **Une sauvegarde** de la base avant toute modification de sa structure (export D1).

## Le choix en une ligne

| Pour qui | Les données | L'application | L'accès |
|---|---|---|---|
| Juste toi | Cloudflare D1 | Cloudflare Workers | Cloudflare Access avec ton adresse e-mail, plus le mot de passe du Cockpit |
| Ton équipe | Cloudflare D1 | Cloudflare Workers | Cloudflare Access avec une adresse e-mail par personne, plus le mot de passe du Cockpit |

Pour retirer quelqu'un de l'équipe, on enlève son adresse de la règle Cloudflare Access.

## Les pièces

- **D1** : base « managée, sans serveur », avec la sémantique SQL de SQLite, interrogeable depuis un Worker. https://developers.cloudflare.com/d1/
- **Limites du plan gratuit de D1** (lues le 09/12/2026) : 5 millions de lignes lues par jour, **100 000 lignes écrites par jour**, 5 Go de stockage au total, 500 Mo par base, 10 bases par compte. Les compteurs se remettent à zéro à 00:00 UTC ; au-delà, D1 renvoie des erreurs jusqu'à la remise à zéro. https://developers.cloudflare.com/d1/platform/pricing/ et https://developers.cloudflare.com/d1/platform/limits/
- **Un calcul à faire avec le client** : avec une synchronisation toutes les 30 minutes (48 passages par jour), 100 000 écritures par jour laissent environ 2 000 lignes écrites par passage, tous outils confondus (calcul d'après les limites ci-dessus). Écris seulement ce qui a changé (mise à jour par identifiant) ou réduis la fréquence des données qui bougent peu.
- **Workers** : l'application tourne sur Cloudflare Workers. Le Cockpit Offbound sait déjà s'y déployer, avec sa base D1 et son mot de passe (voir son `INSTALLATION.md`) : réutilise ce mécanisme, sans jamais le contourner.
- **Tâches planifiées** : les « Cron Triggers » associent une expression cron à un Worker, en UTC ; `*/30 * * * *` est donné en exemple. Nombre de tâches par compte : voir la page des limites. https://developers.cloudflare.com/workers/configuration/cron-triggers/ et https://developers.cloudflare.com/workers/platform/limits/
- **Cloudflare Access** met une couche de connexion devant l'application : par défaut tout est refusé tant qu'une règle ne l'autorise. La règle autorise les adresses e-mail choisies, qui reçoivent un code à chaque connexion. Le nombre d'utilisateurs du plan gratuit est à lire sur la page de tarifs Zero Trust le jour de l'installation. https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/
- **Les clés** vont dans les secrets du Worker, saisis par la fenêtre masquée, jamais dans le code ni dans le chat.

## La mise en place, dans l'ordre

1. **Compte Cloudflare au nom du client**, avec son adresse et sa carte si besoin (jamais celles d'Offbound). Double authentification activée.
2. **La base D1** créée sur son compte.
3. **Le Worker** de l'application, déployé depuis `mon-cockpit/app` (méthode du Cockpit Offbound), avec le mot de passe saisi dans la fenêtre masquée.
4. **La règle Cloudflare Access** devant l'adresse du tableau de bord : son adresse e-mail, ou une adresse par personne de l'équipe. Rien d'autre n'est autorisé.
5. **Les Cron Triggers** pour la synchronisation (30 minutes par défaut) et les automatisations.
6. **La preuve** : la page s'ouvre sur le téléphone du client après le code Access ; une adresse non autorisée est refusée ; sans connexion, la page ne s'affiche pas.

## La synchronisation, en bref

- Par défaut, **toutes les 30 minutes**, réglable par source dans `mon-cockpit/sync/frequences.json` : une donnée qui bouge peu (une facture) peut se lire une fois par jour, une donnée qui bouge vite (résultats de pub) plus souvent, dans la limite de ce que l'outil autorise (voir `modeles/catalogue-sources.md`).
- Une table `sync_etat` garde, pour chaque source, la dernière réussite, la dernière tentative et la dernière erreur (jamais une clé). L'écran affiche l'heure de dernière mise à jour et signale une source en retard.
- Un passage qui échoue **n'efface rien** : les anciennes données restent, avec leur heure.
- Une automatisation de la phase 6 qui envoie un message ne se déclenche qu'après le oui du client sur cet envoi.
