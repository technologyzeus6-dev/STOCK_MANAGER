# 12 - Points ouverts pour implementation (a trancher avant code)

## Paiements (MonCash / Natcash)
- Confirmer API officielle cible (marchand/vendeur, sandbox, prod, Haiti).
- B1 valide: paiement commande vers compte vendeur. Verifier faisabilite technique: split/compte marchand, QR/numero receveur, et preuve serveur de confirmation.
- Definir champs de reconciliation: transaction id, montant, statut, payeur, receveur/numero marchand.
- Definir securite callback (signature/token/IP) + endpoint de verification serveur.
- Idempotence: cle unique `(provider, external_ref)`; ignorer doublons.

## Taux BRH (B3)
- Taux actuel reference: 143 HTG = 1 USD (evolutif).
- MVP recommande: table/config `exchange_rates` editable (admin) + `effective_at`.
- Regle a fixer: arrondi HTG (entier? 2 decimales?), taux utilise = dernier taux actif au moment de creation paiement.

## Abonnement / acces
- Matrice Trial/Basic/Pro (features exactes) a definir.
- Regle expiration trial/abonnement: blocage espace vendeur, conservation donnees.
- Compte acheteur reste gratuit.

## Commande / livraison
- 1 commande = 1 vendeur (recommande MVP).
- Coordonnees client minimum: nom + telephone + adresse ou point retrait.
- Google Maps: partage position opt-in (lat/lng + lien), fallback adresse manuelle; cle API/config a prevoir.
- Notifications MVP: au minimum statut in-app; WhatsApp/SMS/email a decider.

## Supabase / securite
- Definir politiques RLS par table (voir doc 10).
- Confirmer si confirmation paiement via Edge Function (recommande) ou backend externe.
- Secrets/env: cles MonCash/Natcash, Google Maps, Supabase service role (serveur uniquement).
- PII: proteger telephone/adresse/coordonnees; acces limite vendeur/acheteur concernes.

## Definition "pret a coder"
- [ ] Matrice Trial/Basic/Pro validee.
- [ ] Regle taux BRH (source/maj/arrondi) validee.
- [ ] Flux MonCash/Natcash confirme sur docs API officielles.
- [ ] Schema SQL (doc 10) transforme en migration Supabase.
- [ ] RLS + RPC critiques specifiees.
