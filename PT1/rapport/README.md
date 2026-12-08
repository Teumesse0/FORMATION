# Volet transverse — Le rapport

L'engagement TryBankMe se **rend sous forme de rapport** (un par pentest). Trouver une faille ne vaut
rien si tu ne sais pas la **restituer**. Cette section t'apprend à transformer tes notes en livrable pro.

> 🎯 On apprend à **écrire**, pas à copier. Aucun constat de la cible n'est pré-rédigé ici : tu remplis
> le modèle avec **tes** découvertes.

## Fichiers

| Fichier | Rôle |
|---------|------|
| [`modele-rapport.md`](./modele-rapport.md) | Le squelette d'un rapport de pentest, à dupliquer et remplir |
| [`guide-constat.md`](./guide-constat.md) | Comment rédiger **un** constat qui tient la route |
| [`criticite.md`](./criticite.md) | Comment noter la criticité (impact × probabilité) |

## Les 3 règles d'or

1. **Un décideur doit comprendre le résumé sans être technique.** Le *résumé exécutif* parle risque et argent,
   pas payloads.
2. **Un technicien doit pouvoir reproduire chaque constat.** Étapes claires, preuves, pré-requis.
3. **Chaque constat finit par une recommandation actionnable.** « Corriger X en faisant Y. »

## Le réflexe à prendre

Rédige tes constats **pendant** le test, pas à la fin. À chaque faille trouvée, ouvre une fiche et remplis :
*quoi, où, comment reproduire, quel impact, quelle correction.* Le soir, tu assembles — tu ne réinventes rien.
