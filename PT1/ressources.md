# Ressources

Des pointeurs pour **apprendre la méthode** — pas des write-ups de la cible.

> 🚫 On ne liste ici **aucune** solution de TryBankMe. Si tu cherches « la réponse », tu es au mauvais endroit.

## Méthodologie & référentiels
- **OWASP Web Security Testing Guide (WSTG)** — la bible du test web, par catégorie de vuln.
- **OWASP Top 10** — les grandes familles de risques web, avec « Broken Access Control » en tête (pertinent pour une banque).
- **PTES (Penetration Testing Execution Standard)** — la structure d'un engagement de bout en bout.
- **MITRE ATT&CK** — le catalogue des techniques, utile pour nommer ce que tu fais dans le rapport.

## Par thème (concepts, pas soluces)
- **Logique métier** — chercher « business logic vulnerabilities » dans des supports d'apprentissage reconnus.
- **IDOR / contrôle d'accès** — supports sur « broken access control » et « insecure direct object reference ».
- **Race conditions** — lectures sur « TOCTOU » et les attaques de concurrence web.
- **Énumération réseau / de services** — guides par protocole (web, partages, annuaire, accès distant).
- **Active Directory** — supports sur l'énumération AD, les attaques Kerberos, et la cartographie par graphe.

## Catégories d'outils (à connaître, pas à lancer en aveugle)
- Proxy d'interception web.
- Scanner de ports / détection de services.
- Scripts d'énumération par service.
- Casseur de hash **hors ligne** + wordlists.
- Outil de collecte et de visualisation du graphe AD.

## Pour le rapport
- Voir les modèles de rapport de pentest (structure : résumé exécutif, méthodologie, constats classés par
  criticité, preuves, recommandations). Un constat = description + impact + reproduction + remédiation.

---

### Méthode de recherche recommandée
Quand tu bloques : identifie **la classe du problème** (ex. « contrôle d'accès »), lis la **théorie** de cette
classe sur une ressource générale, puis **reviens l'appliquer** à la cible toi-même. C'est comme ça qu'on
apprend — et c'est tout l'intérêt de PT1.
