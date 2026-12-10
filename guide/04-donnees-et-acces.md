# Phase 4, où vivent tes données et comment tu y accèdes

Tes sources répondent (phase 3). Maintenant on range les données, on règle la mise à jour automatique et on protège l'accès. Tout se fait sur Cloudflare, sur le compte du client. On le prouve **avant** de dessiner les écrans.

Lis d'abord `docs/hebergement.md` en entier : les pièces (D1, Workers, Cron Triggers, Cloudflare Access), les limites relevées avec leurs sources, et les règles de sécurité.

## Ce que tu fais

1. **Dis où vous en êtes** : « Phase 4 sur 7. On range tes données sur Cloudflare, on règle la mise à jour automatique, puis on protège l'accès. »
2. **Pose une seule question** : « Ce tableau de bord, c'est juste pour toi ou pour ton équipe ? » Si c'est pour l'équipe, demande l'adresse e-mail de chaque personne. Note la réponse dans `progression.md` (« Choix faits »).
3. **Le compte Cloudflare.** S'il n'en a pas, guide-le pour le créer à son nom, avec la double authentification. Demande l'accord avant chaque création.
4. **Crée la base D1** sur son compte, avec son accord. Un schéma simple :
   - une table par famille de données du plan (par exemple factures, clients, prospects, résultats de pub), avec une colonne `source_ligne` (le numéro de la ligne du plan) et `lu_le` (l'heure de lecture) ;
   - une table `sync_etat` : pour chaque source, la dernière synchronisation réussie, la dernière tentative, la dernière erreur (sans clé), et le nombre de lignes lues.
   Les écritures sont des mises à jour par identifiant (on ne duplique pas une ligne déjà lue). Fais avec lui le calcul des écritures par jour (`docs/hebergement.md`).
5. **Écris la synchronisation**, une fonction par source, dans `mon-cockpit/sync/`, d'après les tests de la phase 3 : elle lit la source avec la clé des secrets du Worker (jamais écrite dans un fichier), écrit dans D1 et met à jour `sync_etat`. Une source qui échoue n'arrête pas les autres. Les sources en export CSV : un écran de dépôt du fichier dans le tableau de bord, lu à chaque passage.
6. **Range les clés dans les secrets du Worker**, par la fenêtre masquée, jamais par le chat.
7. **Règle la fréquence** avec les Cron Triggers : toutes les 30 minutes par défaut, réglable par source (dans `mon-cockpit/sync/frequences.json`, d'après la colonne « fréquence » du plan). Une donnée qui bouge peu (une facture) peut se lire une fois par jour. Respecte les limites de chaque outil (voir le catalogue).
8. **Pose une page témoin** : une page qui n'affiche que l'heure de dernière mise à jour de chaque source. Déploie-la sur Workers.
9. **Protège l'accès avec Cloudflare Access**, avec son accord : une règle devant l'adresse du tableau de bord qui n'autorise que son adresse e-mail (ou celles de l'équipe). Tout le reste est refusé. Le mot de passe du Cockpit Offbound s'ajoute en phase 5, en plus.
10. **Lance un premier passage complet** pour toutes les sources et montre le résultat dans `sync_etat`. Attends le deuxième passage automatique (30 minutes, ou une fréquence courte pour le test, remise ensuite) et montre qu'il a eu lieu sans toi.
11. **Prouve l'accès sur le vrai appareil.** Le client ouvre la page témoin **sur son téléphone, hors de son wifi** (données mobiles), après le code reçu par e-mail. Pour l'équipe, une personne autorisée se connecte. Puis une adresse non autorisée essaie et se fait refuser.
12. **Cherche le cas qui doit échouer.** Coupe une source (clé retirée de l'environnement de test, jamais du coffre) : `sync_etat` doit montrer l'erreur et l'ancienne heure de réussite, sans effacer les anciennes données.

## Preuve à montrer

- Le choix (juste toi ou équipe) et les adresses autorisées.
- Le contenu de `sync_etat` après deux passages automatiques.
- La page témoin ouverte sur le téléphone du client.
- Le refus d'une adresse non autorisée.
- Le résultat du test d'une source coupée.
- Aucune clé dans les fichiers (même recherche qu'en phase 3).

## Validée quand

- La base D1 existe sur le compte du client.
- Chaque source du plan est synchronisée automatiquement (ou déposée en CSV) et `sync_etat` le montre.
- L'heure de dernière mise à jour est lisible sur la page témoin.
- Le client a ouvert la page témoin sur son téléphone, et le refus d'une adresse non autorisée est prouvé.
- Le client a dit oui.

Mets à jour `progression.md` : phase 4 validée, avec la date et les choix faits. Annonce la phase 5.
