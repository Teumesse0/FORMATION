# Indices — Énumération de services

> Ouvre un palier **seulement** si tu es vraiment bloqué.

## « J'ai des ports ouverts mais je ne sais pas quoi en faire »

<details><summary>Palier 1 — coup de pouce</summary>

Un port ouvert est une **question**, pas une réponse. Pour chacun : *quel service ? quelle version ?
que me donne-t-il sans que je m'authentifie ?* La version est souvent la clé de tout.
</details>

<details><summary>Palier 2 — technique</summary>

Énumère **service par service**, avec les outils dédiés à chacun (il existe des scripts d'énumération
spécifiques par protocole). Récupère systématiquement : bannière, version exacte, contenu accessible
en anonyme, et présence éventuelle d'une **application** par-dessus (ex. un CMS derrière un service web).
</details>

<details><summary>Palier 3 — où regarder</summary>

Quand tu identifies une **application** (un CMS, un panneau de gestion) sur un hôte, note son **nom ET sa version**,
puis cherche si cette version précise a une vulnérabilité publique connue. Un CMS exposé sur une machine
« annexe » est un point d'entrée classique — ne le néglige pas parce qu'il n'a pas l'air central.
</details>

---

## « Un service me demande des identifiants »

<details><summary>Palier 1 — coup de pouce</summary>

Avant de « casser » quoi que ce soit : as-tu essayé les identifiants **par défaut** du produit, ou des
identifiants **déjà trouvés ailleurs** ? Les gens réutilisent les mots de passe.
</details>

<details><summary>Palier 2 — technique</summary>

Garde un fichier central de **tous** les identifiants / noms d'utilisateur glanés (sur le web, dans des
fichiers de conf, des bannières). Teste-les de façon croisée sur les autres services. Le brute force
en ligne n'est qu'un **dernier recours**, ciblé, jamais aveugle.
</details>
