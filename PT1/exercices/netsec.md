# Exercices — NetSec

Situations **fictives**. Réfléchis, écris ta réponse, puis ouvre la piste.

---

## Exercice 1 — Lire un scan

Scan (fictif) d'un hôte :

```
22/tcp   open  ssh      OpenSSH 8.x
80/tcp   open  http     Apache
8080/tcp open  http     (interface de gestion d'un logiciel X, version 1.2.3)
```

**Question :** par où commences-tu ? Pourquoi ?

<details><summary>Piste de réflexion</summary>

Trois portes, mais elles ne se valent pas. SSH bien à jour = peu probable sans identifiants. Le `80` est à
énumérer. Mais la ligne la plus parlante est le `8080` : une **interface de gestion** avec un **nom ET une
version précise**. Ton premier réflexe : cette version `1.2.3` a-t-elle une vulnérabilité publique connue ?
Et même sans CVE : une interface de gestion invite à tester les **identifiants par défaut**.
</details>

<details><summary>Le réflexe à retenir</summary>

Priorise par **surface + précision d'information**. Un service applicatif nommé et versionné est un meilleur
point de départ qu'un service d'infra durci. `produit + version` → recherche de vulnérabilité connue, systématiquement.
</details>

---

## Exercice 2 — « Rien sur cet hôte »

Tu as pingé une plage : un hôte ne répond pas. Tu allais le rayer.

**Question :** est-ce une bonne idée ?

<details><summary>Piste de réflexion</summary>

Non. Un hôte peut **bloquer l'ICMP** tout en ayant des ports ouverts. Conclure « mort » sur la foi du ping
est une erreur classique qui fait rater des machines entières. Teste-le autrement (découverte par ports),
et balaye **large** avant de conclure.
</details>

<details><summary>Le réflexe à retenir</summary>

« Ne répond pas au ping » ≠ « absent ». Toujours confirmer par une autre technique de découverte.
</details>

---

## Exercice 3 — J'ai un petit accès

Tu obtiens un accès limité sur une machine. Tu es tenté de foncer vers l'escalade de privilèges.

**Question :** quel est le tout premier réflexe, avant d'escalader ?

<details><summary>Piste de réflexion</summary>

**Récolter.** Avant d'élever tes droits, inventorie ce que cette machine contient : identifiants, fichiers
de configuration, notes, et surtout **ce que cette machine peut joindre que toi tu ne vois pas**. Un petit
accès est souvent moins utile pour *cette* machine que comme **tremplin** (creds réutilisables, pivot).
</details>

<details><summary>Le réflexe à retenir</summary>

Premier accès → **inventaire** avant escalade. Les identifiants trouvés ici ouvrent souvent la machine
suivante — et parfois le domaine (volet AD). Tiens un tableau central des creds.
</details>
