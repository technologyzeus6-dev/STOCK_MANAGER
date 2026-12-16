# 09 - Spec fonctionnelle MVP (brouillon)

> Brouillon base sur code legacy + decisions validees (docs 07/08). Points `TBD` = a valider avant dev.

## 1. Objectif MVP
Application web de gestion de stock pour petits commerces (Haiti), multi-utilisateur, donnees isolees par compte. Chaque utilisateur peut acheter; un utilisateur peut vendre/gerer son stock via abonnement.

## 2. Roles / acces
- **Compte utilisateur (base):** inscription gratuite (email/mot de passe).
- **Acheteur:** tout compte connecte peut acheter un produit (pas d'abonnement requis).
- **Vendeur:** compte avec abonnement actif (`trial` 2 mois / `basic` / `pro`) pour acceder aux fonctions vente/stock.
- Isolation: vendeur ne voit/modifie que ses propres donnees. Acheteur ne voit que ses commandes/profil.

## 3. Offres / abonnement (valide)
| Offre | Prix reference | Facturation MVP | Duree | Acces |
|---|---:|---:|---:|---|
| Essai gratuit | 0 | HTG | 2 mois | Niveau essai (limites TBD) |
| Basic | 10 USD/mois equivalent | HTG (10 * taux BRH) | Mensuel | Fonctionnalites de base |
| Pro | 15 USD/mois equivalent | HTG (15 * taux BRH) | Mensuel | Plus de fonctionnalites |

- Conversion: `montant_htg = prix_usd * taux_brh`. Taux actuel: **143 HTG = 1 USD** (reference actuelle, evolutif/non fixe).
- TBD: mecanisme de mise a jour du taux (config admin/saisie MVP), arrondi, matrice features Trial/Basic/Pro.

## 4. Modules MVP

### 4.1 Auth / comptes
- Inscription/connexion/deconnexion.
- Profil: nom, telephone/WhatsApp, email, adresse/point retrait (vendeur), coordonnees paiement vendeur (MonCash/Natcash).

### 4.2 Produits (vendeur abonne)
- CRUD: nom, code/SKU, categorie (texte libre), `current_stock`, prix unitaire HTG, seuil alerte.
- SKU unique par vendeur.

### 4.3 Mouvements de stock
- Types: `in`, `out`, `adjustment`.
- Trace mouvement a chaque operation.
- **B8:** stock negatif interdit.
- **B2:** `current_stock` source courante, mise a jour atomique.

### 4.4 Achat produit / commande (valide)
- Acheteur connecte commande un produit d'un vendeur.
- Paiement vers **compte MonCash/Natcash du vendeur** (confirmation serveur).
- Apres confirmation paiement: commande = `paid`, decrement stock + mouvement `out` (atomique/idempotent), notification vendeur.
- Livraison/remise: vendeur contacte client; client peut partager position Google Maps opt-in (lat/lng) + adresse manuelle fallback.
- Statuts: `pending_payment`, `paid`, `contacted`, `ready_for_pickup`, `in_delivery`, `completed`, `canceled`, `payment_failed`.

### 4.5 Dashboard vendeur
- KPI: total produits, valeur stock, alertes stock faible, commandes a traiter.

### 4.6 Rapports
- Resume stock actuel.
- Historique mouvements + filtres.
- Historique commandes/paiements (minimum).

## 5. Paiements (MVP Haiti)
- Providers: MonCash + Natcash (APIs officielles). Stripe = futur.
- Usages: abonnement vendeur + paiement commande (destination vendeur).
- Confirmation serveur avant effet metier; idempotence obligatoire.
- Trace: provider, reference externe, montant HTG, taux applique (abonnement), statut, purpose.

## 6. Donnees cible (base neutre / Supabase)
- `profiles` (compte)
- `seller_profiles` ou champs profil vendeur (contacts, numeros MonCash/Natcash)
- `products`
- `stock_movements`
- `plans`, `subscriptions`
- `payment_transactions`
- `orders`, `order_items`
- `order_delivery` (adresse, phone, lat/lng, map_shared_at)

## 7. Hors MVP
- Stripe/carte internationale.
- Checkout invite (sans compte).
- Multi-devise.
- Roles admin/staff avances.
- Import legacy MySQL.
- Tracking GPS temps reel continu.
