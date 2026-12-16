# 03 - Cadrage Stock Manager V2 (avant dev)

## 1. Perimetre fonctionnel a conserver (base legacy)
- Authentification email/mot de passe + gestion session utilisateur.
- Acces application conditionne par abonnement (essai/plan actif).
- CRUD produits (nom, code, categorie, quantite, prix unitaire, seuil alerte).
- Tableau de bord: total produits, valeur stock, alertes stock faible.
- Consultation mouvements de stock (entree/sortie) + filtres.
- Rapport stock + historique mouvements.
- Module "Achat produit" conserve (sens metier a preciser), avec paiement reel.

## 2. Ecarts a corriger en V2 (obligatoires)
- Isolation stricte des donnees par utilisateur (RLS Supabase).
- Modele mouvement unifie (nom de colonnes/type/valeurs/date) et trace ecrite.
- Flux paiement clarifie: confirmation serveur/provider -> effet metier atomique/idempotent.
- Blocage stock negatif (regle validee).
- Suppression des secrets du code; config par variables d'environnement.
- Normalisation des routes/noms d'ecrans (pas de liens morts).

## 3. Cible technique (validee/orientee)
- Frontend: React + TypeScript + Vite.
- UI: Tailwind CSS (+ shadcn/ui a valider).
- Data/forms: TanStack Query + React Hook Form + Zod.
- Backend/BaaS: Supabase (Auth, PostgreSQL, Storage, RLS, RPC/SQL functions).
- Paiements MVP Haiti: **MonCash + Natcash (APIs officielles)**. Stripe: **amelioration future**.
- Devise par defaut: HTG.
- Logique metier critique (mouvements stock, verification paiement, decrements) cote serveur (RPC/edge functions), pas seulement client.

## 4. Architecture V2 recommandee (simple, modulaire)
- `src/app/` (bootstrap, router, providers)
- `src/features/auth/`
- `src/features/products/`
- `src/features/movements/`
- `src/features/reports/`
- `src/features/billing/` (plans, abonnement, etat acces)
- `src/features/payments/` (MonCash/Natcash, intents, callbacks/webhooks, reconciliation)
- `src/lib/` (supabase client, schemas zod, utils)
- `supabase/migrations/` (schema, contraintes, RLS, RPC)

## 5. Modele cible (minimum viable)
- `profiles` (lien auth.users).
- `products` : owner_id, name, sku/code, category, current_stock, unit_price, min_stock.
- `stock_movements` : owner_id, product_id, type (`in`|`out`|`adjustment`), quantity, reason, created_at.
- `plans` : code (`trial`,`basic`,`pro`), prix HTG, reference USD, duree, flags fonctionnalites.
- `subscriptions` : owner_id, plan_id, status, trial_end, current_period_end.
- `payment_transactions` : owner_id, provider (`moncash`|`natcash`), purpose (`subscription`|`product_purchase`), amount_htg, status, external_ref, metadata.
- Contraintes: FK, unique (owner_id, code), checks quantite/prix >= 0, index dates/product_id.

## 6. Decisions validees / reste a detailler
- Valide: B1 (compte gratuit; abonnement requis pour vendre; achat produit = commande acheteur->vendeur, paiement MonCash/Natcash vers vendeur, confirmation serveur -> stock/mouvement), B2, B3 structure, B4 MVP, B5, B6 base neutre, B7, B8.
- Reste a detailler (implementation): taux BRH (source/maj/arrondi/audit), matrice Trial/Basic/Pro, details integration MonCash/Natcash (paiement vers vendeur + verification), UX commande/livraison Google Maps opt-in.
