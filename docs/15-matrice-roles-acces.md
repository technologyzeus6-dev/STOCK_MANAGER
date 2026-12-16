# 15 - Matrice roles & acces (brouillon)

## Roles MVP
- **Visiteur**: non connecte.
- **Utilisateur (compte)**: connecte, profil de base.
- **Acheteur**: utilisateur connecte passant commande.
- **Vendeur**: utilisateur avec abonnement vendeur actif/essai valide.
- **Service systeme** (backend/RPC): applique effets metier confirmes (paiement, stock).

## Acces par module (MVP)
| Module/action | Visiteur | Utilisateur | Acheteur | Vendeur abonne | Systeme |
|---|---|---|---|---|---|
| Voir landing / infos | Oui | Oui | Oui | Oui | n/a |
| Creer compte / se connecter | Oui | Oui | Oui | Oui | n/a |
| Voir/modifier son profil | Non | Oui (soi) | Oui (soi) | Oui (soi) | n/a |
| Activer essai/abonnement vendeur | Non | Oui (soi) | Oui (soi) | Oui (soi) | applique confirmation |
| CRUD produits | Non | Non | Non | Oui (ses produits) | n/a |
| Mouvements stock manuels | Non | Non | Non | Oui (ses produits) | peut ecrire mouvement auto |
| Voir dashboard/rapports stock | Non | Non | Non | Oui (ses donnees) | n/a |
| Acheter produit | Non | Oui | Oui (compte connecte) | Oui | n/a |
| Voir ses commandes acheteur | Non | Oui (siennes) | Oui (siennes) | Oui (si acheteur) | n/a |
| Voir commandes recues vendeur | Non | Non | Non | Oui (siennes) | n/a |
| Voir position/adresse livraison commande | Non | Non | Oui (sa commande) | Oui (commande recue) | n/a |
| Confirmer paiement / appliquer effet metier | Non | Non | Non | Non | Oui |

## Regles d'acces critiques
- Toute donnee metier filtree par ownership (RLS).
- Aucun acces cross-user (produits, mouvements, commandes, transactions).
- Paiement confirme uniquement par verification serveur/provider.
- Stock decremente seulement apres confirmation paiement (commandes).
