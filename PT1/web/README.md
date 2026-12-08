# Volet 1 — Web Application Pentest

Cible : l'**application de banque en ligne** (front customer-facing).

> 🎯 Ici on apprend à *chasser* les failles web d'une banque. Pas de réponses, que des méthodes et des indices à paliers.

## Fichiers

| Fichier | Rôle |
|---------|------|
| [`methodologie.md`](./methodologie.md) | La démarche : recon → cartographie → test par classe de vuln |
| [`checklist.md`](./checklist.md) | La checklist de chasse, à cocher au fil de l'eau |
| [`hints/`](./hints/) | Les indices à paliers, par thème |

## L'idée directrice

Une appli bancaire se casse rarement avec une seule injection magique. Elle se casse parce qu'elle
**fait confiance au client** et qu'elle **oublie de vérifier les règles métier côté serveur**.

Les 3 grandes familles à garder en tête :
1. **Accès horizontal/vertical** — puis-je voir/agir sur ce qui n'est pas à moi ? (→ IDOR, contrôle d'accès)
2. **Logique métier** — puis-je faire une opération interdite mais techniquement acceptée ? (montant négatif, dépassement de solde…)
3. **Concurrence** — puis-je exploiter le *timing* ? (race condition sur un virement)

## Indices disponibles

- [`hints/01-recon-et-cartographie.md`](./hints/01-recon-et-cartographie.md)
- [`hints/02-authentification-et-session.md`](./hints/02-authentification-et-session.md)
- [`hints/03-logique-metier-transferts.md`](./hints/03-logique-metier-transferts.md)
- [`hints/04-idor-acces-aux-comptes.md`](./hints/04-idor-acces-aux-comptes.md)
- [`hints/05-race-conditions.md`](./hints/05-race-conditions.md)
