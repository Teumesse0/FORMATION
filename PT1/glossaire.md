# Glossaire

Les concepts clés de PT1, expliqués **sans** référence à une cible précise. Comprendre le concept = savoir
le chercher partout.

## Général
- **Scope (périmètre)** — l'ensemble des systèmes qu'on est autorisé à tester. Rien en dehors.
- **Foothold (premier accès)** — le premier pied dans un système. Souvent modeste, c'est le point de départ.
- **Énumération** — la découverte patiente et méthodique de tout ce qu'une cible expose. 80 % du travail.
- **Pivot** — utiliser un hôte compromis comme relais pour atteindre un réseau qu'on ne voyait pas.
- **Impact** — la conséquence métier réelle d'une faille. Ce qui compte dans un rapport.

## Web
- **Logique métier (business logic)** — les règles implicites du métier (ex. « on ne vire pas plus que son solde »).
  Une faille de logique = l'appli accepte une action qui viole ces règles.
- **IDOR** — accéder à l'objet d'un autre utilisateur en changeant un identifiant qu'on contrôle, faute de
  contrôle de propriété côté serveur.
- **Contrôle d'accès horizontal / vertical** — horizontal : atteindre les données d'un pair ; vertical :
  atteindre des fonctions d'un niveau supérieur (admin).
- **Race condition (TOCTOU)** — exploiter l'écart de temps entre une **vérification** et une **utilisation** :
  plusieurs requêtes simultanées passent le contrôle avant sa mise à jour.
- **Proxy d'interception** — outil qui capture/modifie/rejoue les requêtes entre le navigateur et le serveur.

## NetSec
- **Découverte d'hôtes** — déterminer quelles machines sont vivantes.
- **Balayage de ports** — déterminer quels services écoutent sur une machine.
- **Bannière / fingerprint** — l'info qu'un service révèle sur lui-même (produit, version).
- **Escalade de privilèges locale** — passer d'un compte limité à un compte puissant sur une même machine.
- **Réutilisation d'identifiants** — un mot de passe valable à plusieurs endroits. Fléau classique.

## Active Directory
- **Domaine / Contrôleur de domaine (DC)** — l'annuaire central d'identités Windows ; le DC en est le cœur.
- **Compte de service / SPN** — un compte lié à un service ; cible d'attaques Kerberos spécifiques.
- **Pré-authentification Kerberos** — un contrôle qui, s'il est désactivé sur un compte, ouvre une attaque hors ligne.
- **Graphe d'attaque** — la représentation « qui peut agir sur qui » dans le domaine. L'outil décisif.
- **ACL / droit délégué** — un droit précis d'un principal sur un objet ; mal attribué, c'est un chemin d'escalade.
- **Extraction des secrets du domaine** — capacité réservée aux comptes très privilégiés de récupérer les
  secrets d'authentification ; équivaut au contrôle total.
