# ADR-0001 — GitHub et monorepo

- **Statut** : Accepté
- **Date** : 2026-12-13

## Contexte
Le projet est public et sa crédibilité repose sur la transparence. Il sert aussi de portfolio. Paul connaît déjà GitLab CI.

## Options envisagées
1. **GitHub** — référence de l'open source, sécurité incluse sur les repos publics (CodeQL, Dependabot, secret scanning, push protection), minutes Actions gratuites sur repo public, fédération OIDC vers Azure bien documentée, intégration Claude Code.
2. **GitLab** — plateforme tout-en-un, auto-hébergeable, mais déjà connu de Paul et moins visible pour un projet public.
3. **Azure DevOps** — courant chez les grands comptes, mais peu adapté à l'open source public.

Structure : monorepo (site, pipeline, infra, données, docs) ou plusieurs repos.

## Décision
GitHub, dans une **organisation dédiée** `lucivote`, avec un **monorepo** `lucivote/lucivote`.

## Conséquences
- Une seule PR peut modifier données, code et infra de façon cohérente.
- Les workflows CI devront filtrer par chemin pour ne pas tout reconstruire à chaque changement.
- Les données pourront être sorties plus tard dans un repo séparé avec leur propre licence.
