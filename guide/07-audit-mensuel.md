# Phase 7, l'audit mensuel

Un tableau de bord vieillit : une clé expire, un outil change, une décision n'a plus de chiffre. Cette phase installe un rendez-vous mensuel avec Claude, qui contrôle chaque source et cherche ce que tu ne vois pas.

## Ce que tu fais

1. **Dis où vous en êtes** : « Phase 7 sur 7, la dernière. J'installe ton audit mensuel. »
2. **Demande l'accord**, puis crée le dossier des rapports : `mon-cockpit/audits/` (Mac : `mkdir -p mon-cockpit/audits`, Windows : `New-Item -ItemType Directory -Force mon-cockpit\audits`).
3. **Montre le prompt d'audit** (`modeles/prompt-audit-mensuel.md`) et explique en trois phrases ce qu'il fait :
   - il vérifie chaque ligne du plan : la dernière synchronisation, le volume lu par rapport au mois dernier, les valeurs vides ou à zéro depuis plusieurs jours, les clés qui expirent ;
   - il cherche les angles morts : une décision de ta semaine sans chiffre, un outil de ta liste qui n'est pas branché, un chiffre que personne ne regarde ;
   - il cherche les contradictions : deux chiffres qui devraient être égaux et qui ne le sont pas, ou qui racontent des histoires opposées.
4. **Fais le premier audit avec lui, maintenant**, en suivant le prompt, pour qu'il voie un vrai rapport. Pour chaque constat, cite la ligne du plan et la date de dernière lecture. **Mesure la distribution, pas la présence** : un champ qui existe n'est pas une donnée exploitable (combien de valeurs vides, combien à zéro, depuis quand). Dis ce que tu as pu vérifier et ce que tu n'as pas pu.
5. **Écris le rapport** dans `mon-cockpit/audits/AAAA-MM.md` : ce qui va bien, ce qui est cassé, les angles morts, les contradictions, trois améliorations classées avec leur coût. Ne modifie rien sans accord.
6. **Programme le rappel** avec le client : une date par mois, dans son agenda ou dans le récap du matin (`guide/06-automatisations.md`), avec la phrase à coller : « Fais l'audit mensuel de mon Cockpit Sur Mesure. » (le prompt complet est dans `modeles/prompt-audit-mensuel.md`).
7. **Rappelle les mises à jour** : « Mets à jour mon Cockpit Sur Mesure » met à jour le guide, jamais ton tableau de bord.

## Preuve à montrer

- Le premier rapport `mon-cockpit/audits/AAAA-MM.md`, avec ses constats sourcés.
- La liste de ce qui n'a pas pu être vérifié.
- Le rappel mensuel programmé.

## Validée quand

- Un premier audit a été fait, et chaque constat renvoie à une ligne du plan et à une date.
- Les trois améliorations proposées sont écrites, et le client a choisi lesquelles faire (ou aucune).
- Le rappel mensuel existe.
- Le client a dit oui.

Mets à jour `progression.md` : phase 7 validée. Dis au client que son Cockpit Sur Mesure est installé et rappelle-lui les phrases utiles : « Brancher un nouvel outil », « Quelque chose ne remonte plus », « Fais l'audit mensuel ».
