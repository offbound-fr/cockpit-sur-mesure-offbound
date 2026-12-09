# Phase 4, où vivent tes données et comment tu y accèdes

Tes sources répondent (phase 3). Maintenant on décide où les données sont rangées, qui peut ouvrir le tableau de bord, et comment il se met à jour tout seul. On met tout en place et on le prouve **avant** de dessiner les écrans.

Lis d'abord `docs/hebergement.md` en entier : il contient les étapes, les coûts relevés (avec leurs sources) et les règles de sécurité de chaque option.

## Ce que tu fais

1. **Dis où vous en êtes** : « Phase 4 sur 7. On choisit où vivent tes données et comment tu ouvres ton tableau de bord, puis on règle la mise à jour automatique. »
2. **Pose les deux questions**, une à la fois, et note les réponses dans `progression.md`.

   **Question A, les données.** « As-tu déjà un serveur (un VPS) qui tourne tout le temps ? »
   - Oui : **les données vont sur ce serveur.** Tout au même endroit, rien à payer en plus, rien d'exposé.
   - Non, et il n'est pas chez Cloudflare seulement : **Supabase.**
   - Non, et il n'utilise que Cloudflare : **Cloudflare (D1).**
   Explique le choix en une phrase et justifie-le avec `docs/hebergement.md`.

   **Question B, l'accès.** « Ce tableau de bord, c'est juste pour toi ou pour ton équipe ? »
   - **Juste pour toi** : un VPS pas cher qui tourne 24 h sur 24 (ton ordinateur peut être éteint), plus l'application Tailscale sur ton téléphone et ton ordinateur. Tu l'ouvres de partout, et rien n'est exposé sur internet. S'il n'a pas de VPS, propose d'en louer un (coût relevé dans `docs/hebergement.md`) et dis que les données vont alors dessus. S'il refuse, retombe sur l'option « équipe » avec un seul compte.
   - **Pour ton équipe** : hébergement sur Vercel avec un écran de connexion et **un compte par personne**. Les données sont dans Supabase (la connexion et les données au même endroit). Dis honnêtement le coût et la condition d'usage relevés dans `docs/hebergement.md` (le plan gratuit de Vercel est réservé à un usage non commercial : un tableau de bord d'entreprise demande le plan payant).
   - Cas particulier, seulement chez Cloudflare : l'application et les données restent sur Cloudflare (Workers et D1), protégées par Cloudflare Access ou par la connexion du Cockpit Offbound.
   - Cas à trancher avec le client : il a un VPS **et** une équipe. Deux chemins : tout sur le VPS, ouvert à l'équipe par Tailscale (les comptes de l'équipe sont ajoutés au même réseau privé), ou l'application sur Vercel avec les données dans Supabase. Expose les deux, avec leurs coûts, et fais choisir.
   - **Dans tous les cas : jamais de tableau de bord en ligne sans connexion.**
3. **Écris la décision** dans `progression.md` (« Choix faits ») et dans `mon-cockpit/activite.md`, avec la raison.
4. **Demande l'accord**, puis **mets en place l'accès**, étape par étape avec `docs/hebergement.md` et la page officielle actuelle de chaque service (adresses dans le document) :
   - VPS + Tailscale : serveur créé, mises à jour de sécurité, pare-feu qui ne laisse rien d'ouvert à part l'accès d'administration, Tailscale installé sur le serveur et sur le téléphone, expiration de la clé du serveur désactivée.
   - Supabase : projet créé, **RLS activée sur chaque table**, clé secrète côté serveur seulement.
   - Vercel : projet créé, connexion par compte, inscription libre désactivée, un compte par personne.
   - Cloudflare : base D1 créée, application protégée.
   Les clés et mots de passe passent par la fenêtre masquée (`scripts/ajouter-cles.sh` ou `scripts/windows/ajouter-cles.ps1`) ou par les variables secrètes du service, jamais par le chat.
5. **Crée le stockage.** Un schéma simple :
   - une table par famille de données du plan (par exemple factures, clients, prospects, résultats de pub), avec une colonne `source_ligne` (le numéro de la ligne du plan) et `lu_le` (l'heure de lecture) ;
   - une table `sync_etat` : pour chaque source, la dernière synchronisation réussie, la dernière tentative, la dernière erreur (sans clé), et le nombre de lignes lues.
   Les écritures sont des mises à jour par identifiant (on ne duplique pas une ligne déjà lue).
6. **Écris un script de synchronisation par source**, dans `mon-cockpit/sync/`, d'après les tests de la phase 3 : il lit la source avec la clé de l'environnement (jamais écrite dans le fichier), écrit dans le stockage, et met à jour `sync_etat`. Un script qui échoue n'arrête pas les autres. Les sources en export CSV : un dossier de dépôt surveillé, lu à chaque passage.
7. **Règle la fréquence** : toutes les 30 minutes par défaut, réglable par source (dans `mon-cockpit/sync/frequences.json`, d'après la colonne « fréquence » du plan). Une donnée qui bouge peu (une facture) peut se lire une fois par jour. Respecte les limites de chaque outil (voir le catalogue).
   - VPS : un programme planifié sur le serveur (cron ou minuteur système).
   - Supabase : une planification interne qui appelle la fonction de synchronisation.
   - Vercel : attention, sur le plan gratuit les tâches planifiées ne peuvent avoir lieu qu'une fois par jour ; toutes les 30 minutes demande le plan payant, ou une synchronisation planifiée ailleurs (Supabase, VPS).
   - Cloudflare : les tâches planifiées (Cron Triggers). Attention aux limites d'écriture du plan gratuit D1 (calcul dans `docs/hebergement.md`).
8. **Lance un premier passage complet** pour toutes les sources et montre le résultat dans `sync_etat`. Attends le deuxième passage automatique (30 minutes, ou une fréquence courte pour le test, remise ensuite) et montre qu'il a eu lieu sans toi.
9. **Pose une page témoin** : une page vide qui n'affiche que l'heure de dernière mise à jour de chaque source. C'est elle qu'on ouvre pour prouver l'accès.
10. **Prouve l'accès sur le vrai appareil.**
    - Juste toi : le client ouvre la page témoin **sur son téléphone, hors de son wifi** (données mobiles), Tailscale actif. Puis tu prouves que rien n'est exposé : depuis un appareil sans Tailscale, l'adresse publique du serveur ne répond pas sur le port de l'application.
    - Équipe : une personne se connecte avec son compte, une autre adresse non invitée essaie de s'inscrire et échoue, et la page témoin demande bien une connexion quand on l'ouvre sans être connecté.
11. **Cherche le cas qui doit échouer.** Coupe une source (clé retirée de l'environnement de test) : `sync_etat` doit montrer l'erreur et l'ancienne heure de réussite, sans effacer les anciennes données.

## Preuve à montrer

- La décision (données, accès) avec sa raison.
- Le contenu de `sync_etat` après deux passages automatiques.
- La page témoin ouverte sur le téléphone du client.
- La preuve de protection (test hors Tailscale, ou test sans connexion).
- Le résultat du test d'une source coupée.
- Aucune clé dans les fichiers (même recherche qu'en phase 3).

## Validée quand

- Le stockage existe, protégé (RLS, connexion ou accès privé).
- Chaque source du plan est synchronisée automatiquement (ou déposée en CSV) et `sync_etat` le montre.
- L'heure de dernière mise à jour est lisible sur la page témoin.
- Le client a ouvert la page témoin sur son téléphone, et la protection est prouvée.
- Le client a dit oui.

Mets à jour `progression.md` : phase 4 validée, avec la date et les choix faits. Annonce la phase 5.
