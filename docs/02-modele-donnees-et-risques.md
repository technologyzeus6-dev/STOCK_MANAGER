# 02 - Modele de donnees infere et risques

> Aucun fichier `.sql`/migration dans le repo. Le schema ci-dessous est **infere des requetes PHP**.

## 1. Entites inferees

### `utilisateurs` (confirme par auth/paiement)
| Colonne (vue) | Usage code | Source |
|---|---|---|
| `id` | PK/session | login/register/paiement |
| `nom` | affichage/session | register/dashboard |
| `email` | login unique / Stripe customer_email | register/login/paiement |
| `mot_de_passe` | hash bcrypt | process_register/login |
| `statut_paiment` | etat abonnement (`en_attente`/`valide`) | process_register/paiement/success/login |

### `produits` (confirme par CRUD/dashboard/rapports)
| Colonne (vue) | Usage code | Source |
|---|---|---|
| `id` | PK | product/dashboard/mouvements |
| `user_id` | proprietaire (partiellement applique) | product/rapport |
| `nom` | libelle | product/dashboard/rapport |
| `code` | code unique par user (insert) | product |
| `categorie` | affichage/filtre potentiel | product/dashboard |
| `quantite` | stock courant | product/dashboard/rapport |
| `prix_unitaire` | valorisation | product/dashboard/rapport |
| `seuil_alerte` | alerte stock faible | product/dashboard |

### `mouvements` (confirme par lecture seule)
Colonnes vues: `id`, `id_produit`/`produit_id` (incoherence), `date_mouvement`, `quantite`, et type via `type` OU `type_mouvement` (incoherence).
- `rapport.php` lit `m.type` (`entre`/`sortie`).
- `mouvements.php` lit `m.type_mouvement` (`entree`/`sortie`, accent) et filtre par `produit_id`.

### `ventes` (reference seulement)
- `dashboard.php` requete `SUM(montant), date_ventes` mais aucune ecriture/structure dans le repo.

## 2. Relations inferees
- `utilisateurs (1) -> (N) produits` via `produits.user_id` (intention code).
- `produits (1) -> (N) mouvements` via `mouvements.id_produit`/`produit_id` (nom a confirmer).
- `ventes` -> lien produit/user inconnu (non prouve).

## 3. Incoherences / risques (impact V2)

| ID | Constat (fait) | Impact | Priorite |
|---|---|---|---|
| D1 | Colonne statut: `statut_paiment` vs `statut_paiement` (`cancel.php`) | etat abonnement incoherent | Haute |
| D2 | Mouvements: `type` vs `type_mouvement`, `id_produit` vs `produit_id`, valeurs `entre/entree` | rapports/mouvements incompatibles | Haute |
| D3 | Aucune creation de mouvement en code | historique non fiable | Haute |
| D4 | `paiement_product_success.php` ne met pas a jour stock/vente/mouvement | paiement produit sans effet metier | Haute |
| D5 | `modifier_product.php` sans session ni scope user + insert/delete global | fuite/modification inter-comptes | Critique |
| D6 | `dashboard.php` liste produits globalement (pas user_id) | fuite donnees entre utilisateurs | Critique |
| D7 | `mouvements.php` lit tous mouvements (pas user scope) | fuite donnees | Haute |
| D8 | Table `ventes` requetee mais absente du code schema | requete peut echouer / KPI faux | Moyenne |
| D9 | Noms de pages incoherents (`edit_product.php`, `delete_product.php`, `modifier_produit.php`, `produits.php`, `rapports.php`) | navigation cassee | Haute |
| D10 | Cle Stripe hardcodee dans `config/stripe.php` | fuite secret | Critique |
| D11 | Conversion HTG->USD hardcodee cote client/serveur (`paiement_product.php`) | montants faux / incoherents | Moyenne |
| D12 | Pas de contraintes DB visibles (unicite email/code, FK, checks) | integrite non garantie | Haute |

## 4. Questions a trancher avant modele V2
- Le statut abonnement reste-t-il binaire (en_attente/valide) ou devient-il un historique de paiements?
- Un "achat produit" est-il une entree de stock, une vente client, ou un paiement interne? (actuellement ambigu)
- Les mouvements sont-ils la source de verite du stock, ou le champ `produits.quantite`?
- Les categories sont-elles libres (texte) ou une table de reference?
- Multi-utilisateur = isolation stricte par compte (obligatoire en V2).
