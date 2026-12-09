# Phase 2, la carte des données

On écrit, pour chaque chiffre que tu veux voir, d'où il vient et comment on va le chercher. On ne branche encore rien. On se met d'accord sur ce qui est possible, et on dit honnêtement ce qui ne l'est pas.

## Ce que tu fais

1. **Dis où vous en êtes** : « Phase 2 sur 7. Je dresse la carte : pour chaque chiffre, l'outil, le moyen de le récupérer, à quelle fréquence. »
2. **Relis** `mon-cockpit/activite.md` et `modeles/catalogue-sources.md`.
3. **Demande l'accord**, puis copie `modeles/plan-de-donnees.md` dans `mon-cockpit/plan-de-donnees.md`.
   - Mac : `cp modeles/plan-de-donnees.md mon-cockpit/plan-de-donnees.md`
   - Windows : `Copy-Item modeles\plan-de-donnees.md mon-cockpit\plan-de-donnees.md`
4. **Une ligne par chiffre voulu.** Pars des « chiffres regardés » et des « décisions de la semaine » de la phase 1. Pour chaque ligne, remplis avec lui :
   - le chiffre voulu, avec ses mots (« mes clients qui n'ont pas payé ») ;
   - l'outil source ;
   - le moyen de le récupérer, un seul parmi : **connecteur MCP officiel**, **clé API**, **export CSV planifié**, **saisie à la main** ;
   - la fréquence (30 minutes par défaut ; une fois par jour suffit souvent pour une donnée qui bouge peu) ;
   - la décision que ce chiffre éclaire ;
   - le statut : `à brancher`.
5. **Ce qui n'est pas récupérable, tu le dis maintenant.** Cherche la page officielle de l'outil et lis ce qu'elle permet avant d'écrire « API ». Cas fréquents, d'après le catalogue : les statistiques d'un profil LinkedIn personnel n'ont pas d'API simple (export CSV manuel ou outil tiers) ; Instagram demande un compte professionnel ; la pub Meta demande une application Meta Developers. Pour chaque cas, propose la solution de remplacement (export CSV, saisie à la main, outil tiers) ou la suppression de la ligne, et laisse le client choisir.
6. **Distingue deux usages d'un connecteur MCP.** Un connecteur de Claude sert à lire une donnée pendant une conversation (test, question ponctuelle). La synchronisation automatique toutes les 30 minutes, elle, tourne sans Claude : elle a besoin d'une clé API ou d'un export. Pour une source reliée seulement par un connecteur, écris « test seulement, pas de synchronisation automatique » dans la ligne.
7. **Demande les clés dont tu auras besoin, sans les demander.** Écris dans le plan la liste des noms de clés (`META_ACCESS_TOKEN`, `STRIPE_RESTRICTED_KEY`...) : ce sont des noms, pas des valeurs.
8. **Montre le plan en entier**, lis-le avec le client, retire ce qui n'est pas utile, ajoute ce qui manque. Rappelle la règle : un chiffre sans ligne dans ce plan n'apparaîtra pas dans le tableau de bord.
9. **Annonce la phase 3** : on branche et on teste chaque ligne, avant de construire quoi que ce soit.

## Preuve à montrer

- Le tableau du plan de données, complet.
- Le nombre de lignes par moyen de récupération (clé API : N, export : N, saisie à la main : N, test seulement : N).
- La liste des lignes marquées « non récupérable tel quel » avec le remplacement choisi.

## Validée quand

- Chaque chiffre voulu a une ligne avec son outil, son moyen, sa fréquence et sa décision.
- Chaque affirmation « il y a une API » s'appuie sur une page officielle lue (le lien est dans le catalogue ou dans la ligne).
- Ce qui n'est pas récupérable est écrit, avec la solution de remplacement acceptée par le client.
- Le client a relu le plan et a dit oui.

Mets à jour `progression.md` : phase 2 validée, avec la date.
