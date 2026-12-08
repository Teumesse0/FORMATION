# Indices — Escalade jusqu'au domaine

> Ouvre un palier **seulement** si tu es vraiment bloqué.

## « J'ai un droit de contrôle sur un objet privilégié, et après ? »

<details><summary>Palier 1 — coup de pouce</summary>

Un droit de contrôle sur un objet, c'est le droit de le **devenir** ou de le **manipuler**. Si cet objet
est privilégié (ou membre d'un groupe privilégié), tu tiens le fil — reste à le tirer dans le bon ordre.
</details>

<details><summary>Palier 2 — technique</summary>

Transforme ton droit en **capacité concrète** : selon l'arête, ça peut être réinitialiser un mot de passe,
t'ajouter à un groupe à fort privilège, ou écrire un attribut qui te confère un accès. Une fois membre
d'un groupe suffisamment puissant, tu accèdes à des opérations réservées au domaine.
</details>

<details><summary>Palier 3 — où regarder</summary>

L'objectif final, c'est une position qui te permet d'**extraire les secrets d'authentification du domaine**
(ce que seuls les comptes très privilégiés peuvent faire). Une fois ces secrets en main, l'accès au
contrôleur de domaine et à n'importe quel compte en découle. Pense « quel groupe / quel droit me donne
cette capacité d'extraction ? » et fais-en ta cible.
</details>

---

## Rappels de pro

<details><summary>Hygiène & remédiation</summary>

- **Note chaque modification** (ajout à un groupe, reset, création d'objet) pour pouvoir la **réverter** :
  tu laisses le domaine comme tu l'as trouvé.
- Dans le **rapport**, la vraie valeur n'est pas « j'ai eu les droits domaine » mais **la relation précise
  à corriger** : quel droit, sur quel objet, attribué à qui, et pourquoi c'est dangereux.
</details>
