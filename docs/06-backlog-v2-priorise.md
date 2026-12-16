# 06 - Backlog V2 priorise (pre-dev)

Priorites: `P0` bloquant securite/donnees, `P1` MVP metier, `P2` qualite/industrialisation.

## P0 - Securite et integrite (avant toute feature)
- [ ] Aucun secret en dur; config env.
- [ ] Auth + ownership sur toutes actions donnees (RLS owner-only + guards UI).
- [ ] Modele statut abonnement unifie (trial/active/expired/canceled/pending).
- [ ] Schema mouvements unifie + contraintes FK/check.
- [ ] Paiements MonCash/Natcash idempotents: confirmation serveur/callback -> effet metier atomique unique.
- [ ] Contraintes DB: unique email, unique (owner,sku/code), FK, not null, checks >= 0.
- [ ] Bloquer stock negatif (RPC/contrainte metier).

## P1 - MVP fonctionnel V2
- [ ] Auth Supabase (signup/login/logout/session) + profil vendeur (contact/adresse).
- [ ] Plans/abonnement: essai 2 mois, Basic, Pro (HTG) + garde d'acces.
- [ ] Integration paiement Haiti: MonCash + Natcash (abonnement).
- [ ] Produits CRUD (owner-only, validation Zod).
- [ ] Mouvements entree/sortie/ajustement + mise a jour `current_stock` atomique.
- [ ] Commandes "Achat produit": checkout client, paiement MonCash/Natcash, confirmation serveur, decrement stock, trace commande/paiement.
- [ ] Livraison/contact: coordonnees client + partage position Google Maps (opt-in) visible au vendeur.
- [ ] Dashboard KPI + commandes a traiter.
- [ ] Rapport stock + historique mouvements (+ commandes/paiements si retenu).

## P2 - Qualite / futur
- [ ] Stripe (carte/international) comme provider additionnel (future amelioration).
- [ ] Matrice fonctionnalites Trial/Basic/Pro + montants HTG fixes.
- [ ] Tests: unit (regles stock/paiement), integration (RLS/RPC), e2e parcours critiques.
- [ ] CI: lint + typecheck + tests.
- [ ] Journalisation metier (audit mouvement/paiement/commande).

## Dependances
- B1 details techniques (integration MonCash/Natcash vers vendeur, verification callbacks) -> bloque module commande/paiement produit.
- B3 details (taux BRH/arrondi, matrice Trial/Basic/Pro) -> bloque billing final.
- Schema Supabase/RLS/RPC -> bloque implementation features.
