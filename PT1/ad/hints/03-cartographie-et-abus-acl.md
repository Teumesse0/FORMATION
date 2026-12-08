# Indices — Cartographie & abus d'ACL

> Ouvre un palier **seulement** si tu es vraiment bloqué.

## « J'ai un compte mais il n'a aucun privilège »

<details><summary>Palier 1 — coup de pouce</summary>

« Pas de privilège » au sens admin ≠ « aucun pouvoir ». En AD, un compte anodin a parfois un **droit précis
sur un objet précis** (un autre utilisateur, un groupe). C'est invisible à l'œil nu — il faut **cartographier**.
</details>

<details><summary>Palier 2 — technique</summary>

Collecte les données du domaine (utilisateurs, groupes, droits, appartenances) et importe-les dans un
**outil de graphe** fait pour ça. Il te montrera les **relations** : « ce compte peut réinitialiser le
mot de passe de celui-là », « ce groupe a du contrôle sur cet objet »… Cherche un **chemin** depuis ton
compte vers quelque chose de privilégié.
</details>

<details><summary>Palier 3 — où regarder</summary>

Les droits qui font gagner sont ceux qui permettent de **prendre le contrôle d'un autre principal** :
pouvoir changer son mot de passe, l'ajouter à un groupe, écrire sur ses attributs, ou s'approprier un objet.
Suis la chaîne : chaque droit abusé te rapproche d'un objet à plus fort privilège. L'outil de graphe te
donne souvent la marche à suivre pour chaque type d'arête.
</details>
