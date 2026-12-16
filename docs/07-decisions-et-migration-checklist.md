# 07 - Decisions a valider + checklist migration

> Voir `08-decisions-validees-et-questions.md` pour le detail.

## A. Decisions (statut courant)

| ID | Decision | Statut | Note |
|---|---|---|---|
| B1 | Compte / Achat produit | Valide | Compte inscription gratuite. Abonnement requis pour vendre/stocker (essai 2 mois, Basic, Pro). Achat produit = acheteur connecte achete produit d'un vendeur; paiement vers compte MonCash/Natcash du vendeur; confirmation serveur -> commande payee + decrement stock + mouvement |
| B2 | Source de verite du stock | Valide | `current_stock` sur produit |
| B3 | Abonnement/offres | Valide | Essai 2 mois; Basic 10 USD/mois; Pro 15 USD/mois. HTG = USD * taux BRH (taux actuel 143, evolutif) |
| B4 | Integration paiement V2 | Valide (MVP) | MonCash + Natcash (APIs officielles), marche Haiti. Stripe = amelioration future |
| B5 | Devise | Valide | HTG par defaut |
| B6 | Migration legacy | Valide | Base neutre Supabase, pas d'import MySQL |
| B7 | Categories produit | Valide | Texte libre MVP |
| B8 | Stock negatif | Valide | Bloquer |

## B. Reste a fixer (implementation)
- Taux BRH: source, frequence maj, stockage audit (`rate_value/date/source`), regle arrondi.
- Matrice Trial/Basic/Pro.
- Details integration MonCash/Natcash (paiement vers vendeur + verification serveur).
- UX commande: champs contact/livraison + partage position Google Maps opt-in.

## C. Migration legacy
- Non retenue (base neutre).
