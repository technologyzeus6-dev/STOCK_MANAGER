# 08 - Decisions validees / en cours (log)

## Validees
- **B1 - Compte / abonnement vendeur:** compte plateforme = inscription gratuite. Pour **vendre / gerer son stock** (espace vendeur), abonnement requis: essai 2 mois, Basic ou Pro.
- **B1 - Acheteur:** achat produit necessite un compte utilisateur connecte (pas de checkout invite en MVP). Compte acheteur = gratuit, sans abonnement.
- **B1 - "Achat produit" (marketplace):** module conserve. Acheteur (compte) achete le produit d'un vendeur (compte vendeur abonne).
  - Paiement produit: destination **compte MonCash/Natcash du vendeur**.
  - Apres confirmation paiement (serveur): commande payee, stock decremente, mouvement `out` trace, vendeur notifie.
  - Livraison/remise: vendeur contacte client (coordonnees). Partage position Google Maps par client = opt-in; fallback adresse manuelle.
- **B2 Stock:** `current_stock` stocke sur produit; mis a jour atomiquement avec mouvement. Stock negatif bloque.
- **B3 Abonnement:**
  1. **Essai gratuit:** 2 mois.
  2. **Basic:** 10 USD/mois equivalent, affiche/facture en HTG.
  3. **Pro:** 15 USD/mois equivalent, affiche/facture en HTG.
  - Conversion: `montant_htg = prix_usd * taux_brh`. Taux actuel (reference): **143 HTG = 1 USD** (pour l'instant) ; taux evolutif, non fixe, a mettre a jour dans le temps.
- **B4 Paiement MVP:** MonCash + Natcash (APIs officielles), marche Haiti. Stripe = amelioration future (doc uniquement).
- **B5 Devise:** HTG par defaut.
- **B6 Migration:** base neutre Supabase, pas d'import MySQL legacy.
- **B7 Categories:** texte libre MVP.
- **B8 Stock negatif:** bloque. Decrement stock seulement apres confirmation paiement.

## Reste a fixer (non bloquant pour cadrage, bloquant pour implementation detaillee)
- **B3 details:** mecanisme de mise a jour du taux BRH (config/admin ou saisie manuelle MVP; taux actuel 143, evolutif), regle arrondi, matrice fonctionnalites Trial/Basic/Pro.
- **B1 technique:** faisabilite API MonCash/Natcash pour paiement vers compte vendeur + verification serveur/callback.
- **Commande/livraison:** champs contact minimum, format partage position (lat/lng + lien Maps), notifications MVP.

## Hypotheses de travail
- Confirmation paiement via verification serveur/provider; jamais sur simple retour navigateur.
- Effets metier paiement = atomiques + idempotents.
- 1 compte unique: acheteur par defaut; capacite vendeur activee par abonnement.
- Taux BRH trace (`rate_value`, `rate_date`, `source`) pour audit facturation.
