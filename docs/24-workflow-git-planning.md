# 24 - Workflow Git et planning de travail

## Etat Git actuel (constate)
- Git initialise dans `STOCK_MANAGER_V2/`.
- Branche courante: `main`.
- Aucun commit pour l'instant; `README.md` et `docs/` sont non suivis.

## Objectif
Versionner la documentation et les futures implementations par petites modifications traçables.

## Branches (proposition)
- `main`: documentation/spec validee, puis code stable.
- `docs/*`: mise a jour documentation (`docs/planning`, `docs/spec`, etc.).
- `feat/*`: fonctionnalite (ex: `feat/supabase-schema`).
- `fix/*`: correction.
- `chore/*`: config/outillage.

## Conventions de commits (proposition)
- `docs: ...` pour documentation.
- `chore: ...` pour configuration/outillage.
- `feat: ...` pour fonctionnalite.
- `fix: ...` pour correction.
- `test: ...` pour tests.
- `refactor: ...` pour refactorisation sans changement fonctionnel.

Exemples:
- `docs: add V2 scoping and decision log`
- `docs: add git workflow planning`
- `chore: init vite react typescript`
- `feat: add supabase auth`

## Commandes de base (Windows/PowerShell)
```powershell
git status
git add README.md docs
git commit -m "docs: add V2 scoping and decision log"
git push -u origin main
```

## Planning de travail en lots Git (proposition)
1. **Lot docs-cadrage** (en cours): README + docs 01-24.
   - Branche: `docs/cadrage-v2`.
   - Commit: `docs: add V2 cadrage documentation`.
2. **Lot axes-amelioration** (prochain): analyse axes d'amelioration + priorisation.
   - Branche: `docs/axes-amelioration`.
   - Commit: `docs: add improvement axes`.
3. **Lot setup-technique**: init Vite/React/TS, lint/typecheck/test, env example.
   - Branche: `chore/init-v2`.
   - Commit: `chore: init vite react typescript`.
4. **Lot schema-supabase**: migrations SQL/RLS/RPC.
   - Branche: `feat/supabase-schema`.
5. **Lot auth**: inscription/login/garde vendeur.
   - Branche: `feat/auth`.
6. **Lot produits-stock**: CRUD + mouvements + stock non negatif.
   - Branche: `feat/products-stock`.
7. **Lot paiements**: MonCash/Natcash + callback idempotent.
   - Branche: `feat/payments-moncash-natcash`.
8. **Lot commandes-livraison**: commande, Maps opt-in, suivi.
   - Branche: `feat/orders-delivery`.

## Regles pratiques
- Un lot = une branche; commits petits et descriptifs.
- Ne pas melanger docs, config et feature dans le meme commit.
- Ne jamais commiter secrets/`.env.local`/donnees PII reelles.
- Avant merge dans `main`: `git diff`, revue checklist doc concernee, tests/lint quand existants.
- Ajouter distant (`origin`) avant premier push (a faire quand remote connu).
