# PT1 — TryBankMe : engagement de pentest complet

Accompagnement pour l'évaluation **TryBankMe** : un test d'intrusion d'entreprise découpé en
**trois pentests distincts**, à mener en 48 h et à restituer sous forme de **rapport par volet**.

> 🎯 **Objectif de ce dossier :** te faire *raisonner comme un pentester*, pas te donner les réponses.
> Ici, **ni flag, ni identifiant, ni endpoint vulnérable nommé, ni payload prêt-à-coller, ni soluce pas-à-pas**.
> Rien que de la méthode, des questions, des checklists, et des **indices à paliers** à ouvrir seulement si tu bloques.

---

## 🧩 Les trois volets

L'environnement = une plateforme bancaire **customer-facing** posée sur une **infra interne** avec un **domaine Active Directory**. Trois angles d'attaque :

| Volet | Cible | Dossier |
|-------|-------|---------|
| **1. Web Application** | L'appli de banque en ligne (front client) | [`web/`](./web/) |
| **2. NetSec** | L'infrastructure réseau interne (machines, services) | [`netsec/`](./netsec/) |
| **3. AD** | Le domaine Active Directory | [`ad/`](./ad/) |

Tu peux commencer par **n'importe lequel** et switcher quand tu veux — exactement comme dans l'engagement réel. Les trois sont indépendants pour démarrer, mais une info trouvée dans l'un peut t'aider dans un autre : **garde des notes transverses.**

---

## 📜 Les règles du jeu des indices

Chaque volet a un dossier `hints/` à **révélation progressive** (blocs repliables). Discipline :

1. **Cherche d'abord seul**, le plus longtemps possible.
2. Vraiment coincé ? Ouvre **le palier 1** (une question / un coup de pouce).
3. Toujours bloqué ? Palier 2 (la *classe* de vuln + l'outil).
4. En dernier recours : palier 3 (la *zone* où chercher).

Il n'existe **aucun** palier « voici la réponse ». La validation finale, c'est la plateforme THM — pas nous.

---

## 🗺️ Par où commencer

| Étape | Fichier |
|-------|---------|
| Poser le cadre & le mindset | [`00-avant-de-commencer.md`](./00-avant-de-commencer.md) |
| Préparer son poste | [`outillage.md`](./outillage.md) |
| Attaquer un volet | [`web/`](./web/) · [`netsec/`](./netsec/) · [`ad/`](./ad/) |
| S'entraîner l'œil (exercices fictifs) | [`exercices/`](./exercices/) |
| Rédiger le livrable | [`rapport/`](./rapport/) |
| Débloquer une impasse | [`quand-je-bloque.md`](./quand-je-bloque.md) |
| 📖 Vocabulaire | [`glossaire.md`](./glossaire.md) |
| 🔗 Outils & lectures | [`ressources.md`](./ressources.md) |

## 🎓 Parcours suggéré

1. Lis [`00-avant-de-commencer.md`](./00-avant-de-commencer.md) et [`outillage.md`](./outillage.md).
2. Échauffe ton œil avec les [`exercices/`](./exercices/) (fictifs, sans lien avec la cible).
3. Attaque un volet ([`web/`](./web/), [`netsec/`](./netsec/) ou [`ad/`](./ad/)) : méthodo → checklist → indices si besoin.
4. Rédige tes constats **au fil de l'eau** avec le [`rapport/`](./rapport/).
5. Bloqué ? [`quand-je-bloque.md`](./quand-je-bloque.md) avant d'ouvrir un indice.

---

## ⚖️ Cadre légal

Supports destinés **uniquement** à un environnement d'entraînement autorisé (TryHackMe / lab).
N'applique **jamais** ces techniques sur un système sans mandat écrit explicite.
