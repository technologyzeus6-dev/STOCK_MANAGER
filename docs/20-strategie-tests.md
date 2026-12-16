# 20 - Strategie de tests (brouillon)

## Niveaux
- **Unitaires**: calculs HTG (`prix_usd * taux_brh`), regles stock negatif, transitions statuts commande/paiement.
- **Integration (Supabase/DB)**: RLS ownership, RPC `create_stock_movement`, RPC confirmation paiement idempotente, contraintes FK/unique/check.
- **E2E**: parcours critiques utilisateur (navigateur).
- **Manuels/exploratoires**: flux MonCash/Natcash sandbox, UX Maps opt-in/fallback.

## Parcours critiques E2E
1. Inscription -> activation trial -> acces vendeur.
2. Basic/Pro: initiation paiement -> confirmation serveur -> abonnement actif.
3. CRUD produit + mouvement entree/sortie; sortie > stock => refus.
4. Acheteur connecte commande produit -> paiement confirme -> stock decremente + mouvement `out` + commande payee.
5. Vendeur consulte commande, contacte client, complete livraison.
6. Double callback paiement => aucun double effet.

## Cas paiement a tester
- succes / echec / annulation / expiration / timeout
- montant mismatch
- reference externe dupliquee
- callback avant ou apres retour navigateur

## Securite
- utilisateur A ne lit/modifie jamais donnees utilisateur B (RLS).
- routes vendeur bloquees sans abonnement actif.
- pas de secret expose client.

## Sortie attendue avant release
- tests unitaires + integration passes en CI.
- checklist acceptation MVP (doc 18) validee sur staging.
