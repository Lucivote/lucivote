# ADR-0004 — Pipeline d'extraction par IA avec validation par Pull Request

- **Statut** : Accepté
- **Date** : 2026-12-13

## Contexte
Les programmes évoluent jusqu'au scrutin et certains ne sont pas encore publiés. Environ 20 candidats et 20 à 30 questions représentent plusieurs centaines de positions à sourcer. Une position mal attribuée ruinerait la crédibilité de l'outil. Les pages des candidats sont des contenus non fiables pour un agent IA (injection de prompt).

## Options envisagées
1. Saisie entièrement manuelle — fiable mais trop coûteuse en temps.
2. Extraction IA publiée automatiquement — rapide mais inacceptable sur un sujet aussi sensible.
3. **Extraction IA + validation humaine par PR**.

## Décision
Un job planifié collecte les programmes, détecte les changements, fait extraire les positions par un agent IA (sortie structurée validée par schéma, avec citation exacte, URL et date) et **ouvre une PR**. Paul relit et merge ; le merge déclenche le déploiement.

## Conséquences
- La revue de PR constitue la piste d'audit de chaque position publiée.
- Un jeu d'évaluation mesure la qualité de l'extraction et détecte les régressions.
- L'agent n'a accès à aucun outil dangereux ; son seul effet possible est de proposer un diff.
- Le temps de validation est le principal poste du projet : il doit être réparti chaque semaine.
