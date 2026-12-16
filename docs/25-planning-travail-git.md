# 25 - Planning de travail (Git)

> Planning de haut niveau, a transformer en issues/PR quand le remote sera configure.

## Phase 0 - Documentation / cadrage (statut: fait)
- [x] Docs 01-23 (cadrage, spec, schema, flux, tests, risques).
- [x] README presentation projet.
- [x] Doc 24 workflow Git.
- Livrable: base de travail documentee et branchable.

## Phase 1 - Axes d'amelioration (a faire avant code)
- [ ] Identifier axes d'amelioration metier/technique (a partir doc 21 + backlog P2).
- [ ] Prioriser (impact/effort).
- [ ] Trancher: MVP vs plus tard.
- Livrable: `docs/26-axes-amelioration.md` (a creer).

## Phase 2 - Preparation technique
- [ ] Initialiser Vite/React/TS dans `STOCK_MANAGER_V2/`.
- [ ] Lint/typecheck/test de base.
- [ ] `.env.example` (doc 19).
- [ ] Structure `src/features` (doc 22).

## Phase 3 - Supabase / schema
- [ ] Migration SQL tables + contraintes.
- [ ] RLS owner-only.
- [ ] RPC stock/mouvement + confirmation paiement idempotente.

## Phase 4 - Auth / abonnement
- [ ] Auth Supabase + profil.
- [ ] Plans/trial/basic/pro + garde vendeur.
- [ ] Paiement abonnement MonCash/Natcash (confirmation serveur).

## Phase 5 - Produits / stock
- [ ] CRUD produits.
- [ ] Mouvements + stock non negatif.
- [ ] Dashboard + rapports.

## Phase 6 - Commandes / paiement produit
- [ ] Checkout acheteur connecte.
- [ ] Paiement vers vendeur.
- [ ] Decrement stock apres confirmation.
- [ ] Contact livraison + Google Maps opt-in.

## Phase 7 - Verification / release
- [ ] Tests unit/integration/E2E (doc 20).
- [ ] Checklist acceptation MVP (doc 18).
- [ ] Revue securite/secret/RLS.

## Notes Git
- Branche courante: `main` (aucun commit au moment de l'ecriture).
- Premier commit suggere: `docs: add V2 scoping and working documentation`.
- Puis push: `git push -u origin main` (quand remote ajoute).
