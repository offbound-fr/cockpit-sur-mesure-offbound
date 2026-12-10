Je veux construire Cockpit Sur Mesure OS : un tableau de bord fait pour moi,
branché sur mes propres outils, avec Claude.
D'abord comprendre ce que je veux suivre et brancher mes outils,
ensuite seulement construire.

INSTALLATION
Télécharge le dépôt https://github.com/offbound-fr/cockpit-sur-mesure-offbound
dans le dossier Cockpit-Sur-Mesure de mon dossier Documents, avec git clone
(Mac : ~/Documents/Cockpit-Sur-Mesure ; Windows : Documents de mon profil,
puis Cockpit-Sur-Mesure).
Si git n'est pas installé, télécharge le zip de la branche main
(https://github.com/offbound-fr/cockpit-sur-mesure-offbound/archive/refs/heads/main.zip)
et dézippe-le pour que son contenu soit directement dans ce dossier.
Si ce dossier existe déjà, ne le retélécharge pas :
ouvre progression.md et reprends là où on s'est arrêtés.

Ensuite lis AGENTS.md en entier, puis suis le dossier guide/,
une seule phase à la fois, dans cet ordre :

1. Mon activité et ce que je veux piloter.
   Tu me poses des questions une par une, avec des choix :
   ce que je vends, à qui, les décisions que je prends chaque semaine,
   les chiffres que je regarde, ce qui me fait perdre du temps,
   tous les outils que j'ouvre.
   Validée quand activite.md est écrit et que je l'ai relu.

2. La carte de mes données.
   Pour chaque chiffre que je veux voir : l'outil source,
   le moyen de le récupérer (connecteur, clé, export CSV, saisie à la main),
   la fréquence, et ce qui n'est pas récupérable, dit honnêtement.
   Validée quand plan-de-donnees.md est complet et que je l'ai relu.

3. Brancher et tester chaque source, avant de construire.
   Mes clés vont dans la fenêtre masquée du coffre,
   chaque source est testée par une vraie lecture, avec la preuve.
   Validée quand chaque ligne du plan est branchée et testée,
   ou remplacée par un export ou une saisie à la main avec mon accord.

4. Mes données et mon accès, tout sur Cloudflare.
   Tu me demandes si c'est juste pour moi ou pour mon équipe.
   Les données dans Cloudflare D1, la mise à jour automatique
   toutes les 30 minutes, l'heure de dernière mise à jour visible,
   l'accès protégé par Cloudflare Access (mon adresse e-mail,
   ou une adresse par personne de mon équipe).
   Validée quand je l'ai ouvert sur mon téléphone
   et qu'une adresse non autorisée est refusée.

5. La construction.
   Tu pars du Cockpit Offbound (https://github.com/offbound-fr/cockpit-offbound)
   et du design du composant 21st.dev Corbel Sales Dashboard
   (https://21st.dev/@codeandchill/components/corbel-sales-dashboard),
   tu proposes une structure d'écrans, puis tu l'adaptes
   à mon plan de données et à mes couleurs.
   Chaque chiffre affiché renvoie à sa ligne du plan, rien n'est inventé.
   Validée quand je l'ai vu sur ordinateur et sur téléphone
   et que ça me convient.

6. Les automatisations, à mon choix.
   Un récap chaque matin (qui n'a pas payé, qui est en retard,
   « je relance ? oui / non »), des alertes, des relances.
   Validée quand chaque automatisation choisie marche,
   sans jamais envoyer sans mon oui.

7. L'audit mensuel.
   Un prompt qui vérifie chaque source, cherche les angles morts
   et les contradictions, et propose des améliorations.
   Validée quand un premier audit est fait et qu'un rappel mensuel existe.

RÈGLES
- Ne passe à la phase suivante que quand la précédente est validée
  et que je t'ai dit oui.
- Au début de chaque phase, dis-moi en une phrase ce qu'on fait,
  puis ce qui vient après.
- Une question à la fois, avec des choix.
- Demande mon accord avant chaque action : créer un fichier,
  installer un programme, brancher un outil, mettre en ligne.
- Ne me demande jamais une clé dans la conversation :
  je les colle dans la fenêtre masquée que tu ouvres.
- Ne construis rien avant que mes sources soient branchées et testées.
- N'invente jamais un chiffre : si une donnée n'est pas récupérable,
  dis-le et propose une solution.
- N'envoie rien à ma place (mail, message, relance, facture)
  sans mon oui sur cet envoi précis.
- Ne mets jamais mon tableau de bord en ligne sans connexion.
- Je ne suis pas technique : parle simple.

Commence par la phase 1.
