# 05 - Carte pages / routes (legacy)

> Fait observe dans le code. "Auth?" = presence d'un controle session. "Scope user?" = filtre par utilisateur.

| Page | Role | Auth? | Scope user? | Entrees | Ecritures DB / Stripe | Sortie / redirection | Anomalies |
|---|---|---|---|---|---|---|---|
| `index.php` | Landing marketing | Non | n/a | liens ancres | aucune | vers `login.php`/`register.php` | lien `Gestion_Stock/register.php` dans markup (incoherent) |
| `register.php` | Form inscription | Non | n/a | nom,email,mdp,csrf | genere CSRF session | POST `process_register.php` | - |
| `process_register.php` | Creation compte en attente | Non (CSRF requis) | n/a | POST inscription | INSERT `utilisateurs` (`statut_paiment='en_attente'`) | redirect `paiement.php?id=` | pas de transaction; pas de nettoyage si Stripe echoue ensuite |
| `paiement.php` | Creation session Stripe abonnement | Non | par `id` URL | `GET id` | Stripe Checkout Session | redirect Stripe / login si deja valide | utilisateur non authentifie peut lancer paiement pour un id connu |
| `success.php` | Confirmation abonnement | Non | par `id` URL | `id`,`session_id` | UPDATE `utilisateurs.statut_paiment='valide'` si paid | affiche lien login | pas de verification que session Stripe correspond au user |
| `cancel.php` | Annulation abonnement | Non | par `id` URL | `id` | UPDATE `utilisateurs.statut_paiement='refuse'` | lien reessayer | colonne `statut_paiement` (typo/incoherence) |
| `login.php` | Connexion | Non | n/a | email,mdp | SELECT utilisateur | session + redirect `dashboard.php` si valide | message paiement requis sinon; enum statut limite |
| `logout.php` | Deconnexion | Non | n/a | session | detruit session | redirect `login.php` | - |
| `dashboard.php` | Tableau de bord | Oui | Non (produits globaux) | session | SELECT produits/ventes agregats | liens actions | requete `ventes` inconnue; produits non filtres user; liens edit/delete inexistants |
| `product.php` | Liste + ajout + suppression produit | Session utilisee (pas guard explicite avant include) | Oui | POST ajout/supprimer | INSERT/DELETE `produits` | reload page | `modifier_produit.php` lien casse; pas de guard clair avant HTML |
| `modifier_product.php` | Edition/ajout/suppression (page confuse) | Non | Non | POST/GET supprimer | INSERT/DELETE `produits` global | redirect `produits.php` | critique: pas auth/scope; nom/role confus; liens casses |
| `mouvements.php` | Rapport mouvements filtre | Non guard visible | Non | GET filtres | SELECT `mouvements` join `produits` | affiche table | schema mouvements different de `rapport.php`; pas de scope user |
| `rapport.php` | Resume stock + historique mouvements | Oui | Oui (partiel) | GET dates | SELECT produits/mouvements | affiche | reset vers `rapports.php` (casse); attend colonnes `m.type` |
| `paiement_product.php` | Checkout Stripe achat produit | Session demarree, pas guard | n/a | produit_id, quantite | Stripe Checkout Session | redirect Stripe | pas de metadata commande; conversion HTG/USD fixe; pas d'effet stock |
| `paiement_product_success.php` | Confirmation achat produit | Non guard | n/a | `session_id` | SELECT Stripe session/intent seulement | message succes | aucun update stock/vente/mouvement |
| `paiement_product_cancel.php` | Annulation achat produit | Non guard | n/a | - | aucune | lien retour | - |

## Navigation cassee (constat)
- `dashboard.php` -> `edit_product.php`, `delete_product.php` (absents).
- `product.php` / `modifier_product.php` -> `modifier_produit.php` (absent; fichier reel `modifier_product.php`).
- `modifier_product.php` / `rapport.php` -> `produits.php` / `rapports.php` (absents).
- `includes/dasheader.php` pointe vers pages existantes mais ne protege pas l'acces.

## Includes / config
- `includes/header.php`: nav publique Bootstrap.
- `includes/dasheader.php`: nav connectee Bootstrap (pas de check session).
- `includes/footer.php`: footer.
- `config/app.php`: BASE_URL/prix/noms.
- `config/db.php`: PDO MySQL hardcode.
- `config/stripe.php`: cle secrete Stripe hardcodee (critique).
