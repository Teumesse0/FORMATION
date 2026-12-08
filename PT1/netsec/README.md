# Volet 2 — NetSec Pentest

Cible : l'**infrastructure réseau interne** de TryBankMe (les machines et services qui soutiennent la plateforme).

> 🎯 On apprend à **découvrir, énumérer, et compromettre des services réseau**, puis à **pivoter**.
> Pas de réponses — méthode et indices à paliers.

## Fichiers

| Fichier | Rôle |
|---------|------|
| [`methodologie.md`](./methodologie.md) | Découverte → énumération → exploitation → pivot |
| [`checklist.md`](./checklist.md) | La checklist réseau |
| [`hints/`](./hints/) | Indices à paliers |

## L'idée directrice

Un réseau interne, c'est une suite de **portes**. Ton travail :
1. **Trouver toutes les portes** (hôtes vivants, ports ouverts).
2. **Savoir ce qu'il y a derrière chacune** (énumération de service, versions).
3. **Trouver la porte mal fermée** (service exposé, mauvaise config, creds par défaut, CMS vulnérable).
4. **Passer de l'autre côté** et recommencer depuis la nouvelle position (**pivot**).

La règle d'or : **énumérer bien avant d'exploiter**. La plupart des blocages viennent d'une énumération bâclée,
pas d'un exploit manquant.

## Indices disponibles

- [`hints/01-decouverte-reseau.md`](./hints/01-decouverte-reseau.md)
- [`hints/02-enumeration-services.md`](./hints/02-enumeration-services.md)
- [`hints/03-exploitation-service.md`](./hints/03-exploitation-service.md)
- [`hints/04-pivot-et-post-exploitation.md`](./hints/04-pivot-et-post-exploitation.md)
