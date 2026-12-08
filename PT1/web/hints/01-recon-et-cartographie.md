# Indices — Reconnaissance & cartographie

> Ouvre un palier **seulement** si tu es vraiment bloqué. Cherche d'abord.

## « Je ne sais pas par où commencer »

<details><summary>Palier 1 — coup de pouce</summary>

Avant toute attaque, tu dois connaître la carte. Navigue dans l'appli **comme un vrai client** et
note **chaque fonctionnalité** que tu rencontres. La question n'est pas « quelle faille ? » mais
« **que peut faire cette appli ?** ».
</details>

<details><summary>Palier 2 — technique & outil</summary>

Fais passer **tout** ton trafic par un proxy d'interception. Son **historique** te construit la carte
tout seul : chaque page visitée = une ou plusieurs requêtes enregistrées, avec leurs paramètres.
Complète avec de l'énumération de contenu (fichiers/chemins non liés depuis l'UI).
</details>

<details><summary>Palier 3 — où regarder</summary>

Concentre ton énumération sur ce qui touche à **l'argent et à l'identité** : tout ce qui ressemble à
un compte, une transaction, un virement, un bénéficiaire, un profil. C'est là que les vraies failles
d'une banque se logent — pas sur la page d'accueil marketing.
</details>

---

## « Quelles technos / quel point d'entrée ? »

<details><summary>Palier 1 — coup de pouce</summary>

Le serveur te parle plus que tu ne crois. Regarde **ce qu'il renvoie** même quand tu ne demandes rien de spécial.
</details>

<details><summary>Palier 2 — technique</summary>

Inspecte les **en-têtes de réponse**, les **cookies** (leur nom trahit souvent le framework), les
**messages d'erreur**, et les extensions/formats d'URL. Croise avec les ressources chargées (JS, API).
</details>
