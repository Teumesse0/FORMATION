# Outillage — préparer son poste

Tu n'as pas besoin de 200 outils. Tu as besoin de **savoir quoi fait quoi** et de maîtriser une poignée
de basiques. Voici les **familles** d'outils par volet (on nomme les catégories, pas une recette magique).

> 🎯 Objectif : savoir **quel type d'outil** sortir pour **quel besoin**. Le choix exact t'appartient —
> l'important est de comprendre le rôle.

## Commun
- **Système de prise de notes** structuré (un fichier par cible/fonctionnalité). C'est ton outil le plus important.
- **Gestionnaire de captures** pour le rapport.
- **Un tableau central des identifiants** trouvés (« cred → où ça marche »). Il fait le lien entre les 3 volets.

## Volet Web
- **Proxy d'interception** — voir / modifier / rejouer les requêtes. Apprends surtout :
  - l'**historique** (pour cartographier),
  - le **repeater** (rejouer une requête modifiée, une variable à la fois),
  - l'envoi de **requêtes groupées / quasi simultanées** (pour les races).
- **Énumérateur de contenu web** — trouver chemins/fichiers non liés depuis l'UI.
- **Navigateur + outils de dev** — lire le JS, les cookies, les appels d'API.

## Volet NetSec
- **Scanner d'hôtes et de ports** — découverte + détection de services/versions. Pense à **balayer large**.
- **Scripts d'énumération par service** — un par protocole (web, partage, annuaire, accès distant…).
- **Casseur de hash hors ligne + wordlists** — pour les secrets récupérés.
- **Outil de pivot / tunneling** — pour relayer ton trafic via un hôte compromis vers un segment caché.

## Volet AD
- **Outils d'énumération de domaine** — utilisateurs, groupes, machines, services, politique.
- **Collecteur + visualiseur de graphe** — pour cartographier « qui peut agir sur qui ».
- **Boîte à outils d'attaque Kerberos / d'abus d'ACL** — pour transformer une arête du graphe en accès.
- **Casseur de hash hors ligne** — réutilisé ici aussi.

## Le piège de l'outil
Un outil ne **pense pas** à ta place. Avant de lancer quoi que ce soit :
- sache **ce que tu cherches**,
- sache **ce que l'outil va faire**,
- et **lis sa sortie** en entier. Une info ratée dans un rapport d'outil = des heures perdues ensuite.

> Voir aussi [`ressources.md`](./ressources.md) pour les catégories de lectures, et
> [`quand-je-bloque.md`](./quand-je-bloque.md) quand l'outil ne suffit pas.
