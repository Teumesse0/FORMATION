# Indices — IDOR & contrôle d'accès

> Ouvre un palier **seulement** si tu es vraiment bloqué.

## « Puis-je voir le compte de quelqu'un d'autre ? »

<details><summary>Palier 1 — coup de pouce</summary>

Quand l'appli te montre *ton* compte, **comment** sait-elle que c'est le tien ? Si la réponse est
« parce qu'un identifiant dans la requête le dit », alors demande-toi ce qui se passe si tu changes
cet identifiant.
</details>

<details><summary>Palier 2 — classe de vuln</summary>

C'est le motif **IDOR** (Insecure Direct Object Reference) : le serveur te sert un objet en fonction d'un
identifiant que **tu contrôles**, sans vérifier que cet objet **t'appartient**. Repère tout identifiant
d'objet qui transite (compte, transaction, document, bénéficiaire) et tente de le substituer.
</details>

<details><summary>Palier 3 — où regarder</summary>

Les identifiants prévisibles (numériques, séquentiels) sont les plus parlants : si le tien est *N*,
que renvoie *N-1* ou *N+1* ? Teste aussi bien la **lecture** (voir) que l'**action** (agir sur l'objet d'autrui).
Pense à comparer avec un **second compte** que tu crées toi-même : c'est ton oracle pour prouver l'accès horizontal.
</details>

---

## « Il y a peut-être des fonctions d'admin »

<details><summary>Palier 1 — coup de pouce</summary>

Une fonction cachée dans l'UI n'est pas une fonction protégée. Si le bouton n'apparaît pas, l'endpoint
derrière existe peut-être toujours.
</details>

<details><summary>Palier 2 — technique</summary>

Cherche les endpoints privilégiés (par énumération, par le JS, par les noms de routes) et appelle-les
avec ta session d'utilisateur simple : le serveur **refait-il** le contrôle de rôle, ou se fie-t-il à l'UI ?
C'est le contrôle d'accès **vertical**.
</details>
