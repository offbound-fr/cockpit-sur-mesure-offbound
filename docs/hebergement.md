# Hébergement et accès

Où vivent tes données, et comment tu ouvres ton tableau de bord. Relevé le **09/12/2026** sur les pages officielles citées. Les prix et les limites changent : relis la page avant de donner un chiffre au client, et dis-lui la date de lecture. « Non vérifié » veut dire que la page ne le dit pas ou ne s'est pas ouverte.

## Les règles de sécurité (valables partout)

1. **Aucune clé dans le dépôt**, ni dans le code du tableau de bord, ni dans un message de commit. Les clés vivent dans le coffre (`~/.config/secrets/api-keys.env`, droits `600`), dans un fichier du même format sur le serveur (droits `600`), ou dans les variables secrètes du service d'hébergement.
2. **Jamais de tableau de bord en ligne sans connexion.** Si la protection ne marche pas, la page refuse de s'ouvrir : on ne contourne pas ce refus.
3. **Rien d'exposé sans protection.** Un serveur qui héberge le tableau de bord n'ouvre aucun port à internet pour lui. Sur le VPS, l'application écoute seulement en local (`127.0.0.1`) et c'est Tailscale qui l'ouvre au réseau privé.
4. **Clés en lecture seule** chaque fois que l'outil le permet.
5. **Une table de base de données sans protection est ouverte** : sur Supabase, la sécurité ligne par ligne (RLS) est activée sur chaque table.
6. **Les données du client restent chez lui** : sa base, son serveur, ses comptes. Jamais le compte d'Offbound.
7. **Une sauvegarde** de la base avant toute modification de sa structure.

## Le choix en quelques lignes

| Situation | Les données | L'accès |
|---|---|---|
| A déjà un VPS, ou en loue un, et c'est juste pour lui | Sur le VPS | Tailscale, depuis ordinateur et téléphone |
| Pour une équipe, pas de VPS | Supabase | Vercel avec une connexion par compte |
| Pour une équipe, il a un VPS | À trancher avec lui : tout sur le VPS ouvert à l'équipe par Tailscale, ou Vercel avec les données dans Supabase | selon le choix |
| Utilise seulement Cloudflare | Cloudflare D1 | Cloudflare Access ou la connexion du Cockpit Offbound |

---

## 1. Un VPS et Tailscale (juste pour toi)

**Le principe.** Un petit serveur loué, qui tourne tout le temps. Ton ordinateur peut être éteint : la synchronisation et les automatisations continuent. Tailscale crée un réseau privé entre ce serveur, ton ordinateur et ton téléphone : tu ouvres le tableau de bord de partout, et rien n'est visible sur internet.

D'après Tailscale, un tailnet est un réseau privé entre tes appareils, qui traverse pare-feu et NAT sans ouvrir de port. https://tailscale.com/kb/1151/what-is-tailscale

### Ce que ça coûte

- **Tailscale** : le plan Personal est gratuit, « up to 6 users » et appareils illimités d'après la page de tarifs (lue le 09/12/2026). https://tailscale.com/pricing
- **VPS** : sur la page de Hetzner Cloud (gamme Regular Performance), le plus petit type à environ 2 Go est le **CPX12 (1 vCPU, 2 Go, 40 Go) à 9,99 euros par mois, « excl. VAT »** (hors taxes ; prix de base, les emplacements d'Allemagne sont un peu plus chers). Le CPX02 (1 Go) est à 5,49 euros hors taxes. Les types « Cost-Optimized » étaient tous marqués indisponibles à la lecture. Hetzner a annoncé des hausses de prix (effective le 01/04/2026, puis le 15/06/2026 pour les nouvelles commandes et les changements de taille, sans montant donné) : les serveurs déjà loués gardent leurs conditions. https://www.hetzner.com/cloud/regular-performance, https://www.hetzner.com/pressroom/statement-price-adjustment, https://www.hetzner.com/pressroom/standardization-and-price-adjustment-of-our-server-products/
- **OVHcloud** : la gamme VPS affichait, en dollars, le VPS-1 (2 vCores, 4 Go, 40 Go) « à partir de 4,54 dollars » et le VPS-2 (4 vCores, 8 Go) « à partir de 8,50 dollars », sans mention de taxes. https://www.ovhcloud.com/en/vps/
- Non vérifié : les prix en euros d'OVHcloud, et les prix de Scaleway (page refusée à la lecture).
- **Total indicatif** : de l'ordre de 5 à 10 euros par mois selon le fournisseur et la taille, à vérifier le jour de la commande.

### La mise en place

1. **Le client loue le VPS lui-même**, avec son compte et sa carte (jamais ceux d'Offbound), chez le fournisseur de son choix. Système conseillé : une version Linux Ubuntu récente (LTS). Il note l'adresse du serveur. Guide-le sur la page officielle du fournisseur, écran par écran.
2. **Accès d'administration par clé SSH**, pas par mot de passe. Claude génère la clé avec l'accord du client ; la partie privée reste sur son ordinateur.
3. **Mises à jour de sécurité** du système, puis redémarrage. Pare-feu du fournisseur : on ne laisse ouvert que l'accès d'administration, et rien pour le tableau de bord.
4. **Installer Tailscale sur le serveur** (page officielle : https://tailscale.com/kb/1031/install-linux) : la commande d'installation de la page, puis `sudo tailscale up`, qui affiche une adresse à ouvrir pour connecter le serveur au compte du client. Le serveur apparaît ensuite dans la page « Machines » de la console d'administration.
5. **Installer Tailscale sur le téléphone** (App Store ou Google Play, https://tailscale.com/kb/1347/installation) et sur l'ordinateur, **avec le même compte** que celui qui a créé le réseau. https://tailscale.com/kb/1017/install
6. **Désactiver l'expiration de la clé du serveur** : sinon le serveur sort du réseau au bout de 180 jours (valeur par défaut). Console d'administration, Machines, le menu à droite de la ligne du serveur, « Disable Key Expiry ». https://tailscale.com/kb/1028/key-expiry
7. **Servir le tableau de bord sur le réseau privé seulement** : l'application écoute en local (`127.0.0.1`), puis `tailscale serve` la partage « de manière sécurisée à l'intérieur du réseau Tailscale » (exemple de la page : `tailscale serve localhost:3000`). On l'ouvre ensuite par le nom du serveur (MagicDNS, de la forme `nom.xxx.ts.net`) depuis un appareil du réseau. https://tailscale.com/kb/1242/tailscale-serve et https://tailscale.com/kb/1081/magicdns
8. **N'utilise jamais « Funnel »** : il crée une adresse publique que n'importe qui peut ouvrir, même sans Tailscale (fonction en bêta d'après la page). https://tailscale.com/kb/1223/funnel
9. **Les clés du serveur** : un fichier `api-keys.env` du même format que le coffre, droits `600`, dans le dossier de l'utilisateur du serveur. Il est ajouté par la fenêtre masquée de l'ordinateur du client puis copié au serveur par un canal chiffré (`scp`), ou saisi sur le serveur. Jamais par le chat, jamais dans le dépôt.
10. **Les programmes planifiés** (synchronisation toutes les 30 minutes, automatisations) : le planificateur du système (cron ou minuteur système) et un service qui redémarre tout seul après un redémarrage du serveur. Ce point est une pratique courante de Linux, pas une page officielle citée ici.
11. **Prouve la protection** : depuis un appareil sans Tailscale (téléphone sur données mobiles, Tailscale coupé), l'adresse publique du serveur ne répond pas sur le port du tableau de bord. Puis, Tailscale actif, la page s'ouvre.
12. **Où vivent les données** : sur le serveur, dans une base fichier (SQLite) ou une base Postgres installée sur le serveur et non exposée. Une sauvegarde régulière vers un dossier du client (par exemple une sauvegarde chiffrée, au choix) : sans sauvegarde, un serveur perdu emporte l'historique.

### Pour une équipe sur le VPS

Tailscale accepte jusqu'à 6 utilisateurs sur le plan gratuit (page de tarifs ci-dessus). Chaque personne installe l'application et rejoint le réseau (invitation depuis la console d'administration). Ce chemin n'a pas de connexion par compte dans le tableau de bord lui-même : le réseau privé est la protection. Si l'équipe dépasse six personnes, ou si le client veut une connexion par compte, passe à l'option Vercel.

---

## 2. Vercel avec une connexion par compte (pour ton équipe)

**Le principe.** Le tableau de bord est hébergé sur Vercel, derrière un écran de connexion, avec un compte par personne. Les données sont dans Supabase, qui fournit aussi les comptes.

### Ce que ça coûte, et une condition à dire franchement

- Les conditions d'utilisation de Vercel disent : « You shall only use the Services under a Hobby plan for your personal or non-commercial use. » (section 4). **Un tableau de bord d'entreprise est un usage commercial** : le plan gratuit Hobby n'est pas prévu pour lui. Dis-le au client et oriente-le vers le plan payant. https://vercel.com/legal/terms
- Le prix du plan payant n'a pas été relevé : donne-lui la page https://vercel.com/pricing et lis le prix avec lui le jour de la commande.
- **Tâches planifiées** : sur Hobby, une tâche ne peut s'exécuter qu'une fois par jour (« Once per day », précision d'une heure) ; avec `*/30 * * * *` le déploiement échoue. Sur Pro, une fois par minute. Les « Cron Jobs » sont signalés comme une fonction « legacy » appelée à migrer vers « Schedules ». https://vercel.com/docs/schedules/cron-jobs/usage-and-pricing et https://vercel.com/docs/schedules/cron-jobs
- Pour éviter de dépendre de Vercel pour la synchronisation, la synchro peut tourner dans Supabase (`pg_cron` appelant une fonction) : voir plus bas. Disponibilité sur le plan gratuit de Supabase : non vérifié.

### La mise en place

1. **Compte Vercel au nom du client**, plan adapté (voir ci-dessus). Guide-le avec les pages officielles. Déploiement d'une application Next.js : https://vercel.com/docs/frameworks/full-stack/nextjs
2. **Projet Supabase au nom du client** (section 3). **RLS activée sur chaque table.**
3. **Connexion par compte avec Supabase Auth** : e-mail et mot de passe (activés par défaut), `signInWithPassword()`. Puis **désactive l'inscription libre** : réglage « Allow new users to sign up » (« seuls les comptes existants peuvent se connecter »). Le client crée ensuite un compte par personne de l'équipe. https://supabase.com/docs/guides/auth/passwords et https://supabase.com/docs/guides/auth/general-configuration
4. **Toutes les pages et toutes les routes de l'API exigent une session.** Une route qui lit des données sans vérifier la session est une faille : teste-la sans être connecté.
5. **« Vercel Authentication »** (protection des déploiements, disponible sur tous les plans) renvoie vers la connexion Vercel : ce sont des comptes Vercel, pas les comptes de ton équipe dans ton tableau de bord. Elle peut protéger les adresses de test (aperçus). Sur Hobby, un seul utilisateur externe par compte. https://vercel.com/docs/deployment-protection/methods-to-protect-deployments/vercel-authentication
   « Password Protection » (un mot de passe unique pour le déploiement) n'est pas disponible sur Hobby, et coûte 20 dollars par mois et par projet protégé sur Pro d'après la page ; la page conseille Vercel Authentication comme alternative. Un mot de passe partagé n'est pas « un compte par personne » : ne le propose pas pour une équipe. https://vercel.com/docs/deployment-protection/methods-to-protect-deployments/password-protection
6. **Les clés** : variables secrètes du projet Vercel, saisies dans l'interface de Vercel par le client (jamais dans le chat, jamais dans le code). La clé secrète de Supabase n'est utilisée que côté serveur.
7. **Prouve la protection** : (a) la page ouverte sans connexion renvoie vers la connexion ; (b) une adresse non invitée ne peut pas créer de compte ; (c) une route de l'API appelée sans session répond non autorisé ; (d) une personne de l'équipe se connecte avec son compte.

---

## 3. Supabase (les données, quand il n'y a pas de VPS)

- **Plan gratuit** (page de tarifs, 09/12/2026) : 2 projets actifs, 500 Mo de base par projet, 50 000 utilisateurs actifs par mois. **« Free projects are paused after 1 week of inactivity »** : « quelques requêtes par jour sur la semaine suffisent » d'après la page de la pause. La synchronisation toutes les 30 minutes produit de l'activité. Le propriétaire est prévenu par mail environ une semaine avant ; un projet peut être restauré jusqu'à un an après la pause. Un projet payant ne peut pas être mis en pause. https://supabase.com/pricing et https://supabase.com/docs/guides/platform/free-project-pausing
- **Clés** : clé publiable (peut être exposée) et clé secrète (serveur seulement, contourne la RLS). https://supabase.com/docs/guides/api/api-keys
- **RLS** sur chaque table d'un schéma exposé : une table sans RLS est ouverte à tout rôle ayant un droit d'accès. Sans politique, aucune donnée n'est accessible avec la clé publiable. https://supabase.com/docs/guides/database/postgres/row-level-security
- **Synchronisation planifiée** : `pg_cron` (module Postgres, tâches « de chaque seconde à une fois par an ») qui appelle une fonction (Edge Function) avec l'adresse et la clé rangées dans le coffre de Supabase (Vault). La page donne un exemple « chaque minute » ; `*/30 * * * *` en est l'adaptation. https://supabase.com/docs/guides/cron et https://supabase.com/docs/guides/functions/schedule-functions
- Non vérifié : la disponibilité de Cron sur le plan gratuit, et le chemin de création d'un projet.

---

## 4. Cloudflare D1 (le client n'a que Cloudflare)

- **D1** : base « managée, sans serveur », avec la sémantique SQL de SQLite, interrogeable depuis un Worker. https://developers.cloudflare.com/d1/
- **Limites du plan gratuit** (lues le 09/12/2026) : 5 millions de lignes lues par jour, **100 000 lignes écrites par jour**, 5 Go de stockage au total, 500 Mo par base, 10 bases par compte. Les compteurs se remettent à zéro à 00:00 UTC ; au-delà, D1 renvoie des erreurs jusqu'à la remise à zéro. https://developers.cloudflare.com/d1/platform/pricing/ et https://developers.cloudflare.com/d1/platform/limits/
- **Un calcul à faire avec le client** : avec une synchronisation toutes les 30 minutes (48 passages par jour), 100 000 écritures par jour laissent environ 2 000 lignes écrites par passage, tous outils confondus (calcul d'après les limites ci-dessus, pas une phrase de Cloudflare). Écris seulement ce qui a changé (mise à jour par identifiant) ou réduis la fréquence des données qui bougent peu.
- **Tâches planifiées** : les « Cron Triggers » associent une expression cron à un Worker, en UTC ; `*/30 * * * *` est donné en exemple. Cinq par compte sur le plan gratuit. https://developers.cloudflare.com/workers/configuration/cron-triggers/ et https://developers.cloudflare.com/workers/platform/limits/
- **Protection** : Cloudflare Access met une couche d'authentification devant l'application (par défaut tout est refusé tant qu'une règle ne l'autorise). Gratuit jusqu'à 50 utilisateurs d'après l'annonce de lancement de Cloudflare (ancienne : à recontrôler sur la page de tarifs avant de le promettre). https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/ et https://blog.cloudflare.com/teams-plans
- Le Cockpit Offbound sait déjà se déployer sur Cloudflare avec un mot de passe (voir son `INSTALLATION.md`) : réutilise ce mécanisme, sans jamais le contourner.
- Les clés vont dans les secrets du Worker, saisis dans la fenêtre masquée, pas dans le code.

---

## La synchronisation, en bref

- Par défaut, **toutes les 30 minutes**, réglable par source dans `mon-cockpit/sync/frequences.json` : une donnée qui bouge peu (une facture) peut se lire une fois par jour, une donnée qui bouge vite (résultats de pub) plus souvent, dans la limite de ce que l'outil autorise (voir `modeles/catalogue-sources.md`).
- Une table `sync_etat` garde, pour chaque source, la dernière réussite, la dernière tentative et la dernière erreur (jamais une clé). L'écran affiche l'heure de dernière mise à jour et signale une source en retard.
- Un passage qui échoue **n'efface rien** : les anciennes données restent, avec leur heure.
- Une automatisation de la phase 6 qui envoie un message ne se déclenche qu'après le oui du client sur cet envoi.
