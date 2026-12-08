# Indices — Logique métier & transferts

> Le cœur d'un pentest bancaire. Ouvre un palier **seulement** si tu es vraiment bloqué.

## « Le virement fonctionne normalement, je ne vois pas de faille »

<details><summary>Palier 1 — coup de pouce</summary>

Une faille de logique métier n'est pas un « bug » : c'est l'appli qui fait **exactement ce que tu lui
demandes**… alors qu'elle n'aurait jamais dû l'autoriser. Ne cherche pas une erreur — cherche une
**règle du monde réel** que l'appli ne fait pas respecter.
</details>

<details><summary>Palier 2 — classe de vuln</summary>

Reprends chaque règle implicite d'une banque et teste si le **serveur** la fait respecter (pas juste l'UI) :
- un montant doit être **positif** → et si je l'envoie négatif / nul ?
- on ne peut virer que ce qu'on **possède** → le solde est-il vérifié côté serveur avant débit ?
- un processus a des **étapes** → puis-je en sauter une, ou rejouer une étape ?
- un champ est « en lecture seule » dans l'UI → est-il vraiment immuable côté serveur ?
</details>

<details><summary>Palier 3 — où regarder</summary>

Intercepte la requête de **transfert** et manipule, un à un, **chaque** paramètre : le montant, le compte
source, le compte destinataire, un éventuel statut/validation. L'important n'est pas ce que l'UI t'autorise
à saisir — c'est ce que le serveur **accepte** quand tu contournes l'UI. Observe l'effet sur les soldes.
</details>

---

## « Je modifie le paramètre mais rien ne change »

<details><summary>Palier 1 — coup de pouce</summary>

Modifies-tu la requête **au bon moment** ? Beaucoup d'étudiants changent la valeur dans le navigateur,
que le JS « corrige » ensuite. Agis **après** le navigateur, sur la requête réelle qui part.
</details>

<details><summary>Palier 2 — technique</summary>

Utilise le **repeater** de ton proxy : capture la requête réelle, modifie-la là, renvoie-la, et compare
la réponse **et** l'état du compte. Teste une variable à la fois pour isoler ce qui a un effet.
</details>
