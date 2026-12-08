# Indices — Accès initial & énumération

> Ouvre un palier **seulement** si tu es vraiment bloqué.

## « Je n'ai aucun compte pour commencer »

<details><summary>Palier 1 — coup de pouce</summary>

« Aucun compte » ne veut pas dire « aucune information ». Certaines parties d'un domaine parlent même
à un inconnu. Et surtout : as-tu vraiment *rien* ? Les autres volets de l'engagement ont pu te donner
un identifiant ou un pied sur une machine du domaine.
</details>

<details><summary>Palier 2 — technique</summary>

Deux pistes : (1) l'énumération **non authentifiée** de ce que le domaine expose publiquement ; (2) la
**réutilisation** d'un identifiant trouvé ailleurs (volet NetSec/Web). Tiens un tableau central des creds
et teste-les contre le domaine.
</details>

<details><summary>Palier 3 — où regarder</summary>

Une liste d'utilisateurs est un trésor : elle permet de repérer les comptes faibles et sert de base aux
attaques Kerberos. Cherche d'abord à **construire cette liste**, puis à repérer une **convention de nommage**
(elle révèle souvent les comptes de service et les comptes à privilèges).
</details>
