# AD — Checklist

Questions à te poser, pas vulnérabilités garanties.

## Accès au domaine
- [ ] Par quelle machine le DC est-il joignable ? (pivot nécessaire ?)
- [ ] Identifiants récupérés dans les autres volets testés contre le domaine

## Premier contexte
- [ ] Un point d'ancrage obtenu (compte / fuite non-auth / machine du domaine)
- [ ] Contexte et droits de ce point d'ancrage compris

## Énumération
- [ ] Liste des utilisateurs récupérée (convention de nommage repérée ?)
- [ ] Groupes privilégiés identifiés
- [ ] Machines et leurs rôles cartographiés
- [ ] Comptes rattachés à des services identifiés
- [ ] Politique de mot de passe / verrouillage connue

## Obtenir un compte
- [ ] Comptes demandant un pré-auth faible / absent examinés
- [ ] Comptes de service (avec SPN) examinés
- [ ] Réutilisation d'identifiants testée
- [ ] Mots de passe récupérés passés au crack **hors ligne** (jamais de brute en ligne agressif sur un DC)

## Graphe & relations
- [ ] Données du domaine collectées et importées dans un outil de graphe
- [ ] Chemins depuis mon compte vers les objets privilégiés identifiés
- [ ] Droits délégués / ACL anormaux repérés

## Escalade
- [ ] Chaque arête du chemin comprise comme une **technique d'abus** précise
- [ ] Chemin suivi jusqu'au contrôle du domaine
- [ ] **Toutes mes modifications notées** pour remédiation

> 💡 Chaque ligne bloquante a son indice dans [`hints/`](./hints/).
