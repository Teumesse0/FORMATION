# 00 — Avant de commencer (cadre commun aux 3 volets)

Avant de lancer le moindre scan, pose le cadre. Un bon pentest commence par la tête, pas par l'outil.

## 1. Comprends le contexte

Tu interviens sur une **banque en ligne** et son **infrastructure interne**. Ce qui se vole dans une banque,
ce n'est pas qu'une base de données : c'est de **l'argent**, de la **confiance**, et un **accès au SI**.
Les failles les plus intéressantes sont souvent de la **logique métier** et de la **mauvaise configuration**,
pas seulement des CVE spectaculaires.

Pose-toi d'emblée :
- Qu'est-ce qu'un utilisateur / un service est **censé** pouvoir faire ?
- Qu'est-ce qu'il ne devrait **jamais** pouvoir faire ?
- Où sont les **actifs sensibles** (argent, identité, accès privilégié) ?

## 2. Délimite le périmètre (scope)

- Note précisément les **IP / URL** autorisées pour **chaque volet**.
- Ne déborde pas d'un volet sur l'autre sans intention : chaque pentest a sa cible.
- Identifie ce qui est **hors scope**.

## 3. Prépare ton poste

- **Proxy d'interception** (voir, rejouer, modifier les requêtes) → indispensable pour le volet web.
- Outils de **découverte réseau** et d'**énumération de services** → volet NetSec.
- Outils d'**énumération et de cartographie AD** → volet AD.
- Un **carnet de notes structuré** : une page par cible / fonctionnalité.

## 4. La posture mentale

- **Observe avant d'attaquer.** Comprends le fonctionnement normal d'abord.
- **Chaque entrée que tu contrôles** doit être validée par le serveur. Vérifie si elle l'est.
- **Ne fais jamais confiance au client / à la configuration par défaut.**
- **Énumère, énumère, énumère.** 80 % d'un pentest, c'est de la découverte patiente.

## 5. Pense « rapport » dès la première minute

Tu dois rendre **un rapport par volet**. Note **pendant**, pas après :
cible, action testée, résultat attendu vs obtenu, impact métier, preuve (capture).
C'est ce qui transforme « j'ai trouvé un truc » en **livrable professionnel**.

## 6. Travailler en parallèle (48 h)

L'énumération est longue mais passive : **lance une découverte sur un volet pendant que tu analyses un autre.**
Ne reste jamais à regarder une barre de progression.

➡️ Choisis ton volet : [`web/`](./web/) · [`netsec/`](./netsec/) · [`ad/`](./ad/)
