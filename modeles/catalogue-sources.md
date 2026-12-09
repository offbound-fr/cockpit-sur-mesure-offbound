# Catalogue des sources

Pour chaque outil courant : comment récupérer la donnée, ce qui n'est pas récupérable, et le lien de la documentation officielle.

**Comment lire ce catalogue.**
- Relevé le **09/12/2026**, page par page, sur les documentations officielles des outils. Chaque ligne porte son lien. « Non vérifié » veut dire que la page ne dit pas la chose ou ne s'est pas ouverte : ne l'affirme jamais au client, vérifie-la d'abord.
- Les menus et les réglages changent. Si le catalogue a plus de trois mois, ou si l'écran du client ne correspond pas, relis la page officielle avant de guider le client. Ne donne au client que ce que tu as lu sur la page actuelle.
- **Connecteur MCP** (celui de Claude) : bon pour un test et pour poser une question ponctuelle. **La synchronisation automatique** (toutes les 30 minutes, sans Claude) a besoin d'une clé API ou d'un export.
- Une clé se crée en **lecture seule** chaque fois que l'outil le permet, et se range dans la fenêtre masquée (`scripts/ajouter-cles.sh`), jamais dans le chat.

| Outil | Le plus simple | Récupérable | Pas récupérable ou piégeux |
|---|---|---|---|
| Meta Ads | Application Meta Developers + jeton d'utilisateur système | Dépense, impressions, clics, ROAS, par compte, campagne, ensemble, pub | Création d'application : la première fois est pénible. Le champ « résultats » d'Ads Manager n'est pas défini dans la doc lue |
| Google Ads | Rapport planifié par mail, ou script Google Ads vers Sheets | Performances des campagnes | L'API est faite pour des développeurs |
| LinkedIn | Export manuel (CSV, XLSX) | Statistiques de tes publications et de ton audience, à la main | Pas d'API simple pour un profil personnel |
| Instagram | Compte professionnel + API Instagram | Portée, interactions, abonnés (selon test) | Compte personnel : rien trouvé. Deux pages de Meta se contredisent sur certaines métriques |
| Stripe | Clé restreinte en lecture | Paiements, factures, abonnements, remboursements | Écriture : à ne pas ouvrir |
| Pennylane | Jeton d'API (plan Essentiel ou plus) | Factures clients et leur statut | Définition exacte de « en retard » non documentée |
| Qonto | Clé API (identifiant + clé secrète) | Transactions, comptes | Lecture seule imposable : non vérifié |
| HubSpot | Clé de service | Contacts, affaires, pipelines | Scope exact de lecture des pipelines non vérifié |
| Notion | Intégration interne + partage de la base | Lignes d'une base | Une page non partagée avec l'intégration |
| Google Sheets | Publier sur le web, ou compte de service | Cellules d'une feuille | Feuille privée sans compte de service |
| Cal.com | Clé API | Réservations | Prix du plan non vérifié |
| Calendly | Jeton d'accès personnel | Événements planifiés | Quelques points réservés à l'offre Enterprise |
| Fathom | Clé API | Réunions, résumés, transcriptions | Réunions privées des autres |
| Gmail | Mot de passe d'application (SMTP) ou OAuth | Envoi de mails | OAuth lourd, SMTP déconseillé par Google |
| Slack | Application + jeton de bot | Envoi de messages | Limites de débit non lues |
| Telegram | Bot (BotFather) | Envoi, réponses par boutons | Procédure officielle pour trouver son identifiant : non vérifiée |
| Supabase | Projet + clé secrète côté serveur | Stockage des données | Pause du projet gratuit après une semaine d'inactivité |

---

## Meta Ads

**Récupérer.**
- Les statistiques sont lues sur la branche `insights` de chaque objet publicitaire : `/{id-du-compte}/insights`, `/{id-campagne}/insights`, `/{id-ensemble}/insights`, `/{id-pub}/insights`. Le paramètre `level` (`account`, `campaign`, `adset`, `ad`) fixe le niveau de détail. Champs documentés : `spend`, `impressions`, `clicks`, `actions`, `purchase_roas`, `action_values`. Période : `date_preset` (par défaut `last_30d`) ou une plage de dates.
  - https://developers.facebook.com/docs/marketing-api/insights
  - https://developers.facebook.com/documentation/ads-commerce/marketing-api/reference/ad-account/insights
  - https://developers.facebook.com/documentation/ads-commerce/graph-api/reference/adgroup/insights
- Permission de lecture : `ads_read`. Pour gérer **ses propres** comptes pub, l'accès standard à `ads_read` et `ads_management` suffit ; l'accès avancé n'est requis que pour gérer les comptes d'autres personnes. https://developers.facebook.com/docs/marketing-api/overview/authorization
- **Connecteur officiel de Meta** : un serveur MCP hébergé par Meta existe (`https://mcp.facebook.com/ads`, annoncé le 16/07/2026). Il lit les performances (dépense, impressions, CTR, ROAS) mais peut aussi créer, modifier et supprimer des campagnes : pour un tableau de bord, on ne s'en sert que pour des tests en lecture. Authentification : OAuth, jeton d'utilisateur ou jeton d'utilisateur système (de type Employé seulement). La page décrit la commande pour Claude Code ; la connexion depuis Claude Desktop n'y est pas décrite (non vérifié).
  - https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview
  - https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-get-started
  - https://developers.facebook.com/blog/post/2026/07/16/meta-ads-mcp-server/

**Non vérifié.** Le champ exact qui correspond à la colonne « Résultats » d'Ads Manager (la doc lue décrit `actions` comme « actions attribuées à vos pubs », sans l'équivalence). La liste complète des champs (section « Metrics » non lue). Si une application d'un client doit passer en mode « Live » pour lire ses propres comptes : la page des modes ne le dit pas. Teste sur le vrai compte avant de promettre un chiffre.

### Meta Developers, le pas-à-pas pour créer l'application et le jeton

C'est la partie que les clients trouvent pénible la première fois. Fais-la avec lui, un écran à la fois, et attends sa réponse entre chaque action. Les étapes suivent la documentation officielle lue le 09/12/2026 ; relis les pages avant de guider.

Avant de commencer, il lui faut : un compte publicitaire actif, un accès **administrateur** à son portefeuille Business, et un téléphone pour les validations de sécurité éventuelles.

1. **Trouve le numéro du compte publicitaire.** Dans Ads Manager, Paramètres du compte, Vue d'ensemble du compte. Note-le dans le plan de données (ce n'est pas un secret). https://developers.facebook.com/docs/marketing-api/get-started
2. **Inscris-toi comme développeur Meta** (adresse : developers.facebook.com), connecté avec le compte Facebook qui administre le portefeuille. Meta peut demander une vérification de l'entreprise ; la page précise que toutes les entreprises n'ont pas à la faire. https://developers.facebook.com/docs/development/create-an-app
3. **Crée l'application.** Dans le tableau de bord développeur, « Créer une application » : nom, e-mail de contact, puis **cas d'usage « Create & manage ads with Marketing API »**, puis ton portefeuille Business, puis « Go to dashboard ». Attention : un cas d'usage ne peut plus être retiré une fois l'application créée. https://developers.facebook.com/documentation/development/create-an-app/marketing-api-use-cases
4. **Crée un utilisateur système.** Dans Business Settings (Paramètres de l'entreprise), Utilisateurs, **Utilisateurs système**, bouton « Ajouter ». Donne-lui un nom et le rôle **Admin** ou **Employé**. https://developers.facebook.com/documentation/facebook-login/guides/access-tokens
5. **Donne-lui l'application.** Clique sur son nom, « Attribuer des actifs », choisis ton application, accorde l'autorisation « Gérer l'application » (Manage app). Recharge la page : tu dois voir « Contrôle total ». Sans cette étape, le bouton de jeton ne marche pas.
6. **Donne-lui le compte publicitaire.** Un utilisateur système de rôle Admin a accès à tous les actifs ; un Employé doit recevoir chaque actif un par un (compte pub compris). https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-cli/setup/get-started
7. **Génère le jeton.** Bouton « Générer un jeton », choisis l'application, la préférence d'expiration et les autorisations : **`ads_read`** (et seulement celle-là pour un tableau de bord en lecture). Copie le jeton tout de suite : il ne s'affiche qu'une fois.
8. **Range-le** dans la fenêtre masquée, sous le nom `META_ACCESS_TOKEN` (Mac : `bash scripts/ajouter-cles.sh META_ACCESS_TOKEN "Jeton Meta Ads"`). Il ne passe jamais par le chat.
9. **Teste** par une vraie lecture : les dépenses des 7 derniers jours d'une campagne que le client reconnaît, en lecture seule.

**Durée de vie du jeton.** Meta écrit qu'avec l'accès standard à la Marketing API, les jetons sont de longue durée et n'expirent pas avec le temps, y compris pour les utilisateurs système ; l'expiration se choisit à la génération. Le guide des utilisateurs système mentionne un jeton à 60 jours (recommandé) ou sans expiration. Meta ajoute de ne pas compter sur ces durées. Écris la date d'expiration choisie dans le plan et fais-la contrôler par l'audit mensuel. https://developers.facebook.com/documentation/facebook-login/guides/access-tokens et https://developers.facebook.com/docs/marketing-api/system-users/install-apps-and-generate-tokens

**Les pièges, d'après la doc.**
- Le jeton ne s'affiche qu'une fois.
- L'utilisateur système doit avoir reçu l'application avant de pouvoir générer un jeton.
- Un utilisateur de rôle Employé doit recevoir le compte pub explicitement.
- Un cas d'usage est définitif.
- Meta renomme ses paliers d'accès (« Standard » devient « Limited » et « Advanced » devient « Full » pour la Marketing API, d'après la page d'autorisation) et note que le palier « Limited » est « pour le développement seulement » : si une lecture réelle est refusée, relis https://developers.facebook.com/docs/marketing-api/overview/authorization
- Non vérifié : si une revue de l'application (App Review) est nécessaire pour lire ses propres comptes. La page de cas d'usage dit qu'elle l'est pour des données « qu'on ne possède pas ni ne gère ». Pour des comptes à soi, c'est une déduction, pas une phrase de Meta : confirme par le test de l'étape 9.

## Google Ads

**Récupérer.**
- **Le plus simple pour un non technique** : un rapport planifié dans l'interface Google Ads, envoyé par mail (la page cite « quotidien, hebdomadaire » et les formats CSV et PDF en exemple). https://support.google.com/google-ads/answer/2404176
- **Scripts Google Ads** : la fonction `exportToSheet()` exporte un rapport dans une feuille Google Sheets. https://developers.google.com/google-ads/scripts/docs/concepts/reports (la planification d'un script n'a pas été lue : non vérifié).
- **API officielle** : conçue pour qui veut « construire un logiciel sur mesure ». Elle demande un projet Google Cloud, un compte de service (clé JSON) ou OAuth, et un niveau d'accès. Le niveau « Explorer » donne 2 880 opérations par jour en production, « Basic » 15 000 par jour après vérification de marque. Les jetons développeur ont été supprimés le 9 septembre 2026 d'après la page, et le niveau d'accès se demande dans la Google Cloud Console. Pour un non technique, la page elle-même oriente vers les scripts.
  - https://developers.google.com/google-ads/api/docs/get-started/introduction
  - https://developers.google.com/google-ads/api/docs/api-policy/developer-token
  - https://developers.google.com/google-ads/api/docs/api-policy/access-levels
  - https://developers.google.com/google-ads/api/docs/oauth/service-accounts
- **Serveur MCP Google Ads** : il existe (installation locale, Python et gcloud, version `v0.0.6` à la lecture, mode « lecture et écriture partielle » par défaut, une configuration en lecture seule est possible). Pas de connexion simple de type claude.ai décrite (non vérifié). https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server

**Conseil.** Un client non technique : commence par le rapport planifié ou le script vers Sheets. L'API vient plus tard, si le besoin est réel.

## LinkedIn

**Honnêteté d'abord.** Il n'y a pas d'accès simple aux statistiques d'un profil personnel.

- **Export manuel** (le plus réaliste) : les analyses d'un profil personnel s'exportent en XLSX (contenu et audience) et le tableau de performance des publications en CSV, sur une plage de 7 à 365 jours. Une plage personnalisée n'existe que dans l'application mobile. https://www.linkedin.com/help/linkedin/answer/a704175 et https://www.linkedin.com/help/linkedin/answer/a701208
- **Export des analyses d'une Page entreprise** : en .XLS, par la vue administrateur, Analytics, puis Exporter. https://www.linkedin.com/help/linkedin/answer/a551206/
- **« Télécharger vos données »** : Paramètres et confidentialité, Confidentialité des données. Les catégories arrivent par mail en quelques minutes, l'archive complète sous 24 h. « Qui a consulté votre profil » en est exclu. https://www.linkedin.com/help/linkedin/answer/a1339364
- **API** : la Community Management API documente des statistiques de membre (abonnés, statistiques de publications). C'est un « produit sélectionné » : accès par formulaire, application développeur, page LinkedIn, vidéo de démonstration, et LinkedIn peut refuser. Le palier de développement est limité (500 appels par 24 h pour l'application). Tout passe par une connexion du membre (OAuth à trois branches). Un particulier sans entreprise peut-il être accepté : non vérifié (la page des critères a renvoyé une erreur 404).
  - https://learn.microsoft.com/en-us/linkedin/marketing/community-management/members/follower-statistics
  - https://learn.microsoft.com/en-us/linkedin/marketing/community-management/members/post-statistics
  - https://learn.microsoft.com/en-us/linkedin/marketing/increasing-access
- **Non vérifié.** Un point d'accès pour les « vues du profil » : seule la description d'une permission les cite. Une fréquence d'export automatique : aucune page lue n'en propose, tous les exports sont manuels.
- **Dans le plan de données** : écris « export CSV manuel, une fois par semaine » ou « outil tiers choisi par le client », et ne promets jamais une synchronisation automatique du profil.

## Instagram

- L'API avec connexion Instagram est conçue pour les comptes **professionnels** (Business ou Creator). La page ne parle pas des comptes personnels et ne dit pas qu'ils sont exclus : aucune page lue ne propose de statistiques par API pour un compte non professionnel (non vérifié). https://developers.facebook.com/docs/instagram-platform/instagram-api-with-instagram-login
- Pour ses propres comptes ajoutés dans le tableau de bord de l'application, l'accès standard suffit ; l'accès avancé (avec revue) est requis pour les comptes qu'on ne possède pas. https://developers.facebook.com/docs/instagram-platform/insights/
- Permissions : `instagram_business_basic` et `instagram_business_manage_insights` (connexion Instagram), ou `instagram_basic`, `instagram_manage_insights` et `pages_read_engagement` (connexion Facebook). Les jetons de la connexion Facebook durent 60 jours et se renouvellent. https://developers.facebook.com/docs/instagram-platform/overview
- Métriques de la page de référence récente : `reach`, `views` (marquée « en développement »), `accounts_engaged`, `likes`, `comments`, `saves`, `shares`, `total_interactions`, `follows_and_unfollows`, `follower_demographics`. `impressions` est dépréciée. Les données peuvent avoir jusqu'à 48 h de retard, une demande sans donnée renvoie un ensemble vide et non `0`, et le nombre d'abonnés n'est pas disponible sous 100 abonnés. https://developers.facebook.com/documentation/instagram-platform/api-reference/instagram-user/insights
- **Les deux pages de Meta se contredisent** sur certaines métriques (par exemple `profile_views`). Ne promets un chiffre qu'après l'avoir lu sur le vrai compte.
- Export manuel des « Insights » dans l'application : non vérifié (les pages d'aide n'ont pas livré leur contenu).

## Stripe

- **Clé** : Dashboard Stripe, page « Clés API », « Créer une clé secrète », choisir l'usage, puis « Attribuer des autorisations » (clé restreinte, commence par `rk_`). Donne « Lecture » seule par ressource ; la doc recommande de privilégier la lecture. La clé ne s'affiche qu'une fois. https://docs.stripe.com/keys
- **Serveur MCP officiel** : `https://mcp.stripe.com`, OAuth ou clé d'API d'agent. L'outil `stripe_api_read` lit les méthodes GET (charges, paiements, factures, abonnements, remboursements, litiges, versements, soldes, clients). Il expose aussi des outils d'écriture, donc à n'utiliser qu'en lecture. À partir du 11/01/2027, ce serveur n'acceptera plus les clés secrètes complètes ni les clés restreintes qui ne sont pas des clés d'agent. Un jeton OAuth expire au bout de 14 jours au plus. https://docs.stripe.com/mcp
- Pour la synchronisation automatique : la clé restreinte en lecture, appliquée à l'API.
- Non vérifié : le libellé exact de chaque autorisation de lecture dans le Dashboard.

## Pennylane

- **Jeton** : Paramètres, Connectivité, Développeurs, section Gestion, « Generate an API Token » ; choisir « Read only » pour un tableau de bord. Un jeton concerne une seule société. Plan « Essentiel » ou plus (l'onglet n'apparaît pas sur le plan Starter) et rôle administrateur. https://pennylane.readme.io/docs/generating-my-api-token
- **Lire** : `GET https://app.pennylane.com/api/external/v2/customer_invoices` (scope `customer_invoices:readonly`), 100 éléments par page avec curseur. Chaque facture porte `paid`, `status` (dont `paid`, `partially_paid`, `late`, `upcoming`, `cancelled`, `draft`), `deadline`, `remaining_amount_with_tax`. https://pennylane.readme.io/v2.0/reference/getcustomerinvoices
- La page ne liste pas le statut ou l'échéance parmi les filtres : on filtre de son côté.
- Non vérifié : la définition de `late`, les autres ressources (transactions, factures fournisseurs), les limites de débit.

## Qonto

- **Clé API** : dans l'application web, Intégrations et Partenariats, Clé API, Générer. L'en-tête est `Authorization: identifiant:clé-secrète`. « Régénérer » révoque l'ancienne clé. https://docs.qonto.com/get-started/business-api/authentication/api-key
- **Lire** : `GET /v2/transactions` (filtres par date, statut, sens, type) et la liste des comptes. Scope OAuth `organization.read`. Au-delà de 10 000 résultats, resserrer les dates. Les soldes ne sont renvoyés qu'aux propriétaires et administrateurs. https://docs.qonto.com/api-reference/business-api/transactions-statements/transactions/list-transactions.md
- Non vérifié : qu'une clé API soit limitable à la lecture seule (la doc dit « surtout en lecture seule » sans réglage), les rôles requis, les limites de débit.

## HubSpot

- **Jeton** : la création d'applications privées « legacy » est fermée depuis le 26/10/2026. La méthode actuelle pour un accès direct à l'API est la **clé de service** : Development, Keys, Service keys, « Create service key » (réservé aux super administrateurs et aux utilisateurs avec l'autorisation « Developer tools »). Utilisée en `Authorization: Bearer`. Pas de webhooks avec une clé de service. https://developers.hubspot.com/docs/apps/developer-platform/build-apps/authentication/account-service-keys
- **Scopes de lecture** : `crm.objects.contacts.read`, `crm.objects.deals.read`, `crm.schemas.deals.read`. https://developers.hubspot.com/docs/apps/developer-platform/build-apps/authentication/scopes
- **Lire** : `GET /crm/v3/objects/deals` (propriétés `dealname`, `dealstage`, `pipeline`, `amount`, `closedate`) et `GET /crm/v3/pipelines/deals` pour les étapes. https://developers.hubspot.com/docs/api-reference/crm-deals-v3/guide et https://developers.hubspot.com/docs/api-reference/crm-pipelines-v3/guide
- **MCP officiel** : `https://mcp.hubspot.com` (lecture des contacts, sociétés, affaires, tickets ; OAuth au nom de l'utilisateur ; pas d'export en masse). Pour un usage automatique, la page renvoie vers l'API REST avec une clé de service. https://developers.hubspot.com/docs/apps/developer-platform/build-apps/integrate-with-the-remote-hubspot-mcp-server
- Non vérifié : le scope exact de lecture des pipelines d'affaires, et le statut « bêta » des clés de service.

## Notion

- **Intégration interne** : portail développeur (app.notion.com/developers/connections), « New integration », jeton dans l'onglet Configuration. Il faut être propriétaire du workspace. **Chaque base doit être partagée avec l'intégration** (menu « ••• » de la page, « Add connections »), sinon l'API répond par une erreur. https://developers.notion.com/guides/get-started/authorization
- **Lire une base** : `POST /v1/data_sources/{id}/query`, jusqu'à 10 000 résultats en paginant. Débit : 180 requêtes par minute sur les plans autres que Business et Enterprise (600 sur ceux-là). https://developers.notion.com/reference/query-a-data-source et https://developers.notion.com/reference/request-limits
- **MCP officiel** : `https://mcp.notion.com/mcp`, OAuth, réservé aux membres du workspace. Les jetons sans navigateur demandent un plan Business ou Enterprise. https://developers.notion.com/guides/mcp/get-started-with-mcp
- Non vérifié : la liste des outils du MCP et la fin de la page de requête.

## Google Sheets

- **Publier sur le web** (le plus simple pour une feuille que le client accepte de rendre lisible par lien) : Fichier, Partager, Publier sur le web, choisir la feuille et un format de publication, copier l'adresse. Ce qui est publié est lisible par toute personne qui a le lien. « Republier automatiquement quand des modifications sont faites » existe. https://support.google.com/docs/answer/183965 (la page ne cite pas le mot « CSV » : non vérifié, teste le format réel).
- **API** : lecture par `GET https://sheets.googleapis.com/v4/spreadsheets/{id}/values/{plage}` ; pour une feuille privée, un **compte de service** (clé JSON) à qui on partage la feuille comme à un utilisateur. https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets.values/get et https://developers.google.com/workspace/guides/create-credentials
- Non vérifié : une phrase officielle récente disant qu'une clé API suffit pour une feuille publique.
- Rappel de sécurité : une feuille publiée est publique. Pas de donnée sensible dedans.

## Cal.com

- **Clé API** : Settings, Security. Elle commence par `cal_live_` (production) ou `cal_` (test). `Authorization: Bearer`. https://cal.com/docs/api-reference/v2/introduction
- **Lire** : `GET /v2/bookings` avec l'en-tête `cal-api-version`, filtres `status` (`upcoming`, `past`, `cancelled`...), `afterStart`, `beforeEnd`, `limit` de 1 à 100, pagination par curseur. https://cal.com/docs/api-reference/v2/bookings/get-all-bookings
- Non vérifié : le prix du plan.

## Calendly

- **Jeton d'accès personnel** : Profil, Developer, Personal access tokens (ou la page Integrations), « Create », au moins un scope, code de vérification par mail. Le jeton ne s'affiche qu'une fois. Un administrateur d'organisation accède aux données de toute l'organisation. https://developer.calendly.com/docs/authentication/how-to-authenticate-with-personal-access-tokens
- **Lire** : `GET https://api.calendly.com/scheduled_events` (scope `scheduled_events:read`, paramètre `user` pour les siens, `organization` pour toute l'organisation, 20 par page). https://developer.calendly.com/api-docs/calendly-api/scheduled-events/list-scheduled-events
- **Plan** : l'API est utilisable sur tous les plans, avec des limites de débit sur le gratuit ; trois points d'accès sont réservés à l'offre Enterprise (journaux d'activité, suppression de données d'invité et d'événement). https://calendly.com/help/calendly-api-overview

## Fathom

- **Clé API** : User Settings, API Access. En-tête `X-Api-Key`. Inclus dans tous les plans. Elle voit les réunions de son propriétaire et celles partagées avec lui ou son équipe, pas les réunions privées des autres. https://developers.fathom.ai/quickstart et https://developers.fathom.ai/faq
- **Lire** : `GET https://api.fathom.ai/external/v1/meetings` (titre, lien, dates, invités, et en option résumé, transcription, actions), pages de 10 avec curseur. Limite : 60 appels par minute, moins pour les appels avec transcription. https://developers.fathom.ai/api-overview
- **Connecteur officiel** : `https://api.fathom.ai/mcp`, ajouté dans Claude par le répertoire des connecteurs. https://developers.fathom.ai/mcp-docs/claude
- Non vérifié : si le connecteur est en lecture seule, le plan qu'il exige, les types d'événements de webhook hors « nouveau contenu prêt ».

## Gmail et mail professionnel

**Envoyer des factures depuis son adresse pro.** La documentation ne donne pas de réponse en une phrase : voici ce qu'elle permet.

- **API Gmail** (`messages.send`, portée `gmail.send`) : demande un projet Google Cloud, OAuth et un écran de consentement. En mode « Testing », les autorisations expirent après 7 jours. Une application « Personal » est limitée au compte qui l'a créée. Pour un usage plus large, la vérification Google s'applique. Pas simple pour un non technique. https://developers.google.com/workspace/gmail/api/guides/sending, https://developers.google.com/workspace/gmail/api/auth/scopes, https://support.google.com/cloud/answer/15549945
- **SMTP avec mot de passe d'application** : `smtp.gmail.com`, port 587, validation en deux étapes obligatoire. C'est la voie la plus courte décrite par Google, mais Google la déconseille (« pas recommandés et inutiles dans la plupart des cas »). L'option peut manquer sur un compte géré par une organisation Workspace. https://support.google.com/accounts/answer/185833 et https://support.google.com/mail/answer/7104828
- **Limites d'envoi** : Gmail personnel, plus de 500 destinataires ou 500 mails par jour déclenche un blocage ; Google Workspace, 2 000 messages par jour et par compte. https://support.google.com/mail/answer/22839 et https://knowledge.workspace.google.com/admin/gmail/gmail-sending-limits-in-google-workspace
- **Microsoft 365** : SMTP AUTH sur `smtp.office365.com`, port 587, réactivable par boîte dans le centre d'administration ; l'authentification par identifiant et mot de passe est « prévue pour être retirée » et Microsoft recommande OAuth ; incompatible avec les paramètres de sécurité par défaut. « Direct Send » ne livre pas aux destinataires externes : inutilisable pour des factures. https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365
- Non vérifié : si un administrateur Workspace peut forcer l'activation des mots de passe d'application, le mot de passe d'application côté Microsoft, la date exacte du retrait de l'authentification de base.
- **Règle** : rien ne part sans le oui du client sur l'envoi précis (voir `guide/06-automatisations.md`). Une alternative sans envoi automatique : préparer le mail en brouillon que le client envoie lui-même.

## Slack

- **Application et jeton de bot** : api.slack.com/apps, « Create New App », nom, workspace ; « OAuth & Permissions », scope `chat:write`, « Install to Workspace », « Allow » ; le jeton (`xoxb-...`) apparaît sous « OAuth Tokens ». https://docs.slack.dev/app-management/quickstart-app-settings et https://docs.slack.dev/authentication/tokens
- **Envoyer** : `POST https://slack.com/api/chat.postMessage` avec `channel` et `text`, le jeton en Bearer. https://docs.slack.dev/messaging/sending-and-scheduling-messages
- **Plus simple** : un « Incoming Webhook » (lié à un seul canal, ne renvoie pas l'identifiant du message, donc pas de réponse en fil sans recherche en plus). https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks
- Non vérifié : la limite de débit de `chat.postMessage`, et l'approbation éventuelle d'un administrateur du workspace.

## Telegram

- **Créer un bot** : écrire à `@BotFather`, commande `/newbot`, un nom et un identifiant finissant par « bot ». BotFather donne le jeton. Qui a le jeton contrôle le bot : `/token` le régénère. https://core.telegram.org/bots/tutorial et https://core.telegram.org/bots/features
- **Envoyer** : `sendMessage` avec `chat_id`, `text` (1 à 4 096 caractères) et `reply_markup`. Le client doit d'abord écrire au bot. Limites : environ un message par seconde dans un chat, 20 par minute dans un groupe. https://core.telegram.org/bots/api et https://core.telegram.org/bots/faq
- **Boutons « oui / non »** : un clavier en ligne, dont chaque bouton porte un `callback_data` (1 à 64 octets). Appuyer sur un bouton ne publie pas de message : le bot reçoit une mise à jour `callback_query`, à laquelle il doit répondre par `answerCallbackQuery`. https://core.telegram.org/bots/api et https://core.telegram.org/bots/features
- **Recevoir la réponse** : `getUpdates` (interrogation) **ou** un webhook (`setWebhook`), jamais les deux en même temps. Il faut un programme qui tourne pour recevoir la réponse. https://core.telegram.org/bots/api et https://core.telegram.org/bots/faq
- Non vérifié : une procédure officielle « trouver son `chat_id` par `getUpdates` » (seul le champ `message.chat.id` d'une mise à jour est documenté), la définition complète de `CallbackQuery`, et le réglage `allowed_updates`.

## Supabase

- **Clés** : clé publiable (`sb_publishable_...`, peut être exposée) et clé secrète (`sb_secret_...`, rôle `service_role`, contourne la sécurité ligne par ligne : serveur seulement, jamais dans un navigateur, un dépôt ou un chat). Elles se trouvent dans le dialogue « Connect » et dans Settings, API Keys. Les anciennes clés `anon` et `service_role` sont en cours de dépréciation, annoncée pour début 2027. https://supabase.com/docs/guides/api/api-keys
- **RLS** : « activer la RLS sur chaque table d'un schéma exposé ». Une table sans RLS est ouverte à tout rôle ayant un droit d'accès. https://supabase.com/docs/guides/database/postgres/row-level-security
- **Plan gratuit** : 2 projets actifs, 500 Mo par projet, 50 000 utilisateurs actifs par mois. **« Free projects are paused after 1 week of inactivity »** : quelques requêtes par jour sur la semaine suffisent à l'éviter (la synchronisation toutes les 30 minutes en fait). Le propriétaire reçoit un mail environ une semaine avant la pause ; un projet peut être restauré jusqu'à un an après. https://supabase.com/pricing et https://supabase.com/docs/guides/platform/free-project-pausing
- **Connexion par compte** : l'e-mail et le mot de passe sont activés par défaut ; le réglage « Allow new users to sign up » désactive l'inscription libre (seuls les comptes existants se connectent). https://supabase.com/docs/guides/auth/passwords et https://supabase.com/docs/guides/auth/general-configuration
- **Tâches planifiées** : `pg_cron` (de chaque seconde à une fois par an), et une fonction (Edge Function) appelée par la planification. Disponibilité sur le plan gratuit : non vérifié. https://supabase.com/docs/guides/cron et https://supabase.com/docs/guides/functions/schedule-functions
- Non vérifié : le chemin de création d'un projet dans le tableau de bord.
