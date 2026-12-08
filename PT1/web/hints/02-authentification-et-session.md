# Indices — Authentification & session

> Ouvre un palier **seulement** si tu es vraiment bloqué.

## « L'authentification a l'air solide »

<details><summary>Palier 1 — coup de pouce</summary>

« L'écran de login » et « le mécanisme d'authentification » sont deux choses différentes. Le formulaire
peut être propre, et pourtant la **gestion de session** ou le **reset de mot de passe** peut flancher.
Élargis ton regard au-delà de la page de connexion.
</details>

<details><summary>Palier 2 — classe de vuln</summary>

Passe en revue, une par une : énumération d'utilisateurs (les erreurs disent-elles « user inconnu » vs
« mot de passe faux » ?), robustesse du jeton de session (prévisible ? rejouable ?), et surtout le flux
de **réinitialisation de mot de passe** (jeton devinable, non lié au compte, non expiré).
</details>

<details><summary>Palier 3 — où regarder</summary>

Demande-toi toujours : *puis-je accéder à une ressource « authentifiée » sans présenter de session valide,
simplement en appelant l'URL directement ?* Le contrôle est-il refait **à chaque requête** côté serveur,
ou seulement au moment du login ?
</details>

---

## « Le jeton de session est bizarre »

<details><summary>Palier 1 — coup de pouce</summary>

Si tu peux **lire** une partie du jeton, le dev a peut-être mis dedans quelque chose qu'il n'aurait pas dû.
Décode-le avant de conclure qu'il est opaque.
</details>

<details><summary>Palier 2 — technique</summary>

Repère le format (encodage ? structure en parties ? signature ?). Pose-toi : qu'est-ce qui change
d'un compte à l'autre ? Qu'est-ce que je pourrais **modifier** sans invalider le reste ?
Ne devine pas la réponse ici — teste-la dans ton proxy.
</details>
