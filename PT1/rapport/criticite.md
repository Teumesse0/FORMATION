# Noter la criticité

La criticité n'est pas une impression. C'est un **raisonnement** que tu dois pouvoir défendre.

## La formule de base

> **Criticité ≈ Impact × Probabilité d'exploitation**

- **Impact** : qu'est-ce qui se passe si c'est exploité ? (vol de fonds > fuite de données > gêne mineure)
- **Probabilité** : quelle facilité / quels prérequis pour l'exploiter ? (anonyme à distance > compte requis > accès physique)

## Une échelle simple

| Niveau | Quand l'utiliser (banque) |
|--------|---------------------------|
| **Critique** | Vol de fonds, prise de contrôle totale, fuite massive de données clients, exploitable facilement. |
| **Élevé** | Accès aux données/opérations d'autres clients, contournement d'un contrôle majeur, compte requis mais simple. |
| **Moyen** | Impact réel mais limité, ou prérequis sérieux (position privilégiée, conditions particulières). |
| **Faible** | Impact mineur, difficilement exploitable seul. |
| **Info** | Pas de risque direct ; bonne pratique / durcissement (ex. bannière de version exposée). |

## Points d'attention propres à une banque

- **L'argent change tout.** Une faille qui permet de **déplacer ou créer de la valeur** monte vite en criticité.
- **Les données clients** (identité, finances) sont réglementées : leur fuite a un **impact de conformité**, pas que technique.
- **L'accès horizontal** (voir/agir sur le compte d'un autre) est presque toujours **au moins Élevé** dans ce contexte.

## Comment la justifier dans le rapport

Ne mets pas juste « Élevé ». Écris la **raison** en une phrase :
> « Élevé : exploitable par tout client authentifié, sans outil particulier, et permet d'agir sur les comptes d'autrui. »

## Référence pour aller plus loin
- Pour une notation standardisée, regarde le **CVSS** (score commun de l'industrie). Utile pour cadrer,
  mais **le contexte métier prime** : un même score technique n'a pas le même sens sur un blog et sur une banque.
