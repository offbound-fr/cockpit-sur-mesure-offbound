# Prompt d'audit mensuel

À coller dans l'onglet Code de Claude Desktop, dans ton dossier Cockpit Sur Mesure, une fois par mois (le 1er, par exemple). Claude ne modifie rien sans ton accord : il lit, il compare, il te dit ce qu'il trouve.

```txt
Fais l'audit mensuel de mon Cockpit Sur Mesure. Ouvre mon dossier Cockpit-Sur-Mesure, lis AGENTS.md puis guide/07-audit-mensuel.md, et suis-le. Tu ne modifies rien, tu ne supprimes rien et tu n'envoies rien sans mon accord. Tu ne me demandes jamais une clé dans la conversation et tu n'affiches jamais la valeur d'une clé.

Vérifie chaque ligne de mon plan de données (mon-cockpit/plan-de-donnees.md) : la dernière synchronisation, le nombre de lignes lues ce mois-ci comparé au mois dernier, les valeurs vides ou à zéro depuis plusieurs jours, et les clés qui expirent ou qui ne répondent plus. Dis-moi ce qui ne remonte plus.

Cherche ensuite les angles morts : les décisions et les outils de mon fichier activite.md qui n'ont aucun chiffre dans le tableau de bord, et les chiffres du tableau de bord que personne ne regarde plus. Cherche les contradictions : deux chiffres qui devraient être égaux et qui ne le sont pas (par exemple une facture payée dans l'outil de facturation mais absente de la banque), et des chiffres qui racontent des histoires opposées.

Termine par un rapport court dans mon-cockpit/audits/AAAA-MM.md : ce qui va bien, ce qui est cassé, les angles morts, les contradictions, et trois améliorations classées par intérêt, avec pour chacune ce que ça demande. N'invente aucun chiffre : chaque constat cite sa ligne du plan et la date de sa dernière lecture.
```
