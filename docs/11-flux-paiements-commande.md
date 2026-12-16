# 11 - Flux paiements / commande (MonCash + Natcash)

> MVP Haiti (B4). Stripe futur. Confirmation serveur obligatoire.

## 1. Principes communs
- Provider = MonCash ou Natcash (interface commune `PaymentProvider`).
- Ne jamais appliquer un effet metier sur simple redirection navigateur.
- Toute confirmation passe par verification serveur + idempotence (`provider + external_ref`).
- Montants en HTG; abonnement calcule via `prix_usd * taux_brh` (taux actuel 143, evolutif).

## 2. Flux A - Abonnement vendeur (activation espace vente)
1. Utilisateur connecte choisit plan (`trial`/`basic`/`pro`).
2. Si `trial` et eligible: creation `subscription` trial (2 mois), pas de paiement.
3. Si `basic`/`pro`: backend calcule HTG avec taux actif, cree `payment_transaction` (`purpose=subscription`, status `pending`) + demande paiement provider.
4. Utilisateur paie sur MonCash/Natcash.
5. Callback/verification serveur confirme paiement.
6. RPC idempotente active subscription (dates debut/fin, statut `active`) et marque transaction `success`.
7. Echec/annulation/expiration => transaction failed/canceled/expired, subscription non active.

## 3. Flux B - Achat produit (commande acheteur -> vendeur)
1. Acheteur connecte ouvre produit vendeur et cree commande.
2. Backend valide stock disponible (pas de negatif), cree `order` + `order_items` + `order_delivery` (adresse/coords optionnelles) + `payment_transaction pending`.
3. Backend initie paiement vers compte MonCash/Natcash du vendeur.
4. Acheteur paie.
5. Serveur verifie confirmation provider (callback + verification API).
6. RPC idempotente (transaction):
   - marque paiement `success`
   - marque commande `paid`
   - decremente `products.current_stock`
   - cree `stock_movements` (`out`) lies a la commande
7. Vendeur voit commande payee + coordonnees client + position Maps (si partagee).
8. Vendeur contacte client puis met a jour statut livraison jusqu'a `completed`.

## 4. Etats et regles
- Paiement: `pending -> success|failed|canceled|expired`.
- Commande: `pending_payment -> paid -> contacted -> ready_for_pickup|in_delivery -> completed`.
- Si paiement echoue: commande reste non payee, aucun decrement stock.
- Si double callback: aucun double decrement (idempotence).

## 5. Cas limites a gerer
- Stock change entre creation commande et confirmation paiement: verifier a la confirmation; si insuffisant => paiement a reconciler manuellement (statut `paid_but_stock_conflict`) ou annulation selon politique.
- Montant provider != montant commande: marquer anomalie, ne pas livrer effet metier.
- Reference provider manquante/dupliquee: rejeter ou mettre en revue.
- Timeout provider: conserver `pending` puis tache de reconciliation.

## 6. Google Maps (livraison)
- Partage position client opt-in au moment de la commande.
- Stocker `latitude`, `longitude`, `maps_url`, `location_shared_at`.
- Fallback obligatoire: adresse/telephone saisis manuellement.
- Pas de suivi temps reel continu en MVP.

## 7. Questions techniques a confirmer (APIs)
- MonCash/Natcash: flux officiel pour paiement vers marchand/vendeur tiers.
- Champs de verification disponibles (transaction id, montant, statut, numero receveur).
- Mecanisme callback/webhook et signature/verification.
- Gestion sandbox/test.
