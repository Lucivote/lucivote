# ADR-0002 — Licence AGPL-3.0 pour le code

- **Statut** : Accepté
- **Date** : 2026-12-13

## Contexte
La valeur de Lucivote repose sur sa neutralité vérifiable. Un tiers pourrait reprendre l'outil, modifier discrètement les pondérations et le mettre en ligne.

## Options envisagées
1. **MIT** — simple, mais n'impose rien à qui modifie et héberge l'outil.
2. **GPL-3.0** — impose la publication des modifications seulement en cas de distribution ; un site web servi aux visiteurs n'est pas « distribué ».
3. **AGPL-3.0** — étend l'obligation à l'usage via un réseau.

## Décision
AGPL-3.0 pour le code.

## Conséquences
- Toute version modifiée mise en ligne doit publier son code source.
- Les données (positions et sources) auront probablement une licence distincte (piste : CC BY-SA 4.0), à décider dans un ADR ultérieur.
