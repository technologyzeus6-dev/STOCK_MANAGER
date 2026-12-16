# 18 - Checklist acceptation MVP

## Auth / comptes
- [ ] Inscription/connexion/deconnexion fonctionne.
- [ ] Compte acheteur cree sans abonnement.
- [ ] Espace vendeur inaccessible sans abonnement/essai actif.

## Abonnement
- [ ] Trial 2 mois activable.
- [ ] Basic/Pro calcules en HTG via taux BRH actif.
- [ ] Paiement abonnement confirme serveur avant activation.
- [ ] Expiration bloque acces vendeur.

## Produits / stock
- [ ] CRUD produit scope vendeur.
- [ ] SKU unique par vendeur.
- [ ] `current_stock` mis a jour correctement.
- [ ] Operation refusée si stock negatif (B8).

## Commande / paiement produit
- [ ] Acheteur connecte peut commander.
- [ ] Paiement MonCash/Natcash initie et trace (`pending`).
- [ ] Confirmation serveur marque paiement `success` et commande `paid`.
- [ ] Stock decremente une seule fois (idempotence).
- [ ] Double callback ne double pas mouvement/stock.
- [ ] Echec paiement ne modifie pas stock.

## Livraison / contact
- [ ] Coordonnees client enregistrees.
- [ ] Partage position Maps opt-in fonctionne; fallback adresse manuelle.
- [ ] Vendeur voit infos livraison de ses commandes seulement.

## Securite / donnees
- [ ] RLS empeche acces cross-user.
- [ ] Aucun secret en code.
- [ ] Montants HTG/taux traces pour abonnements.
