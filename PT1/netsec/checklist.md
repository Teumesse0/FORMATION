# NetSec — Checklist

Questions à te poser, pas vulnérabilités garanties.

## Découverte
- [ ] Toute la plage autorisée balayée pour les hôtes vivants
- [ ] Hôtes qui ne pinguent pas quand même testés sur quelques ports
- [ ] Rôle supposé de chaque hôte noté

## Balayage
- [ ] Balayage **large** des ports fait au moins une fois par hôte (pas seulement top-ports)
- [ ] Version + service détectés sur chaque port ouvert
- [ ] OS probable identifié

## Énumération par service
- [ ] **Web** : techno, chemins cachés, CMS, panneau d'admin, version du CMS
- [ ] **Partages de fichiers** : accès anonyme ? contenu lisible ?
- [ ] **Services d'annuaire / de nom** : que révèlent-ils sans auth ?
- [ ] **Accès distant** (shell, bureau distant) : creds par défaut/faibles ? version vulnérable ?
- [ ] **Bases de données** exposées : accès non authentifié ?
- [ ] Pour chaque version relevée : existe-t-il une vulnérabilité publique connue ?

## Exploitation
- [ ] J'ai **compris** l'exploit avant de le lancer
- [ ] Premier accès obtenu et **stabilisé**
- [ ] Contexte de l'accès noté (quel utilisateur / quels droits ?)

## Post-exploitation & pivot
- [ ] Identifiants / fichiers de conf / notes récupérés sur l'hôte
- [ ] Autres hôtes **atteignables depuis cette position** mais pas depuis l'extérieur recensés
- [ ] Relais / pivot mis en place si besoin
- [ ] Réutilisation d'identifiants testée sur les autres hôtes

> 💡 Chaque ligne bloquante a son indice dans [`hints/`](./hints/).
