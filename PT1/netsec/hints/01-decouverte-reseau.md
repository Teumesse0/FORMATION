# Indices — Découverte réseau

> Ouvre un palier **seulement** si tu es vraiment bloqué.

## « Je ne trouve pas toutes les machines »

<details><summary>Palier 1 — coup de pouce</summary>

Une machine silencieuse n'est pas une machine absente. Beaucoup de pentests ratent un hôte parce que
le ping n'a rien renvoyé et qu'on en a conclu « rien ici ». Ne te fie pas qu'au ping.
</details>

<details><summary>Palier 2 — technique</summary>

Balaye la plage avec des techniques qui ne dépendent pas de l'ICMP (découverte par ports courants).
Puis, pour les hôtes vivants, fais un balayage de ports **complet** au moins une fois : les services
intéressants sont souvent sur des ports inattendus.
</details>

<details><summary>Palier 3 — où regarder</summary>

Pense « rôles » : dans une infra d'entreprise tu trouves typiquement du web, du partage de fichiers,
un service de nom/annuaire, de l'accès distant. Si un rôle manque à ta carte, c'est peut-être un hôte
ou un port que tu n'as pas encore vu. Recoupe ce que **les services eux-mêmes** t'apprennent sur les autres
machines (un service de nom, par exemple, parle du reste du réseau).
</details>
