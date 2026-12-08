# Exercices — Active Directory

Situations **fictives**. Réfléchis, écris ta réponse, puis ouvre la piste.

---

## Exercice 1 — Lire un graphe

Un outil de cartographie te montre ces relations (fictives) :

```
TOI (compte simple)  --(peut réinitialiser le mot de passe de)-->  compte "support"
compte "support"     --(membre de)-->  groupe "Assistance"
groupe "Assistance"  --(a un droit d'écriture sur)-->  groupe "Opérateurs privilégiés"
```

**Question :** as-tu un chemin ? Lequel, et quel est le risque de chaque étape ?

<details><summary>Piste de réflexion</summary>

Oui, tu as un **chemin en 3 sauts**. Lis-le comme une suite d'**abus** : (1) tu peux *devenir* « support »
(reset de son mot de passe), (2) « support » est dans un groupe qui (3) peut *modifier* un groupe privilégié.
Chaque flèche est une technique concrète à exécuter dans l'ordre. Le risque : chaque étape te rapproche
d'un objet à plus fort pouvoir. Note bien : **reset un mot de passe modifie le domaine** → à documenter et réverter.
</details>

<details><summary>Le réflexe à retenir</summary>

En AD, tu ne cherches pas « une faille » mais **un chemin**. Le graphe transforme « je n'ai aucun privilège »
en « j'ai une suite d'arêtes à abuser jusqu'au domaine ». Chaque arête = une technique nommée.
</details>

---

## Exercice 2 — « Mon compte ne sert à rien »

Tu as un compte de domaine basique, sans droit d'admin visible.

**Question :** que fais-tu avant de conclure qu'il est inutile ?

<details><summary>Piste de réflexion</summary>

« Pas d'admin » ≠ « aucun pouvoir ». Un compte anodin peut avoir un **droit précis sur un objet précis**,
invisible sans cartographie. Collecte les données du domaine et **laisse le graphe parler** : il révèle
des relations que personne ne voit à l'œil nu. Tant que tu n'as pas cartographié, tu ne sais pas ce que
vaut ton compte.
</details>

<details><summary>Le réflexe à retenir</summary>

Un compte vaut par ses **relations**, pas par son intitulé. Toujours cartographier avant de juger « inutile ».
</details>

---

## Exercice 3 — Obtenir un premier mot de passe

Tu as une liste d'utilisateurs mais aucun mot de passe.

**Question :** quelles familles de techniques te permettraient d'obtenir un élément crackable **hors ligne** ?

<details><summary>Piste de réflexion</summary>

Deux motifs à vérifier sur ta liste : des comptes dont la **pré-authentification** est désactivée, et des
**comptes de service** (repérables à un attribut de type « nom de service »). Dans les deux cas, Kerberos
peut te remettre un blob chiffré avec le secret du compte, que tu attaques **hors ligne**, sans bruit sur
le domaine. Énumère quels comptes rentrent dans chaque cas, puis crack hors ligne avec une bonne wordlist.
</details>

<details><summary>Le réflexe à retenir</summary>

Privilégie le crack **hors ligne** (discret, sans verrouillage). Évite le brute force en ligne agressif
contre un DC. La liste d'utilisateurs est le carburant de ces attaques.
</details>
