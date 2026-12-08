# Indices — Attaques Kerberos

> Ouvre un palier **seulement** si tu es vraiment bloqué.

## « J'ai une liste d'utilisateurs, comment j'obtiens un mot de passe ? »

<details><summary>Palier 1 — coup de pouce</summary>

Kerberos peut, dans certaines configurations, te remettre un **élément chiffré avec le mot de passe
d'un compte** — que tu peux ensuite attaquer **hors ligne**, tranquillement, sans toucher au domaine.
La question est : *quels comptes sont dans cette configuration ?*
</details>

<details><summary>Palier 2 — classe de vuln</summary>

Deux grands motifs à connaître :
- des comptes dont la **pré-authentification** est désactivée → on peut demander un élément crackable sans mot de passe ;
- des comptes de **service** (identifiables par un attribut de type « nom de service ») → on peut demander un
  ticket chiffré avec leur secret.

Dans les deux cas : tu récupères un blob, tu le **casses hors ligne**.
</details>

<details><summary>Palier 3 — où regarder</summary>

Énumère quels comptes rentrent dans chacun de ces deux cas. Puis passe les blobs obtenus à un casseur de
hash **hors ligne** avec une bonne wordlist. Un mot de passe faible sur un compte de service est un
raccourci classique — et le point de départ de l'étape suivante (le graphe).
</details>

---

> ⚠️ Bonne hygiène : ces attaques se font **hors ligne** après récupération. Évite le brute force **en ligne**
> massif contre le domaine — bruyant, et ça peut verrouiller des comptes (et fausser le test).
