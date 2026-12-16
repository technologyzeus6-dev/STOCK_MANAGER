# STOCK_MANAGER_V2

## Presentation
Stock Manager V2 est la refonte prevue de l'application legacy PHP/MySQL (`../`). L'objectif est de construire une plateforme web multi-utilisateurs pour le marche haitien: gestion de stock, abonnements vendeurs, commandes produit, paiements reels via MonCash/Natcash, et livraison/remise coordonnee entre vendeur et acheteur.

Le code V2 n'est pas encore implemente: ce dossier contient actuellement la documentation de cadrage et de planification.

## Perimetre V2 (valide)
- **Compte utilisateur**: inscription gratuite.
- **Acheteur**: tout utilisateur connecte peut acheter un produit (pas d'abonnement requis).
- **Vendeur**: utilisateur abonne (essai 2 mois, Basic 10 USD/mois, Pro 15 USD/mois, equivalents HTG via taux BRH).
- **Produits/stock**: chaque vendeur gere ses produits; stock courant sur produit; stock negatif interdit.
- **Commandes**: achat produit d'un vendeur par un acheteur; paiement vers compte MonCash/Natcash du vendeur; confirmation serveur -> commande payee + decrement stock + mouvement.
- **Livraison**: vendeur contacte client; partage de position Google Maps opt-in avec fallback adresse manuelle.
- **Devise**: HTG (USD uniquement reference prix).
- **Paiements**: MonCash + Natcash (APIs officielles) en MVP; Stripe = amelioration future.
- **Donnees**: base Supabase/PostgreSQL neuve (pas d'import legacy MySQL).

## Stack cible
- React + TypeScript + Vite
- Tailwind CSS
- Supabase (Auth, PostgreSQL, RLS, RPC/Edge Functions)
- TanStack Query + React Hook Form + Zod (proposes)
- Google Maps (partage position/livraison)

## Etat actuel
- Documentation de cadrage: prete (`docs/01` a `docs/23`).
- Git: initialise dans ce folder; aucune implementation encore.
- Prochaine phase: axes d'amelioration, puis initialisation technique du projet V2.

## Documents (index)
- `docs/01-logique-projet-existant.md` - cartographie modules, flux, regles metier observees.
- `docs/02-modele-donnees-et-risques.md` - schema infere du legacy, incoherences, risques.
- `docs/03-cadrage-v2.md` - cible fonctionnelle/technique V2.
- `docs/04-plan-execution-etape-par-etape.md` - plan phase par phase.
- `docs/05-carte-pages-et-routes.md` - carte pages/routes legacy.
- `docs/06-backlog-v2-priorise.md` - backlog P0/P1/P2.
- `docs/07-decisions-et-migration-checklist.md` - statut decisions B1-B8.
- `docs/08-decisions-validees-et-questions.md` - log decisions client.
- `docs/09-spec-fonctionnelle-mvp.md` - spec MVP (brouillon avec TBD).
- `docs/10-schema-cible-supabase.md` - schema Supabase/PostgreSQL + RLS/RPC.
- `docs/11-flux-paiements-commande.md` - flux MonCash/Natcash.
- `docs/12-points-ouverts-implementation.md` - points a trancher avant code.
- `docs/13-regles-tarification-abonnement.md` - tarifs, taux BRH, matrice.
- `docs/14-glossaire.md` - vocabulaire.
- `docs/15-matrice-roles-acces.md` - roles/droits MVP.
- `docs/16-contrat-entites-champs.md` - contrat entites/champs/enums.
- `docs/17-parcours-utilisateurs.md` - parcours vendeur/acheteur/livraison.
- `docs/18-checklist-acceptation-mvp.md` - criteres d'acceptation.
- `docs/19-env-config-secrets.md` - variables env/secrets.
- `docs/20-strategie-tests.md` - tests et parcours critiques.
- `docs/21-registre-risques.md` - risques/mitigations.
- `docs/22-structure-projet-v2.md` - arborescence/conventions.
- `docs/23-journal-decisions.md` - journal decisions.
- `docs/24-workflow-git-planning.md` - conventions Git et lots de travail.
- `docs/25-planning-travail-git.md` - planning de travail versionne.

## Regles de travail
- Ne pas coder V2 avant cadrage/spec valides.
- Distinguer fait observe / hypothese / decision a valider.
- Ne jamais commiter de secrets ou donnees personnelles reelles.
