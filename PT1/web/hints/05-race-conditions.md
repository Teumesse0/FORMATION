# Indices — Race conditions

> La faille « de timing ». Ouvre un palier **seulement** si tu es vraiment bloqué.

## « Le solde est bien vérifié, je ne peux pas dépasser »

<details><summary>Palier 1 — coup de pouce</summary>

La vérification a lieu **à un instant t**. Mais que se passe-t-il si **deux opérations** arrivent
*exactement en même temps*, avant que la première n'ait fini de mettre à jour l'état ? Le contrôle
peut être juste… et quand même contournable.
</details>

<details><summary>Palier 2 — classe de vuln</summary>

C'est une **race condition** (TOCTOU : Time-Of-Check to Time-Of-Use). Entre le moment où le serveur
*vérifie* le solde et le moment où il *débite*, il y a une fenêtre. Si plusieurs requêtes identiques
franchissent le « check » avant le premier « use », tu peux dépenser plus d'une fois la même somme.
</details>

<details><summary>Palier 3 — où regarder</summary>

Cible une opération **qui déplace de l'argent** et qui dépend d'une vérification d'état (solde, quota,
usage unique d'un bon/coupon). Envoie **un lot de requêtes identiques en parallèle** (pas en séquence) et
observe si l'état final est incohérent. Ton proxy a des outils faits pour envoyer des requêtes groupées
quasi simultanément — c'est là qu'il faut regarder. Garde toujours un **second compte témoin** pour mesurer l'écart.
</details>

---

> ⚠️ Rappel : une race condition est **non déterministe**. Un essai qui échoue ne prouve pas l'absence de faille —
> répète, augmente le parallélisme, et compare l'état avant/après.
