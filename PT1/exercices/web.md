# Exercices — Web

Situations **fictives**. Réfléchis, écris ta réponse, puis ouvre la piste.

---

## Exercice 1 — Lire une requête

Tu interceptes cette requête (fictive) quand un utilisateur consulte son compte :

```http
GET /api/accounts/1042/balance HTTP/1.1
Host: banque.example
Cookie: session=...
```

**Question :** quelles hypothèses te viennent ? Que testerais-tu en premier, et comment prouverais-tu un problème ?

<details><summary>Piste de réflexion</summary>

Un identifiant d'objet (`1042`) voyage dans l'URL et **tu le contrôles**. La vraie question n'est pas
« puis-je le changer ? » (évidemment) mais « **le serveur vérifie-t-il que ce compte est le mien ?** ».
Pour le prouver proprement, il te faut un **point de comparaison** : un second compte à toi, dont tu
connais l'identifiant. Pense à l'oracle qui te dira « oui, j'accède à ce qui n'est pas à moi ». Ne conclus
rien sans l'avoir **testé** dans un lab.
</details>

<details><summary>Le réflexe à retenir</summary>

Tout identifiant d'objet contrôlé par le client = **candidat IDOR**. Toujours tester avec un **compte témoin**
pour prouver l'accès horizontal, lecture **et** action.
</details>

---

## Exercice 2 — Le champ « en lecture seule »

Un formulaire de virement affiche le montant maximum autorisé grisé par du JavaScript. La requête envoyée est :

```http
POST /api/transfer HTTP/1.1
...
{ "from": 1042, "to": 88, "amount": 50, "max": 50 }
```

**Question :** qu'est-ce qui attire ton attention ? Que tenterais-tu ?

<details><summary>Piste de réflexion</summary>

Deux choses. D'abord, un champ `max` dans la **requête** : pourquoi le client enverrait-il sa propre
limite ? Si le serveur s'y fie, c'est le client qui fixe la règle. Ensuite, le grisage JS n'empêche rien
**après** le navigateur. Demande-toi : que vérifie réellement le serveur — le montant ? le solde ? la cohérence
`amount` vs `max` ? Teste chaque variable **une à une** dans le repeater, et observe l'effet réel sur les soldes.
</details>

<details><summary>Le réflexe à retenir</summary>

Un contrôle côté client n'est **pas** un contrôle. Tout ce qui ressemble à une **règle envoyée par le client**
(limite, prix, statut, rôle) doit être testé : le serveur la rejoue-t-il ou l'accepte-t-il ?
</details>

---

## Exercice 3 — Le timing

Un bon d'achat à usage unique crédite 10 € sur un compte. Tu te demandes s'il est vraiment « usage unique ».

**Question :** le serveur vérifie bien « déjà utilisé ? » avant de créditer. Comment pourrais-tu quand même
le contourner, conceptuellement ?

<details><summary>Piste de réflexion</summary>

« Vérifie avant de créditer » suppose que les requêtes arrivent **l'une après l'autre**. Et si plusieurs
arrivaient **au même instant**, avant que la première n'ait eu le temps de marquer le bon comme utilisé ?
C'est une **race condition** (TOCTOU). Conceptuellement : envoyer un **lot de requêtes identiques en parallèle**
et mesurer l'écart avec un compte témoin. Non déterministe → on répète.
</details>

<details><summary>Le réflexe à retenir</summary>

Dès qu'une opération dépend d'un état « vérifié puis modifié » (solde, quota, usage unique), pense **concurrence**.
La bonne question : « que se passe-t-il si deux requêtes passent le check avant le premier use ? »
</details>
