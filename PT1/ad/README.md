# Volet 3 — Active Directory Pentest

Cible : le **domaine Active Directory** de TryBankMe (configuration & accès privilégiés).

> 🎯 On apprend la **démarche d'attaque AD** : énumérer, obtenir un premier compte, cartographier les
> relations, puis **escalader jusqu'au contrôle du domaine**. Pas de réponses — méthode et indices à paliers.

## Fichiers

| Fichier | Rôle |
|---------|------|
| [`methodologie.md`](./methodologie.md) | Énumération → foothold → cartographie → escalade |
| [`checklist.md`](./checklist.md) | La checklist AD |
| [`hints/`](./hints/) | Indices à paliers |

## L'idée directrice

Un domaine AD se compromet rarement par un exploit « 0day ». Il se compromet par **accumulation** :
un compte faible → des droits mal attribués → une relation de confiance → le contrôleur de domaine.

La boucle mentale de l'attaquant AD :
1. **Qui suis-je ?** (quel contexte, quels droits)
2. **Qui existe ?** (utilisateurs, groupes, machines, services)
3. **Qui peut faire quoi à qui ?** (droits, ACL, appartenances) → c'est le **graphe**
4. **Quel est le chemin le plus court vers le contrôle du domaine ?**

La donnée reine, ici, c'est la **relation** : pas « quelle faille » mais « **qui a du pouvoir sur qui** ».

## Indices disponibles

- [`hints/01-acces-initial-et-enumeration.md`](./hints/01-acces-initial-et-enumeration.md)
- [`hints/02-attaques-kerberos.md`](./hints/02-attaques-kerberos.md)
- [`hints/03-cartographie-et-abus-acl.md`](./hints/03-cartographie-et-abus-acl.md)
- [`hints/04-escalade-domaine.md`](./hints/04-escalade-domaine.md)
