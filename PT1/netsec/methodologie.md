# NetSec — Méthodologie

## Étape 1 — Découverte d'hôtes

Qui est vivant sur le réseau autorisé ? Avant de scanner des ports, sache **quelles machines existent**.

- Balaye la plage autorisée.
- Attention : une machine qui ne répond pas au ping peut quand même avoir des ports ouverts.
- Note chaque hôte vivant avec son rôle supposé.

## Étape 2 — Balayage de ports & services

Pour chaque hôte :
- Quels **ports** sont ouverts ? (ne te limite pas aux plus connus — balaye large au moins une fois)
- Quel **service** et quelle **version** derrière chaque port ?
- Quel **OS** probable ?

> ⏳ Les scans complets sont longs : lance-les **en tâche de fond** et avance ailleurs pendant ce temps.

## Étape 3 — Énumération de services (le cœur)

C'est **80 % du travail**. Pour chaque service identifié, pose-toi :
- Quelle est sa **version** ? Est-elle connue comme vulnérable ?
- Expose-t-il de l'**info** sans authentification ? (bannières, partages, enregistrements, pages)
- Accepte-t-il des **identifiants par défaut / faibles** ?
- Y a-t-il une **application** par-dessus (CMS, panneau d'admin, interface de gestion) ?

Chaque service a sa propre méthode d'énumération. Prends-les **un par un**, méthodiquement.

## Étape 4 — Exploitation

Une fois une faiblesse identifiée :
- Comprends **ce que l'exploit fait** avant de le lancer (ne lance jamais un script en aveugle).
- Vise un **premier accès** (foothold), même modeste.
- Stabilise ton accès.

## Étape 5 — Post-exploitation & pivot

Depuis ton premier accès :
- Quelles **informations** récupérer ? (identifiants, config, notes, autres hôtes accessibles)
- Cet hôte peut-il **atteindre** des machines que toi tu ne vois pas depuis l'extérieur ?
- Si oui → **pivot** : utilise cet hôte comme relais pour continuer l'énumération plus loin.

## Étape 6 — Documentation

Pour le rapport : par hôte, liste services, versions, faiblesse, preuve d'accès, impact.

➡️ Bloqué ? Va voir les [`hints/`](./hints/).
