# Phase 1, ton activité et ce que tu veux piloter

Avant de parler d'outils, on met à plat ce que tu fais et ce que tu regardes. C'est cette phase qui décide de tout le reste : un tableau de bord utile répond aux décisions que tu prends, pas aux outils que tu as.

## Ce que tu fais

1. **Dis où vous en êtes** : « Phase 1 sur 7. D'abord je te pose des questions sur ton activité, ensuite on dresse la carte de tes données, ensuite on branche tes outils, et seulement après on construit. »
2. **Demande l'accord** pour créer le dossier `mon-cockpit/` à la racine du dossier du dépôt (c'est là que tout ce qui est à toi sera rangé, et il ne part jamais dans le dépôt).
   - Mac : `mkdir -p mon-cockpit`
   - Windows : `New-Item -ItemType Directory -Force mon-cockpit`
3. **Pose les questions une par une**, avec des choix et toujours « Autre ». Écris chaque réponse dans `mon-cockpit/activite.md` au fur et à mesure.

| N° | Question | Choix proposés |
|---|---|---|
| 1 | Qu'est-ce que tu vends ? | Un service récurrent (abonnement, gestion mensuelle) / Des missions ponctuelles / Des produits / Une formation ou un accompagnement / Autre |
| 2 | À qui ? | Des petites entreprises / Des marques et du e-commerce / Des particuliers / Des grands comptes / Autre |
| 3 | Combien de clients actifs en ce moment, à peu près ? | 1 à 5 / 6 à 15 / 16 à 50 / Plus de 50 |
| 4 | Quelles décisions prends-tu chaque semaine ? (plusieurs choix) | Qui relancer pour un paiement / Quel client est en difficulté / Où mettre le budget (pub, contenu) / Quel prospect appeler / Quelle tâche passe en premier / Autre |
| 5 | Quels chiffres regardes-tu aujourd'hui, à la main ou dans un outil ? (plusieurs choix, puis demande de préciser) | Chiffre d'affaires / Encaissé et impayés / Résultats des campagnes de pub / Audience et statistiques de contenu / Pipeline de prospects / Rendez-vous de la semaine / Autre |
| 6 | Qu'est-ce qui te fait perdre du temps chaque semaine ? | Réponse libre, une ou deux choses |
| 7 | Quels outils ouvres-tu dans une semaine normale ? Fais-moi la liste complète, même ceux que tu trouves minables. | Réponse libre, puis propose la liste du catalogue (`modeles/catalogue-sources.md`) pour qu'il n'en oublie pas |
| 8 | Qui d'autre doit voir ce tableau de bord ? | Juste moi / Mon équipe (combien de personnes ?) / Mes clients (une vue par client) |
| 9 | Qu'est-ce qui te ferait dire « ce tableau de bord me sert vraiment » dans un mois ? | Réponse libre |

4. **Un tableau de bord est modulable.** Dis-le : quelqu'un qui fait de la pub aura des écrans de résultats par client ; quelqu'un qui fait du SEO aura des positions et du trafic ; quelqu'un qui vend de la formation aura des inscrits. On ne garde que ce qui sert à ses décisions.
5. **Reformule** : écris la page `mon-cockpit/activite.md` (activité, décisions de la semaine, chiffres regardés, temps perdu, liste des outils, qui voit le tableau de bord) et lis-la au client. Corrige avec lui.
6. **Annonce la phase 2** en une phrase.

## Preuve à montrer

- Le contenu de `mon-cockpit/activite.md`.
- Pas de crochet restant dedans :
  - Mac : `grep -c '\[' mon-cockpit/activite.md` (réponse attendue : 0)
  - Windows : `(Select-String -Path mon-cockpit\activite.md -Pattern '\[').Count`

## Validée quand

- `activite.md` contient les neuf réponses, avec la liste complète des outils.
- Les « décisions de la semaine » et les « chiffres regardés » sont écrits avec les mots du client.
- Le client a relu et a dit oui.

Mets à jour `progression.md` : phase 1 validée, avec la date.
