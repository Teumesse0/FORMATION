# Rédiger un constat qui tient la route

Un constat faible = « j'ai trouvé une IDOR ». Un bon constat **prouve**, **explique l'impact** et **dit comment corriger**.

## Les 6 champs obligatoires

1. **Titre** — court, factuel, orienté problème.
   - ❌ « Bug sur la page compte »
   - ✅ « Accès non autorisé aux comptes d'autres clients via manipulation d'identifiant »

2. **Criticité** — justifiée (voir [`criticite.md`](./criticite.md)), jamais « au feeling ».

3. **Description** — qu'est-ce que la faille, en langage clair. Un lecteur non spécialiste doit saisir le principe.

4. **Étapes de reproduction** — numérotées, minimales, **rejouables par un tiers**. Si quelqu'un ne peut pas
   reproduire, le constat n'existe pas.

5. **Impact métier** — la partie qui fait agir le client. Formule toujours :
   > « En faisant *X*, un attaquant peut obtenir *Y*, ce qui entraîne *Z* pour la banque. »
   (vol de fonds, fuite de données clients, atteinte à la conformité, perte de confiance…)

6. **Recommandation** — concrète et **vérifiable**. Pas « sécuriser l'application » mais « vérifier côté
   serveur que l'objet demandé appartient à l'utilisateur authentifié, à chaque requête ».

## Preuves : les bons réflexes

- Capture la **requête ET la réponse** pertinentes.
- **Anonymise** : masque les vraies données sensibles dans les captures (y compris en lab, c'est une bonne habitude).
- Montre le **minimum** qui prouve la faille — pas 20 captures redondantes.

## Erreurs fréquentes

- Décrire l'outil plutôt que la faille (« j'ai lancé tel scanner ») → décris **le problème**, pas la commande.
- Oublier l'impact → un constat sans impact métier se fait ignorer.
- Recommandation vague → donne une correction qu'on peut **implémenter et vérifier**.
- Mélanger deux failles dans un seul constat → **une faille = un constat**.

## Mini-exemple de structure (fictif, générique)

> **Titre :** Dépassement de solde via absence de contrôle serveur
> **Criticité :** Élevée
> **Description :** Le montant d'une opération n'est validé que par l'interface ; le serveur l'accepte tel quel.
> **Repro :** 1) intercepter l'opération ; 2) modifier le montant au-delà du solde ; 3) renvoyer ; 4) observer l'état.
> **Impact :** Un client peut engager plus que son solde → perte financière directe pour la banque.
> **Reco :** Valider côté serveur, à chaque opération, que le montant est positif et couvert par le solde réel.

*(C'est un exemple de **forme**, pas un constat de la cible — à toi de produire les vrais.)*
