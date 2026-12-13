# ADR-0005 — Pipeline sur Kubernetes : local puis AKS

- **Statut** : Accepté
- **Date** : 2026-12-13

## Contexte
Monter en compétence sur Kubernetes est un objectif explicite. Le site public n'en a pas besoin, mais le pipeline (jobs planifiés, workers par candidat, secrets, contrôle de l'egress) est une charge Kubernetes légitime. Le lancement est fixé à mi-mars avec ~8 h par semaine.

## Options envisagées
1. **Azure Container Apps Jobs** — simple et économique, mais n'apprend pas Kubernetes directement.
2. **AKS dès le départ** — apprentissage maximal, mais risque élevé sur la date.
3. **Kubernetes local (kind/k3d) en janvier, puis AKS en février** avec le même chart Helm.

## Décision
Option 3. Le site public reste statique, hors du cluster. ArgoCD et l'observabilité complète viennent après le lancement.

## Conséquences
- Un cluster qui tourne pour un job quotidien coûte cher par rapport à l'usage : dimensionnement, arrêt hors traitement et coût mensuel à documenter dans un ADR FinOps.
- Si février dérape, repli possible sur Container Apps Jobs pour tenir la date (à acter par un nouvel ADR).
