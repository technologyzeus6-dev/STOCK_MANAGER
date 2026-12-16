# 22 - Structure projet V2 (proposition)

> A appliquer lors de l'initialisation dans `STOCK_MANAGER_V2/` (apres cadrage).

## Arborescence cible
```text
STOCK_MANAGER_V2/
  docs/                    # cadrage/spec
  src/
    app/                   # router, providers, bootstrap
    features/
      auth/
      products/
      stock-movements/
      orders/
      billing/
      payments/
      dashboard/
      reports/
    components/ui/         # composants UI partages
    lib/                   # supabase client, env, utils
    types/                 # types partages
  supabase/
    migrations/
    functions/             # edge functions (paiements/callbacks) si retenu
  .env.example
  package.json
```

## Conventions
- TypeScript strict; pas de `any` non justifie.
- Validation Zod aux frontieres (forms/inputs API).
- Logique metier critique cote serveur (RPC/Edge Function).
- Nommage: kebab-case fichiers, PascalCase composants, camelCase fonctions/vars.
- Pas de secrets en dur; `.env.local` non commite.
- Un module = UI + hooks + services + types proches.
