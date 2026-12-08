# Web — Méthodologie

Une démarche, pas une recette. L'ordre compte : on ne teste bien que ce qu'on a d'abord compris.

## Étape 1 — Reconnaissance

Objectif : savoir **à quoi tu as affaire** avant de toucher.

- Quelles **technos** tournent derrière ? (en-têtes, cookies, messages d'erreur, extensions d'URL)
- Y a-t-il des **sous-domaines / vhosts / chemins** cachés ?
- Quelles **pages** sont accessibles **sans être connecté** ?

Question à te poser : *« Si j'étais le dev, qu'est-ce que j'aurais oublié de protéger ? »*

## Étape 2 — Cartographie fonctionnelle

Utilise l'appli **comme un vrai client** et dresse la carte de **toutes les fonctionnalités** :

- inscription / connexion / déconnexion / reset de mot de passe
- consultation de compte, de solde, d'historique
- **virement / transfert** (★ le cœur d'une banque — là où l'argent bouge)
- paramètres de profil, bénéficiaires, documents…

Pour **chaque** fonctionnalité, note : quelles requêtes partent ? quels paramètres je contrôle ?

## Étape 3 — Analyse des requêtes

Fais passer tout le trafic par ton **proxy d'interception**. Pour chaque requête intéressante :

- Quels paramètres puis-je **modifier** ? (identifiants, montants, statuts, rôles…)
- Qu'est-ce qui est vérifié **côté serveur** vs seulement **affiché côté client** ?
- Que se passe-t-il si j'envoie une valeur **inattendue** (négative, énorme, vide, d'un autre utilisateur) ?

## Étape 4 — Test par classe de vulnérabilité

Ne teste pas « au hasard » : balaie **méthodiquement** les classes (voir [`checklist.md`](./checklist.md)).
Pour une banque, priorise dans cet ordre :

1. **Contrôle d'accès / IDOR** — accéder aux données/actions d'un autre compte.
2. **Logique métier** — opérations interdites mais acceptées.
3. **Race conditions** — exploiter la concurrence sur les opérations d'argent.
4. Puis les classiques : injections, auth/session, upload, etc.

## Étape 5 — Démonstration d'impact

Trouver une faille, c'est bien. **Prouver l'impact métier**, c'est le livrable.
Formule toujours : *« En faisant X, un attaquant peut obtenir Y, ce qui coûte Z à la banque. »*

## Étape 6 — Documentation

Capture **la requête**, **la réponse**, et **la reproduction minimale**. Au fil de l'eau.

➡️ Bloqué sur une étape ? Va voir les [`hints/`](./hints/).
