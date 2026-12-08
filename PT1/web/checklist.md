# Web — Checklist de chasse

À parcourir fonctionnalité par fonctionnalité. Coche ce que tu as **réellement testé** (pas juste lu).
Ce sont des **questions à te poser**, pas des vulnérabilités garanties présentes.

## Reconnaissance
- [ ] Technos / framework identifiés (en-têtes, cookies, erreurs)
- [ ] Contenu caché cherché (chemins, fichiers, sauvegardes, endpoints d'API)
- [ ] Surface accessible **sans authentification** recensée

## Authentification & session
- [ ] Politique de mot de passe (brute force possible ? verrouillage ?)
- [ ] Énumération d'utilisateurs via les messages d'erreur ?
- [ ] Reset de mot de passe : le jeton est-il prévisible / rejouable / lié au bon compte ?
- [ ] Le cookie/jeton de session : prévisible ? modifiable ? expire-t-il ?
- [ ] Puis-je accéder à une page « connecté » **sans** l'être ?

## Contrôle d'accès (le ★ d'une banque)
- [ ] **IDOR** : changer un identifiant d'objet (compte, transaction, document) donne-t-il accès à celui d'un autre ?
- [ ] **Vertical** : un utilisateur simple peut-il atteindre une fonction d'admin ?
- [ ] Les contrôles d'accès sont-ils vérifiés **côté serveur** à chaque requête, ou juste masqués côté UI ?

## Logique métier (le cœur)
- [ ] Puis-je envoyer un **montant négatif** / nul dans un virement ?
- [ ] Le **solde** est-il contrôlé côté serveur avant débit ?
- [ ] Puis-je **sauter une étape** d'un processus multi-étapes (ex. valider sans vérifier) ?
- [ ] Puis-je **rejouer** une requête d'opération déjà effectuée ?
- [ ] Puis-je **manipuler le destinataire** d'un virement après coup ?
- [ ] Des champs cachés / statuts (ex. `isValidated`, `role`, `amount`) sont-ils modifiables ?

## Concurrence
- [ ] **Race condition** : deux requêtes simultanées sur une opération d'argent produisent-elles une incohérence (double dépense) ?

## Injections & entrées
- [ ] Injection SQL / NoSQL sur les champs et paramètres
- [ ] XSS (stocké / réfléchi) — surtout là où un autre utilisateur (ex. un conseiller) verra ta donnée
- [ ] Injection de commande / template selon la techno
- [ ] Upload de fichier : type, extension, contenu validés côté serveur ?

## Divulgation d'informations
- [ ] Messages d'erreur trop bavards (stack trace, requête SQL, chemins)
- [ ] Données sensibles dans les réponses d'API non affichées par l'UI
- [ ] Fichiers de conf / sauvegarde / commentaires HTML laissés traîner

> 💡 Si une case te bloque, l'indice correspondant est dans [`hints/`](./hints/) — mais cherche d'abord.
