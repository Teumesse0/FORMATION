# Modèle de rapport de pentest

> Duplique ce modèle **par volet** (Web / NetSec / AD). Remplis les `<...>` avec **tes** résultats.
> Rien n'est pré-rempli : c'est à toi de produire le contenu.

---

# Rapport de test d'intrusion — `<Volet : Web / NetSec / AD>`

**Client :** TryBankMe (environnement d'entraînement)
**Testeur :** `<ton nom>`
**Dates :** `<début>` → `<fin>`
**Périmètre :** `<URL / IP(s) / domaine autorisés pour ce volet>`

---

## 1. Résumé exécutif
*(Pour un lecteur non technique. 10 lignes max.)*

- Contexte et objectif de la mission en 2 phrases.
- **Niveau de risque global :** `<Faible / Moyen / Élevé / Critique>`
- Les **3 points les plus importants** en langage métier (ce qu'un attaquant pourrait faire et ce que ça coûte).
- La recommandation prioritaire avant la mise en production.

## 2. Synthèse des constats
*(Tableau trié par criticité décroissante.)*

| # | Constat | Criticité | Statut |
|---|---------|-----------|--------|
| 1 | `<titre court>` | `<Critique/Élevé/Moyen/Faible/Info>` | À corriger |
| 2 | ... | ... | ... |

## 3. Méthodologie
- Approche suivie (boîte noire / grise…), outils, période.
- Limitations éventuelles (temps, périmètre, indisponibilités).

## 4. Constats détaillés
*(Une sous-section par constat — voir [`guide-constat.md`](./guide-constat.md).)*

### 4.1 `<Titre du constat>`
- **Criticité :** `<...>` *(justifier via [`criticite.md`](./criticite.md))*
- **Composant affecté :** `<où>`
- **Description :** `<ce qu'est la faille, en clair>`
- **Étapes de reproduction :**
  1. `<...>`
  2. `<...>`
- **Preuve :** `<capture / requête-réponse anonymisée>`
- **Impact métier :** `<ce qu'un attaquant obtient et la conséquence pour la banque>`
- **Recommandation :** `<correction concrète et vérifiable>`

*(répéter 4.2, 4.3, …)*

## 5. Annexes
- Détails techniques longs, listes, journaux.
- Rappel : **toute modification laissée sur la cible** (compte créé, droit ajouté…) et comment la réverter.

---

> 💡 Astuce de lisibilité : un bon rapport se **lit à deux vitesses** — le résumé pour les décideurs,
> les constats détaillés pour les équipes techniques. Soigne les deux.
