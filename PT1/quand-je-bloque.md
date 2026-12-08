# Quand je bloque (anti-rabbit-hole)

Bloquer fait partie du métier. Ce qui distingue un bon pentester, c'est **comment** il réagit au blocage.

## Le piège n°1 : le rabbit hole

Un *rabbit hole* (terrier de lapin) = une piste sur laquelle tu t'acharnes alors qu'elle ne mène nulle part.
Signe que tu y es : **tu refais la même chose en espérant un résultat différent**, depuis trop longtemps.

## Le protocole en 6 temps

1. **Minute le blocage.** Fixe-toi une limite (ex. 30–45 min) sur une piste. Dépassé → tu changes.
2. **Reformule l'objectif.** « Qu'est-ce que je cherche, là, exactement ? » Souvent on s'est perdu en route.
3. **Reviens à l'énumération.** 9 blocages sur 10 viennent d'une **info manquante**, pas d'un exploit manquant.
   Qu'est-ce que je n'ai **pas encore** regardé ? Ai-je balayé **large** ? Lu **toutes** les réponses ?
4. **Change de volet.** Tu as 3 pentests. Bloqué sur l'AD ? Avance sur le Web. Une info d'un volet débloque souvent un autre.
5. **Ouvre un palier d'indice** — mais **un seul**, le plus faible, et **essaie** avant d'ouvrir le suivant.
6. **Explique ton blocage à voix haute** (ou par écrit). Formuler le problème en fait souvent apparaître la solution.

## Les questions qui débloquent

- *Ai-je vraiment compris ce que fait ce système / cette fonction normalement ?*
- *Quelle hypothèse est-ce que je tiens pour acquise sans l'avoir vérifiée ?*
- *Qu'est-ce que le système me renvoie que je n'ai pas lu attentivement ?*
- *Ai-je un point de comparaison (compte témoin, hôte témoin) pour isoler le comportement ?*
- *Est-ce que je m'acharne par ego sur une piste, ou parce qu'un indice concret la soutient ?*

## Ce qu'il ne faut PAS faire

- Lancer tous les outils « au cas où » sans lire leur sortie.
- Monter en bruit/agressivité (brute force massif) pour « forcer » — ça casse la cible et fausse le test.
- Chercher la réponse toute faite ailleurs : tu perds l'apprentissage, qui est **tout** l'enjeu de PT1.

> 🧭 Règle d'or : **l'énumération patiente bat l'exploit désespéré.** Quand tu es perdu, reviens chercher
> de l'information, pas de la force.
