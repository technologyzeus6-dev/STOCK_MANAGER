# 16 - Contrat entites & champs (brouillon)

> Niveau fonctionnel (avant SQL final). Types indicatifs.

## `profiles`
- `id` (uuid, = auth.user id)
- `full_name` (text, requis)
- `email` (text, requis)
- `phone` (text, optionnel)
- `created_at` (timestamp)

## `seller_profiles`
- `user_id` (uuid, pk/fk profiles)
- `is_seller_enabled` (bool)
- `pickup_address` (text)
- `whatsapp` (text)
- `moncash_number` (text)
- `natcash_number` (text)

## `products`
- `id` (uuid)
- `owner_id` (uuid)
- `name` (text)
- `sku` (text, unique par owner)
- `category` (text, libre)
- `current_stock` (int >= 0)
- `unit_price_htg` (decimal >= 0)
- `min_stock` (int >= 0)
- `is_active` (bool)
- `created_at`, `updated_at`

## `stock_movements`
- `id` (uuid)
- `owner_id` (uuid)
- `product_id` (uuid)
- `type` (`in|out|adjustment`)
- `quantity` (int > 0)
- `reason` (text)
- `order_id` (uuid nullable)
- `created_by` (uuid)
- `created_at`

## `plans`
- `id`, `code` (`trial|basic|pro`), `name`, `price_usd`, `duration_months`, `is_active`

## `exchange_rates`
- `id`, `usd_htg_rate`, `source`, `effective_at`, `created_at`

## `subscriptions`
- `id`, `user_id`, `plan_id`, `status`, `starts_at`, `ends_at`, `price_usd`, `price_htg`, `rate_id`, `provider`

## `orders`
- `id`, `seller_id`, `buyer_id`, `status`, `total_htg`, `payment_provider`, `payment_status`, `paid_at`, `created_at`, `updated_at`

## `order_items`
- `id`, `order_id`, `product_id`, `product_name_snapshot`, `sku_snapshot`, `unit_price_htg`, `quantity`, `line_total_htg`

## `order_delivery`
- `order_id` (pk/fk), `buyer_name`, `buyer_phone`, `delivery_address`, `latitude`, `longitude`, `maps_url`, `location_shared_at`, `notes`

## `payment_transactions`
- `id`, `user_id`, `seller_id`, `purpose` (`subscription|product_order`), `order_id`, `subscription_id`, `provider`, `amount_htg`, `status`, `external_ref`, `provider_payload`, `created_at`, `updated_at`

## Enums proposes
- `stock_movement_type`: `in`, `out`, `adjustment`
- `subscription_status`: `trial`, `active`, `pending`, `expired`, `canceled`, `payment_failed`
- `order_status`: `pending_payment`, `paid`, `contacted`, `ready_for_pickup`, `in_delivery`, `completed`, `canceled`, `payment_failed`
- `payment_status`: `pending`, `success`, `failed`, `canceled`, `expired`
- `payment_provider`: `moncash`, `natcash` (MVP)
