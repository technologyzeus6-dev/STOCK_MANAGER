# 19 - Environnements / config / secrets (brouillon)

> Aucun secret dans le repo. Valeurs reelles en environnement local/deploiement.

## Environnements
- `local` (dev)
- `staging` (test integre) - recommande
- `prod`

## Variables (noms indicatifs)
### App
- `APP_URL=`
- `APP_ENV=local|staging|prod`

### Supabase
- `SUPABASE_URL=`
- `SUPABASE_ANON_KEY=`
- `SUPABASE_SERVICE_ROLE_KEY=` (serveur uniquement)

### MonCash
- `MONCASH_BASE_URL=`
- `MONCASH_CLIENT_ID=`
- `MONCASH_CLIENT_SECRET=`
- `MONCASH_MERCHANT_NUMBER=` (ou identifiant vendeur selon integration)
- `MONCASH_WEBHOOK_SECRET=` (si applicable)

### Natcash
- `NATCASH_BASE_URL=`
- `NATCASH_API_KEY=`
- `NATCASH_API_SECRET=`
- `NATCASH_WEBHOOK_SECRET=` (si applicable)

### Google Maps
- `GOOGLE_MAPS_API_KEY=` (client, restreint domaine/app)
- `GOOGLE_MAPS_MAP_ID=` (optionnel)

### Taux / business
- `DEFAULT_USD_HTG_RATE=143`
- `RATE_UPDATE_MODE=manual`

## Regles
- Ne jamais commiter `.env` ni cles.
- `SERVICE_ROLE` uniquement backend/Edge Function.
- Restreindre cles Google Maps (domaines/referrers).
- Logs sans PII sensible ni secrets.
