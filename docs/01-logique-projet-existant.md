# 01 - Logique du projet existant (legacy PHP)

> Base: code PHP racine + `config/` + `includes/`. Aucun schema SQL dans le repo (modele infere des requetes).

## 1. Vue d'ensemble
- Application PHP sans framework, servie depuis la racine, prevue pour XAMPP/Apache.
- URL de base hardcodee: `config/app.php` => `http://localhost/StockManager_Pro2025`.
- DB: PDO MySQL `gestion_stock` (`config/db.php`, user `root`, mot de passe vide).
- UI: Bootstrap sur pages publiques/auth/produits/mouvements/rapport; Tailwind CDN sur `dashboard.php`.
- Stripe: `vendor/` commite, SDK `stripe/stripe-php`.

## 2. Modules et flux

### 2.1 Landing / marketing
- `index.php`: page publique statique (sections accueil/fonctionnalites/tarifs/equipe/contact). Boutons vers `login.php` / `register.php`.

### 2.2 Inscription + abonnement (Stripe Checkout)
- `register.php`: formulaire (nom, email, mot de passe >=6), CSRF session, POST vers `process_register.php`.
- `process_register.php`: valide CSRF/champs, refuse email deja utilise, hash bcrypt, insert `utilisateurs` avec `statut_paiment='en_attente'`, redirige vers `paiement.php?id=...`.
- `paiement.php`: verifie utilisateur existe et non `valide`, cree session Stripe Checkout (USD, `PRODUCT_NAME/PRODUCT_PRICE_USD`), success/cancel URLs vers `success.php`/`cancel.php`.
- `success.php`: verifie session Stripe cote serveur (`payment_status=paid`) puis `UPDATE utilisateurs SET statut_paiment='valide'`.
- `cancel.php`: met `statut_paiement='refuse'` (nom de colonne different) puis affiche message.
- `login.php`: verifie email + mot de passe; autorise acces dashboard seulement si `statut_paiment === 'valide'`.

### 2.3 Espace connecte (gestion stock)
- `dashboard.php`: exige session; charge produits (global, sans filtre user), calcule total produits/valeur stock/alertes; tente aussi stats ventes (`ventes` table). Liens vers `product.php`, `paiement_product.php`, `rapport.php`, `mouvements.php`.
- `product.php`: exige session; ajoute produit (par `user_id`, code unique par user), supprime produit (scope user), liste produits du user.
- `modifier_product.php`: page d'edition/ajout/suppression produits **sans controle session/user** (risque securite majeur); insert/delete non scopes user; redirections vers `produits.php`.
- `mouvements.php`: filtre/liste mouvements (`type_mouvement`, `date_mouvement`) avec jointure produits; pas de filtre user visible; pas de creation de mouvement.
- `rapport.php`: exige session; resume stock (scope user) + historique mouvements (scope user par jointure) avec filtre dates; reset pointe `rapports.php`.
- `logout.php`: detruit session, redirige login.

### 2.4 Paiement produit (achat)
- `paiement_product.php`: liste produits, calcule total JS, convertit HTG->USD fixe (`0.0075`), cree session Stripe Checkout; ne transmet pas metadata produit/quantite/user.
- `paiement_product_success.php`: recupere session Stripe et affiche succes; **ne met pas a jour stock, ne cree pas vente, ne cree pas mouvement**.
- `paiement_product_cancel.php`: message annulation.

## 3. Regles metier observees (faits code)
- Compte utilisable seulement apres paiement abonnement valide (`statut_paiment='valide'`).
- Produit: nom, code, categorie, quantite, prix_unitaire, seuil_alerte.
- Alerte stock faible: `quantite <= seuil_alerte` (dashboard produit/rapport/listing).
- Valeur stock: `quantite * prix_unitaire`.
- Mouvements: consultation uniquement (entree/sortie) ; aucune ecriture de mouvement dans le code.

## 4. Cartographie rapide (fichier -> role)
- Config: `config/app.php` (BASE_URL/prix abo), `config/db.php` (PDO), `config/stripe.php` (cle secrete).
- Layout: `includes/header.php` (public), `includes/dasheader.php` (nav connectee), `includes/footer.php`.
- Auth/abo: `register.php`, `process_register.php`, `paiement.php`, `success.php`, `cancel.php`, `login.php`, `logout.php`.
- Stock: `dashboard.php`, `product.php`, `modifier_product.php`, `mouvements.php`, `rapport.php`.
- Achat produit Stripe: `paiement_product.php`, `paiement_product_success.php`, `paiement_product_cancel.php`.
