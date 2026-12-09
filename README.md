# Cockpit Sur Mesure OS™

Ton tableau de bord, construit avec Claude, branché sur **tes** outils. Tu n'as rien à coder. Tu colles un seul texte, Claude te guide en sept phases et ne passe à la suivante que quand la précédente est validée.

Ce dépôt est le grand frère de [Cockpit Offbound](https://github.com/offbound-fr/cockpit-offbound), qui reste disponible : celui-ci te donne des écrans tout faits (Pennylane, Qonto, agenda, Notion) en vingt minutes. Cockpit Sur Mesure part de toi : tes outils, tes chiffres, tes écrans.

## La différence

On prépare d'abord, on construit ensuite. Claude commence par comprendre ton activité, dresse la liste de tes chiffres, branche et teste chaque outil, choisit où vivent tes données. Et seulement après, il construit. C'est ce qui évite de bâtir un tableau de bord avant d'avoir branché les outils.

## Ce que tu auras à la fin

- Un plan de données : pour chaque chiffre, d'où il vient et comment il est récupéré.
- Tes outils branchés et testés, avec tes clés rangées dans un coffre sur ton ordinateur (jamais dans le chat, jamais dans le dépôt).
- Un tableau de bord qui se met à jour tout seul (toutes les 30 minutes par défaut), avec l'heure de dernière mise à jour affichée.
- Un accès protégé : sur ton téléphone avec Tailscale si c'est juste pour toi, ou avec un compte par personne si c'est pour ton équipe. Jamais de tableau de bord en ligne sans connexion.
- Des automatisations à ton choix, comme un récap chaque matin (qui n'a pas payé, qui est en retard, « je relance ? oui / non »). Rien ne part sans ton oui.
- Un audit mensuel qui cherche les sources qui ne remontent plus, les angles morts et les contradictions.

## Ce qu'il te faut avant

- Claude Desktop sur Mac ou Windows, avec l'onglet Code.
- La liste de tes outils (même ceux que tu trouves minables).
- Une à deux soirées.
- Selon ton choix d'accès : un petit serveur loué (quelques euros par mois, voir `docs/hebergement.md`) pour toi seul, ou un compte Vercel et un compte Supabase pour ton équipe.

## Les 3 gestes

1. Ouvre l'onglet Code de Claude Desktop et choisis ton dossier Documents.
2. Copie le contenu de `PROMPT-D-ENTREE.md` (le même texte est dans le module Notion).
3. Colle-le dans la conversation et appuie sur Entrée.

## Les sept phases

1. Ton activité et ce que tu veux piloter (`guide/01-activite.md`)
2. La carte des données (`guide/02-carte-des-donnees.md`)
3. Brancher et tester chaque source (`guide/03-brancher-et-tester.md`)
4. Où vivent tes données et comment tu y accèdes (`guide/04-donnees-et-acces.md`)
5. La construction (`guide/05-construction.md`)
6. Les automatisations (`guide/06-automatisations.md`)
7. L'audit mensuel (`guide/07-audit-mensuel.md`)

## Dans le dépôt

- `modeles/plan-de-donnees.md` : le modèle du plan de données.
- `modeles/catalogue-sources.md` : pour dix-sept outils courants, comment récupérer la donnée, avec le lien de la documentation officielle (relevé le 09/12/2026, avec ce qui n'a pas pu être vérifié). Le pas-à-pas Meta Developers y figure.
- `modeles/prompt-audit-mensuel.md` : le prompt de l'audit.
- `docs/hebergement.md` : VPS et Tailscale, Vercel avec comptes, Supabase, Cloudflare, et les règles de sécurité.
- `scripts/` : la fenêtre masquée qui range tes clés (Mac et Windows).

## Ce qui reste chez toi

`mon-cockpit/` (ton activité, ton plan de données, ton tableau de bord) et `progression.md` sont sur ton ordinateur et ne partent jamais dans le dépôt.

## Reprendre et mettre à jour

Coupé en route ? Recolle le même prompt : Claude relit `progression.md` et reprend là où vous en étiez.

```
Mets à jour mon Cockpit Sur Mesure
```

Cette phrase met à jour le guide, jamais ton tableau de bord.

## Licence

MIT. Le tableau de bord que Claude construit part du Cockpit Offbound, lui-même construit d'après Cockpit de 0xLoucash et Kargul Studio (MIT) : leur fichier `LICENSE` est conservé tel quel.
