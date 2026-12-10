# Phase 5, la construction

Maintenant seulement, on construit. Tout est prêt : tes sources répondent (phase 3), tes données ont un endroit où vivre et se mettent à jour toutes seules (phase 4). On part du Cockpit Offbound comme exemple de design et de composants, et on l'adapte à ton plan de données. C'est ici que ta créativité parle : le Cockpit Offbound est un point de départ, pas une obligation.

## Ce que tu fais

1. **Dis où vous en êtes** : « Phase 5 sur 7. Je construis ton tableau de bord à partir de ton plan de données. Chaque chiffre affiché viendra d'une ligne du plan. »
2. **Montre ce qui est possible avant de coder.** Écris, en texte, une structure d'écrans par défaut adaptée à `activite.md` et au plan, et fais-la choisir. Sans inventer un seul chiffre : ce sont des schémas, pas des écrans remplis. Base par défaut :
   - **Accueil** : les chiffres clés du plan (4 à 6 maximum), l'heure de dernière mise à jour, et ce qui demande une décision aujourd'hui.
   - **Clients et suivi** : une fiche par client, avec ce qui le concerne dans toutes tes sources.
   - **Pipeline** : les prospects par étape, de la première prise de contact à la signature.
   - **Factures et impayés** : ce qui est dû, ce qui est en retard, depuis combien de temps.
   - **Modules selon l'activité** : pub Meta ou Google (une vue par client : on clique sur un client et on voit son propre tableau de bord), contenu LinkedIn et Instagram, SEO, abonnés et ventes, rendez-vous. Ne propose que les modules dont les sources sont branchées et testées.
   - **État des sources** : pour chaque source, sa dernière synchronisation, et un signal clair quand elle ne remonte plus.
3. **Fais choisir et personnaliser** : écrans à garder, à enlever, à ajouter. Demande son envie de style : l'ancien tableau de bord qu'il aimait, ses couleurs, un mélange. Note-le dans `mon-cockpit/activite.md`.
   - **Le design par défaut** : le composant « Corbel Sales Dashboard » de 21st.dev (https://21st.dev/@codeandchill/components/corbel-sales-dashboard). Ses cartes de chiffres, ses graphiques et son système de design (espacements, typographie, couleurs) servent de base visuelle. Montre-le au client, récupère son code depuis la page du composant (commande d'installation ou bouton de copie affichés sur la page), puis adapte-le à ses couleurs et à ses écrans. Les données affichées restent les siennes, jamais celles de l'exemple.
4. **Récupère la base.** Demande l'accord, puis :
   - Mac : `git clone https://github.com/offbound-fr/cockpit-offbound mon-cockpit/app`
   - Windows : `git clone https://github.com/offbound-fr/cockpit-offbound mon-cockpit\app`
   - Sans git : le zip https://github.com/offbound-fr/cockpit-offbound/archive/refs/heads/main.zip, dézippé pour que son contenu soit directement dans `mon-cockpit/app`.
   - Avec git, coupe le lien avec le dépôt d'Offbound pour que rien ne puisse y repartir : `git -C mon-cockpit/app remote remove origin`.
   - **Garde le fichier `LICENSE` de la base tel quel** (licence MIT, avec ses mentions de copyright d'origine) et ajoute la mention « construit à partir de Cockpit Offbound » dans le README du tableau de bord.
5. **Lis la base avant de la modifier** : son `AGENTS.md` (il demande de lire la documentation de sa version de Next.js dans `node_modules/next/dist/docs/` avant d'écrire du code), son `README.md`, et le code de `server/`, `components/`, `lib/`. Demande l'accord pour installer les dépendances (`npm ci`, Node.js 20.9 ou plus : vérifie `node -v`).
6. **Adapte la base au plan de données.** Les règles de construction :
   - **Le tableau de bord ne lit que le stockage de la phase 4**, jamais les outils directement. C'est ce qui permet l'heure de dernière mise à jour et le fonctionnement même quand un outil est en panne.
   - **Chaque chiffre affiché renvoie à sa ligne du plan** : un petit libellé « Source » (outil, ligne du plan, heure de lecture) visible au survol ou au toucher. Un chiffre sans ligne dans le plan n'est pas affiché.
   - **Rien d'inventé.** Pas de valeur de remplissage. Une donnée absente s'affiche « pas de donnée » avec la date de la dernière lecture, jamais `0`. Un `0` est une vraie valeur.
   - **Des données d'exemple seulement si le client le demande**, dans un mode séparé, avec un bandeau « Exemple » sur chaque écran. Jamais mélangées aux vraies données.
   - **L'heure de dernière mise à jour est visible** sur l'accueil et sur chaque écran qui dépend d'une source, avec un signal quand une source a plus de deux fois sa fréquence de retard.
   - **Une vue par client** quand le plan a des données par client : la liste des clients, et au clic, un tableau de bord propre à ce client (pas un simple tableau brut).
   - **Lisible sur téléphone** : une colonne, boutons faciles à toucher. Le client l'ouvrira dessus.
   - **Les écrans que le client écarte ne chargent rien** (pas de requête, pas de clé).
   - **Aucune clé dans le code**, aucune valeur réelle dans un fichier d'exemple.
   - Reprends du Cockpit Offbound ce qui sert (déploiement sur Cloudflare avec D1 et mot de passe, fiche entreprise, pipeline), et le style du composant Corbel Sales Dashboard pour les cartes et les graphiques. Pour les sources de factures, tu peux réutiliser ses connecteurs (Pennylane, Qonto, saisie à la main) comme scripts de synchronisation si le client utilise ces outils.
7. **Construis écran par écran**, en montrant chaque écran au client avant de passer au suivant, avec ses vraies données. Applique ses retours un par un.
8. **Vérifie en continu.** Lance les contrôles de la base (`npm run check`, `npm run lint`, `npm run build`) et corrige ce qui échoue sans désactiver une règle.
9. **Trace chaque chiffre.** Écris `mon-cockpit/chiffres-et-sources.md` : un tableau « écran, chiffre affiché, ligne du plan, source ». Relis-le avec le client.
10. **Teste le cas qui doit échouer.** Coupe volontairement une source (clé retirée dans l'environnement de test, jamais dans le coffre) : le tableau de bord doit dire clairement que cette source ne remonte plus, sans afficher de faux chiffre ni planter.
11. **Ouvre-le sur son téléphone**, par le chemin d'accès choisi en phase 4 (Cloudflare Access, puis le mot de passe du Cockpit).

## Preuve à montrer

- La structure d'écrans choisie et l'aperçu de chaque écran avec les vraies données.
- Le tableau `chiffres-et-sources.md` complet.
- Les sorties de `npm run check`, `npm run lint`, `npm run build`.
- La capture ou la description de l'écran quand une source est coupée.
- L'ouverture sur téléphone.
- Contrôle qu'aucune clé n'est dans le code (même recherche qu'en phase 3).

## Validée quand

- Chaque chiffre affiché est dans `chiffres-et-sources.md` et vient d'une ligne du plan.
- Aucun chiffre n'est inventé ni rempli par défaut.
- L'heure de dernière mise à jour est visible, et une source en panne se voit.
- Les trois contrôles passent.
- Le client l'a vu sur ordinateur et sur téléphone et dit que ça lui convient.

Mets à jour `progression.md` : phase 5 validée, avec la date. Annonce la phase 6.
