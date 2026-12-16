# 13 - Tarification abonnement (brouillon valide)

## Regles validees
- Devise affichage/facturation: **HTG** (B5).
- Formule: `montant_htg = prix_usd * taux_brh`.
- Taux BRH: **evolutif** (non fixe). Reference actuelle: **143 HTG = 1 USD**.
- Compte plateforme: inscription gratuite. Abonnement requis pour espace vendeur/stock.

## Plans
| Plan | Prix USD ref | Duree | Prix HTG (ex. taux 143) | Statut |
|---|---:|---:|---:|---|
| Trial | 0 | 2 mois | 0 | Valide |
| Basic | 10 / mois | 1 mois | 1430 | Valide |
| Pro | 15 / mois | 1 mois | 2145 | Valide |

## Regles de calcul (a confirmer pour implementation)
- `taux_brh` stocke en configuration/table (`exchange_rates`) avec `effective_at`, `source`, `rate_value`.
- Prix facture = taux actif au moment de l'initiation paiement.
- Mise a jour taux: manuelle/admin en MVP (recommande) ; source BRH possible plus tard.
- Arrondi: TBD (recommandation MVP: entier HTG).

## Matrice fonctionnalites (TBD - a definir avec client)
| Fonctionnalite | Trial (2 mois) | Basic | Pro |
|---|---|---|---|
| Compte acheteur | Oui | Oui | Oui |
| Espace vendeur / gestion stock | Oui (essai) | Oui | Oui |
| Produits / mouvements / dashboard / rapports | TBD | TBD | TBD |
| Limites (nb produits, commandes, etc.) | TBD | TBD | TBD |
| Support / options avancees | TBD | TBD | Plus (a definir) |

> Note: le client a indique que Pro aura plus de fonctionnalites que Basic; details a definir plus tard.
