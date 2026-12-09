# Phase 6, les automatisations

Le tableau de bord montre. Les automatisations te préviennent. La première sert à ouvrir moins d'outils : un récap chaque matin qui te dit ce qui demande une décision. Tout est au choix du client, et rien ne part sans son oui.

## Ce que tu fais

1. **Dis où vous en êtes** : « Phase 6 sur 7. Je te propose des automatisations. Tu en prends ce que tu veux. Aucun message ne part sans ton oui. »
2. **Propose la liste, une question à la fois**, avec des choix. Ne propose que ce que le plan de données permet.

| N° | Automatisation | Ce qu'elle fait |
|---|---|---|
| 1 | Récap du matin | Un message à l'heure choisie (8 h par défaut) : qui n'a pas payé, qui est en retard, ce qui change depuis hier, et pour chaque impayé, la question « je relance ? oui / non » avec le texte du message déjà écrit |
| 2 | Alerte sur événement | Un message quand quelque chose se passe : facture envoyée, paiement reçu, nouveau prospect, résultat d'une campagne qui s'effondre |
| 3 | Source en panne | Un message quand une source ne remonte plus (la dernière synchro est trop vieille) |
| 4 | Relance de facture | Le texte d'une relance préparé pour un impayé, prêt à envoyer d'un clic quand tu dis oui |
| 5 | Envoi de facture par ton mail pro | Une facture préparée est envoyée depuis ton adresse professionnelle, seulement quand tu as dit oui sur ce message précis |

3. **Choisis le canal** : Telegram, Slack ou mail. Cherche la page officielle actuelle du canal avant de guider la création du bot ou de l'application (adresses dans `modeles/catalogue-sources.md`). Les clés (jeton du bot, identifiant du canal) vont dans la fenêtre masquée, comme en phase 3.
4. **La règle du oui.**
   - Un envoi (relance, facture, message à un client) n'est possible que si le client a répondu « oui » à cet envoi précis, après avoir vu le texte exact et le destinataire.
   - Pas de « oui » général, pas de « oui » valable pour toutes les relances à venir, pas de délai qui vaut accord. Pas de réponse = rien ne part.
   - Chaque envoi est écrit dans un journal (`mon-cockpit/journal-envois.md` ou une table du stockage) : date, destinataire, objet, « oui » donné par le client à telle heure.
5. **Une réponse « oui / non » demande qu'un programme écoute.** Explique-le simplement et choisis avec le client : sur un VPS, un petit programme qui tourne en permanence peut recevoir la réponse ; sans VPS, la réponse peut être un bouton dans le tableau de bord (il ouvre le récap, il appuie sur « Envoyer »). Cherche la page officielle du canal sur la façon de recevoir une réponse (pour Telegram, les boutons et la réception des réponses sont décrits dans le catalogue). Ne promets pas une fonction que la page officielle ne décrit pas.
6. **Construis une automatisation à la fois**, dans `mon-cockpit/automatisations/`, puis teste-la **sans envoyer à un vrai destinataire** : le premier test envoie le récap au client lui-même seulement.
7. **Teste le cas qui doit échouer** : le client répond « non », ne répond pas, ou la source est vide. Aucun envoi ne doit partir, et le journal doit le dire.
8. **Programme-les** avec le même planificateur que la synchronisation (phase 4), en indiquant l'heure et le fuseau (Europe/Paris, sauf demande contraire).

## Preuve à montrer

- Le récap du matin reçu par le client dans son canal, avec ses vrais impayés.
- Le test « non » et le test « sans réponse » : rien n'est parti, le journal le montre.
- Si un envoi a été activé : le texte montré, le oui du client, le message reçu, l'écriture dans le journal.
- L'heure programmée, et la prochaine exécution prévue.

## Validée quand

- Chaque automatisation choisie fonctionne, testée sur le client lui-même d'abord.
- Aucune automatisation n'envoie sans oui sur l'envoi précis, et c'est prouvé par les deux tests négatifs.
- Les clés sont dans le coffre ou les variables secrètes, jamais dans le code.
- Le client a dit oui.

Mets à jour `progression.md` : phase 6 validée, avec la date. Annonce la phase 7.
