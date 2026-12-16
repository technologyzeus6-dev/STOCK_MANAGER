# 17 - Parcours utilisateurs (MVP)

## Parcours A - Vendeur (creation compte + abonnement)
1. Inscription compte (gratuit).
2. Choix plan vendeur: Trial 2 mois / Basic / Pro.
3. Si Trial: activation immediate (si eligible).
4. Si Basic/Pro: paiement MonCash/Natcash, confirmation serveur, abonnement actif.
5. Acces espace vendeur (produits, stock, commandes, rapports).

## Parcours B - Vendeur (gestion stock)
1. Creer produit (SKU, prix HTG, stock, seuil).
2. Enregistrer mouvements `in/out/adjustment`.
3. Systeme bloque si stock negatif.
4. Consulter dashboard + rapports.

## Parcours C - Acheteur (achat produit)
1. Se connecter (compte gratuit requis).
2. Consulter produit d'un vendeur.
3. Saisir quantite + coordonnees livraison + partager position Maps (opt-in) ou adresse manuelle.
4. Payer via MonCash/Natcash (vers compte vendeur).
5. Confirmation serveur => commande payee.
6. Suivre statut commande.

## Parcours D - Vendeur (traitement commande)
1. Recoit commande payee.
2. Verifie coordonnees/position client.
3. Contacte client (tel/WhatsApp).
4. Met a jour statut (contacted/ready/in_delivery/completed).
5. Stock deja decremente a la confirmation paiement.

## Parcours E - Expiration abonnement
1. Abonnement/trial expire.
2. Acces vendeur bloque (lecture/renouvellement selon regle TBD).
3. Donnees conservees.
