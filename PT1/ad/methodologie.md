# AD — Méthodologie

## Étape 0 — Atteindre le domaine

Le contrôleur de domaine n'est pas toujours **directement** joignable depuis ta position de départ.
Demande-toi : par **quelle machine** le domaine est-il accessible ? (indice transverse : le volet NetSec
t'a peut-être déjà donné un pied dans la place et des identifiants.)

## Étape 1 — Premier contexte

Pour commencer à énumérer un domaine, il te faut généralement **un point d'ancrage** :
- un compte, même sans privilège,
- ou un accès non authentifié qui fuite de l'information,
- ou une machine du domaine déjà compromise (volet NetSec).

## Étape 2 — Énumération

Avec le moindre accès, cartographie :
- les **utilisateurs** (et une convention de nommage éventuelle — elle en dit long sur l'organisation),
- les **groupes** (surtout les groupes privilégiés),
- les **machines** et leur rôle,
- les **services** rattachés à des comptes (ils ont une surface d'attaque propre),
- la **politique** (mots de passe, verrouillage).

## Étape 3 — Obtenir / consolider un compte

Selon ce que l'énumération révèle, il existe plusieurs familles de techniques pour **passer d'« aucun compte »
à « un compte utilisable »**, ou pour **transformer un compte faible en identifiants exploitables**.
Comprends laquelle s'applique **à ta situation** (voir [`hints/02-attaques-kerberos.md`](./hints/02-attaques-kerberos.md)).

## Étape 4 — Cartographier les relations (le graphe)

C'est l'étape qui fait gagner. Collecte les **droits et appartenances** du domaine et construis le **graphe**
« qui peut agir sur qui ». Cherche le **chemin** entre ton compte actuel et un objet à fort privilège.

## Étape 5 — Escalade

Suis le chemin : chaque arête du graphe est une **technique d'abus** (d'appartenance, de droit délégué,
de relation de confiance). Enchaîne-les jusqu'à obtenir le contrôle d'un objet qui te donne les clés du domaine.

## Étape 6 — Preuve & documentation

Pour le rapport : décris le **chemin complet** (compte de départ → objet final), chaque abus utilisé,
et **surtout** la ou les **mauvaises configurations** à corriger. En AD, le livrable de valeur, c'est
« voici la relation dangereuse à supprimer », pas juste « j'ai été admin ».

> ⚠️ Toute modification que tu fais dans le domaine (ajout à un groupe, création d'objet…) doit être
> **notée pour être révertie** en remédiation. Un pentester range derrière lui.

➡️ Bloqué ? Va voir les [`hints/`](./hints/).
