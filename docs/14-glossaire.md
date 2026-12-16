# 14 - Glossaire metier et technique

| Terme | Definition (contexte projet) |
|---|---|
| Legacy | Version PHP/MySQL actuelle a la racine du repo. |
| V2 | Nouvelle version cible (React/TS/Vite/Supabase) en cadrage. |
| Vendeur | Utilisateur avec abonnement actif (trial/basic/pro) qui gere stock/produits/commandes. |
| Acheteur | Utilisateur connecte qui achete un produit d'un vendeur (compte gratuit). |
| `current_stock` | Quantite courante stockee sur le produit (source de verite B2). |
| Mouvement stock | Trace d'entree/sortie/ajustement modifiant le stock. |
| Stock negatif | Cas interdit: operation qui ferait passer `current_stock` sous 0 (B8). |
| MonCash / Natcash | Providers paiement locaux Haiti (MVP). |
| BRH | Banque de la Republique d'Haiti; source de reference du taux USD/HTG. |
| Taux BRH | Valeur de conversion USD->HTG (actuelle ref 143, evolutif). |
| Confirmation serveur | Verification paiement cote backend/provider (callback/API), pas confiance au navigateur. |
| Idempotence | Rejouer le meme callback ne doit appliquer l'effet metier qu'une seule fois. |
| RLS | Row Level Security (Supabase/PostgreSQL) pour isoler les donnees par utilisateur. |
| RPC | Fonction SQL/serveur callable pour logique metier atomique. |
| PII | Donnees personnelles (tel, adresse, position). |
