# 10 - Schema cible Supabase/PostgreSQL (brouillon)

> Base neutre (B6). Brouillon a valider avant migration SQL. Noms/propositions = a confirmer.

## 1. Principes
- Supabase Auth pour identite (`auth.users`).
- Isolation donnees par proprietaire via RLS (`owner_id = auth.uid()`).
- HTG par defaut (B5). Taux BRH stocke pour audit (B3).
- Stock courant sur produit (`current_stock`, B2), jamais negatif (B8).
- Effets metier paiement/stock executes cote serveur (RPC/Edge Function), atomiques + idempotents.

## 2. Tables (proposition MVP)

### `profiles`
- `id uuid pk` (fk `auth.users.id`)
- `full_name text`
- `phone text`
- `email text` (copie pratique / synchro auth)
- `created_at timestamptz`

### `seller_profiles` (ou colonnes sur `profiles`)
- `user_id uuid pk/fk profiles.id`
- `is_seller_enabled bool default false`
- `pickup_address text`
- `moncash_number text`
- `natcash_number text`
- `whatsapp text`

### `products`
- `id uuid pk`
- `owner_id uuid fk profiles.id` (index)
- `name text not null`
- `sku text not null` (unique par owner)
- `category text` (texte libre MVP)
- `current_stock int not null default 0 check (current_stock >= 0)`
- `unit_price_htg numeric(12,2) not null check (unit_price_htg >= 0)`
- `min_stock int not null default 0 check (min_stock >= 0)`
- `is_active bool default true`
- `created_at/updated_at timestamptz`
- Unique: `(owner_id, sku)`

### `stock_movements`
- `id uuid pk`
- `owner_id uuid fk profiles.id`
- `product_id uuid fk products.id`
- `type text check in ('in','out','adjustment')`
- `quantity int not null check (quantity > 0)`
- `reason text`
- `order_id uuid null fk orders.id`
- `created_by uuid fk profiles.id`
- `created_at timestamptz`
- Index: `(owner_id, created_at desc)`, `(product_id, created_at desc)`

### `plans`
- `id uuid pk`
- `code text unique` (`trial`,`basic`,`pro`)
- `name text`
- `price_usd numeric(10,2) not null default 0`
- `duration_months int not null`
- `is_active bool default true`

### `exchange_rates` (ou config)
- `id uuid pk`
- `usd_htg_rate numeric(10,2) not null` (ref actuelle 143)
- `source text` (ex: BRH/manual)
- `effective_at timestamptz not null`
- `created_at timestamptz`

### `subscriptions`
- `id uuid pk`
- `user_id uuid fk profiles.id` (index)
- `plan_id uuid fk plans.id`
- `status text` (`trial`,`active`,`pending`,`expired`,`canceled`,`payment_failed`)
- `starts_at timestamptz`
- `ends_at timestamptz`
- `price_usd numeric(10,2)`
- `price_htg numeric(12,2)`
- `rate_id uuid fk exchange_rates.id`
- `provider text` (`moncash`,`natcash`, null pour trial)
- `created_at/updated_at timestamptz`

### `orders`
- `id uuid pk`
- `seller_id uuid fk profiles.id` (index)
- `buyer_id uuid fk profiles.id` (index)
- `status text` (`pending_payment`,`paid`,`contacted`,`ready_for_pickup`,`in_delivery`,`completed`,`canceled`,`payment_failed`)
- `total_htg numeric(12,2) not null`
- `payment_provider text` (`moncash`,`natcash`)
- `payment_status text`
- `paid_at timestamptz null`
- `created_at/updated_at timestamptz`

### `order_items`
- `id uuid pk`
- `order_id uuid fk orders.id`
- `product_id uuid fk products.id`
- `product_name_snapshot text`
- `sku_snapshot text`
- `unit_price_htg numeric(12,2) not null`
- `quantity int not null check (quantity > 0)`
- `line_total_htg numeric(12,2) not null`

### `order_delivery`
- `order_id uuid pk/fk orders.id`
- `buyer_name text`
- `buyer_phone text`
- `delivery_address text`
- `latitude numeric(10,7) null`
- `longitude numeric(10,7) null`
- `maps_url text null`
- `location_shared_at timestamptz null`
- `notes text`

### `payment_transactions`
- `id uuid pk`
- `user_id uuid fk profiles.id` (payeur; index)
- `seller_id uuid null fk profiles.id` (pour commande produit)
- `purpose text` (`subscription`,`product_order`)
- `order_id uuid null fk orders.id`
- `subscription_id uuid null fk subscriptions.id`
- `provider text not null` (`moncash`,`natcash`)
- `amount_htg numeric(12,2) not null`
- `status text` (`pending`,`success`,`failed`,`canceled`,`expired`)
- `external_ref text` (id provider; unique par provider)
- `provider_payload jsonb` (minimal/audit)
- `created_at/updated_at timestamptz`
- Unique proposee: `(provider, external_ref)` quand non null

## 3. RLS (intention)
- `profiles`: user lit/modifie son propre profil.
- `seller_profiles/products/stock_movements`: owner-only.
- `orders`: vendeur voit commandes recues; acheteur voit ses commandes.
- `order_items/order_delivery`: acces via commande liee (vendeur ou acheteur).
- `payment_transactions`: visible au payeur; vendeur voit transactions liees a ses commandes.
- `plans/exchange_rates`: lecture authentifiee (ecriture admin seulement).

## 4. RPC / fonctions critiques (a implementer plus tard)
- `create_stock_movement(...)`: verifie ownership + verrouille produit + refuse stock negatif + met a jour `current_stock` + insert mouvement (transaction).
- `confirm_payment_transaction(...)`: idempotente; verifie statut provider/montant/reference; applique effet metier selon `purpose`.
  - `subscription`: active/prolonge abonnement.
  - `product_order`: marque commande payee + decremente stock + cree mouvements `out`.
- `calculate_subscription_price_htg(plan_code)`: lit taux courant.

## 5. Points a valider avant SQL final
- Vendeur recoit paiement directement (MonCash/Natcash): quel niveau de preuve serveur est disponible pour confirmer?
- Checkout commande: un seul vendeur par commande (recommande MVP).
- `exchange_rates`: mise a jour manuelle admin MVP ou integration source externe plus tard.
- Faut-il table `order_status_history` / `audit_logs` en MVP?
