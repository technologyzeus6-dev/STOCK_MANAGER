# 04 - Plan d'execution etape par etape (V2)

Objectif: avancer sans coder au hasard. Chaque etape produit un livrable verifiable.

## Etape 0 - Gel du cadrage (fait)
- Livrables: docs `01` a `09` dans `STOCK_MANAGER_V2/docs/`.
- Sortie: logique legacy, risques, decisions client, spec MVP brouillon.

## Etape 1 - Validation metier (validee - cadrage)
- Valide: B1, B2, B3 structure, B4 MVP (MonCash+Natcash), B5, B6 base neutre, B7, B8.
- Reste a detailler avant implementation: taux BRH (source/maj/arrondi), matrice Trial/Basic/Pro, details integration MonCash/Natcash vers vendeur, UX commande/livraison.
- Sortie: decisions de cadrage fermees.

## Etape 2 - Specification fonctionnelle MVP
- Affiner `09-spec-fonctionnelle-mvp.md` en user stories/regles.
- Definir parcours: abonnement MonCash/Natcash; commande produit + confirmation serveur + livraison.
- Sortie: spec MVP validee.

## Etape 3 - Conception donnees Supabase/PostgreSQL
- Schema cible (base neutre): profiles, products, stock_movements, plans, subscriptions, payment_transactions, orders/order_items, delivery/contact fields.
- RLS owner-only + RPC transactionnelles (stock non negatif, confirmation paiement idempotente).
- Sortie: `docs/10-schema-cible-supabase.md` (brouillon) puis SQL draft migrations.

## Etape 4 - Design technique integration paiement/maps
- Adapter spec MonCash/Natcash (callback/verification statuts/idempotence).
- Definir UX partage position Google Maps (consentement, fallback adresse manuelle).
- Sortie: `docs/11-flux-paiements-commande.md` + complements API officielles.

## Etape 5 - Squelette technique V2
- Initialiser Vite/React/TS dans `STOCK_MANAGER_V2/` apres validation steps 1-4.

## Etape 6 - Implementation MVP par tranches
1. Auth + profil vendeur + garde abonnement.
2. Produits.
3. Mouvements + stock atomique.
4. Billing + MonCash/Natcash (abonnement).
5. Commandes produit + paiement + livraison/contact.
6. Dashboard/rapports.

## Etape 7 - Verification
- Unit tests regles stock/pricing/etat commande.
- Integration RLS/RPC + e2e parcours critiques.
- Tests paiement: double callback, timeout, echec, montant mismatch.
- Checklist securite (RLS, secrets, webhooks, PII localisation).

## Definition of Done (V2 MVP)
- Aucun acces cross-user possible.
- Paiements MonCash/Natcash confirmes serveur avant effet metier.
- Stock jamais negatif; mouvements coherents.
- Commande payee tracable jusqu'a livraison/remise.
- Aucune cle secrete en dur.
