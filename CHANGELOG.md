# Changelog

Chaque version dit ce qui change. Quand le client met à jour son Cockpit Sur Mesure, Claude lit ce fichier et dit ce qui est nouveau.

## 1.1 (10/12/2026)

- Hébergement : tout sur Cloudflare (données dans D1, application sur Workers, mise à jour par Cron Triggers, accès par Cloudflare Access). Plus de VPS, de Tailscale, de Vercel ni de Supabase.
- Design par défaut : le composant Corbel Sales Dashboard de 21st.dev pour les cartes et les graphiques.

## v1.0 (2026-12-09)

Première version.

- Un guide en sept phases (activité, carte des données, brancher et tester, données et accès, construction, automatisations, audit mensuel), chacune avec sa preuve et son critère « Validée quand ». On prépare et on branche avant de construire.
- Un modèle de plan de données, et un catalogue de dix-sept sources avec la documentation officielle (relevé le 09/12/2026).
- Un guide d'hébergement : VPS et Tailscale, Vercel avec comptes, Supabase, Cloudflare D1.
- Un prompt d'audit mensuel.
- La fenêtre masquée du coffre de clés, pour Mac et Windows.
