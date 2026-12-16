# 21 - Registre des risques

| ID | Risque | Impact | Prob. | Mitigation |
|---|---|---|---|---|
| R1 | APIs MonCash/Natcash limitent paiement vers compte vendeur ou verification | Blocage flux B1 | M | Confirmer docs/API officielles avant dev; concevoir abstraction provider |
| R2 | Double callback paiement applique double stock/debit metier | Donnees fausses | M | Idempotence `(provider,external_ref)` + transaction DB |
| R3 | Confirmation navigateur prise comme preuve | Fraude/incoherence | M | Verification serveur uniquement |
| R4 | Fuite donnees cross-user | Critique securite | M | RLS + tests integration + revue |
| R5 | Taux BRH obsolete/mal applique | Prix incorrect | M | Table taux avec `effective_at`, audit, affichage taux utilise |
| R6 | Stock negatif en concurrence | Stock faux | M | RPC transactionnelle + check `current_stock >= 0` |
| R7 | PII localisation exposee | Risque vie privee | M | Opt-in, acces limite commande, pas tracking continu |
| R8 | Scope MVP trop large (marketplace + billing + stock) | Retard | H | Tranches MVP (doc 04), valider matrice features |
| R9 | Secrets commites | Compromission | M | `.env`, gitignore, revue, rotation |
| R10 | Incoherences legacy reproduites en V2 | Dette technique | M | Schema cible propre + contraintes + tests |
