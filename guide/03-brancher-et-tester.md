# Phase 3, brancher et tester chaque source avant de construire

C'est la phase qui évite de construire dans le vide. Chaque ligne du plan de données est branchée, puis testée par une vraie lecture. Si une source résiste (clé refusée, droits manquants, pas d'API), on le découvre ici, pas au milieu de la construction.

## Ce que tu fais

1. **Dis où vous en êtes** : « Phase 3 sur 7. On branche tes outils un par un et on prouve que chacun répond. Rien n'est construit tant que ce n'est pas fait. »
2. **Établis l'ordre de travail** avec le client, d'après `plan-de-donnees.md` : commence par les sources les plus simples (celles qui n'ont pas besoin de créer une application), garde les plus pénibles pour la fin (Meta Developers, par exemple, voir le pas-à-pas du catalogue). Annonce « qui fait quoi » : ce que le client fait dans l'outil (créer la clé), ce que tu fais (la ranger, la tester).
3. **Prépare le coffre**, avec accord (Mac : le coffre existe peut-être déjà, vérifie d'abord avec `ls -l ~/.config/secrets/api-keys.env`). Les scripts de la fenêtre masquée sont dans `scripts/`.
4. **Pour chaque source, dans cet ordre :**
   1. Dis en une phrase à quoi servira la clé ou l'accès.
   2. **Cherche la page officielle actuelle** de l'outil (adresse de départ dans `modeles/catalogue-sources.md`) et ne donne au client que ce que tu y as lu. Guide-le écran par écran, une action à la fois, et attends sa réponse. Demande-lui une clé **en lecture seule** chaque fois que l'outil le permet.
   3. Demande-lui de laisser la page de la clé ouverte dans un onglet : beaucoup d'outils n'affichent la clé qu'une fois.
   4. Quand plusieurs clés sont prêtes, ouvre **une seule fenêtre** pour toutes. Explique d'abord : « Une fenêtre va s'ouvrir avec un champ par outil. Tu colles chaque clé dans son champ, elle s'affiche en points. »
      - Mac : `bash scripts/ajouter-cles.sh NOM_1 "Outil 1" NOM_2 "Outil 2"`
      - Windows : `powershell -ExecutionPolicy Bypass -File scripts\windows\ajouter-cles.ps1 NOM_1 "Outil 1" NOM_2 "Outil 2"`
      Le script répond « clés enregistrées : NOM (N caractères) » : montre cette ligne, c'est la preuve du rangement. Dix clés au maximum par fenêtre. Une clé isolée plus tard : `ajouter-cle`.
   5. **Teste par une vraie lecture**, en lecture seule, avec la clé lue dans le coffre sans l'afficher (Mac : `grep '^NOM=' ~/.config/secrets/api-keys.env | cut -d= -f2-`). Montre : la requête (sans la clé), le nombre de lignes lues, et trois valeurs réelles que le client doit reconnaître. Pour une source en export CSV : ouvre le fichier déposé et montre ses colonnes et trois lignes.
   6. **Cherche le cas qui doit échouer.** Lance une fois le test avec une mauvaise clé (par exemple en retirant un caractère dans la variable d'environnement du test, jamais dans le coffre) et montre que l'erreur est claire. Un test qui n'échoue jamais ne prouve rien.
   7. **Mets à jour la ligne du plan** : statut `branchée et testée`, date du test.
5. **Si une source résiste**, dis-le en une phrase et propose, au choix du client : réessayer avec l'aide de la page officielle, remplacer par un export CSV, remplacer par une saisie à la main, ou abandonner la ligne. Écris la décision dans le plan (« remplacée par CSV » avec la date et l'accord du client).
6. **Une clé ne reste utile que si elle sert.** Si une clé rangée n'est utilisée par aucune ligne validée, propose de la retirer du coffre avec l'accord du client (un commentaire `# retirée le AAAA-MM-JJ` suffit, sans supprimer la ligne d'un coup).
7. **Fais le bilan.** Affiche le plan mis à jour : combien de lignes branchées et testées, combien remplacées, combien abandonnées.

## Preuve à montrer

- Pour chaque ligne : la requête (sans clé), le nombre de lignes lues, trois valeurs que le client a reconnues, et le résultat du test qui devait échouer.
- La sortie du script de rangement : « clés enregistrées : ... » (noms et longueurs, jamais les valeurs).
- Le plan de données avec tous les statuts à jour.
- Contrôle qu'aucune clé n'a fuité dans les fichiers du dossier (Mac : `grep -rIl -E '(sk_live|sk_test|rk_live|EAA[A-Za-z0-9]{20,}|xox[bp]-|ghp_)' mon-cockpit --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null | head`, réponse attendue : vide ; le guide du dépôt lui-même contient ces motifs, c'est pourquoi on ne cherche que dans `mon-cockpit`).

## Validée quand

- Chaque ligne du plan est « branchée et testée » ou « remplacée par CSV » ou « remplacée par saisie à la main » ou « abandonnée », avec l'accord écrit du client.
- Aucune ligne n'est restée « à brancher ».
- Chaque clé est dans le coffre, jamais dans un fichier du dossier.
- Le client a relu le bilan et a dit oui.

Mets à jour `progression.md` : phase 3 validée, avec la liste des sources et la date. Annonce la phase 4.
