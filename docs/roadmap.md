# Roadmap Lucivote

Objectif : lancement public **mi-mars 2027**, environ un mois avant le premier tour (annoncé le 18 avril 2027, possible avance au 11 avril à vérifier).
Budget : ~8 h par semaine planifiées, soit ~110 h d'ici le lancement.

## Répartition du temps

| Poste | Heures | Mode |
|---|---|---|
| Fondamentaux (réseau, Linux, Kubernetes) | ~25 h | Mentor, labs |
| Infra, pipeline, AKS, DevSecOps | ~45 h | Mentor, Paul fait |
| Données : sourcer et valider les positions | ~30 h | IA pré-remplit, Paul valide, chaque semaine |
| Front et lancement | ~10 h | Délégué, Paul relit |

## Architecture cible v1 (résumé)

- **Site public** : statique (Angular), servi via CDN. Calcul de proximité dans le navigateur, aucune donnée stockée.
- **Données** : fichiers versionnés dans le repo (positions, citations, URL, dates).
- **Pipeline** : job planifié qui collecte les programmes, détecte les changements, extrait les positions avec un agent IA et **ouvre une PR** de validation. Le merge déclenche le déploiement.
- **Exécution du pipeline** : Kubernetes local (kind/k3d) en développement, puis **AKS** en production.
- **Infra** : Terraform (state distant), VNet/subnets/NSG, private endpoints vers Storage et Key Vault, egress filtré vers les seuls sites des candidats, Workload Identity.
- **CI/CD** : GitHub Actions, OIDC vers Azure, Helm pour le déploiement.

## Calendrier

### Phase 0 — Cadrage (mi-décembre → début janvier, rythme réduit pendant les fêtes)
- [x] Organisation GitHub `lucivote` et repo `lucivote`, licence AGPL-3.0
- [x] Ruleset de protection de `main`
- [ ] 2FA obligatoire dans l'organisation
- [x] Commits signés en SSH opérationnels
- [ ] Arborescence du monorepo
- [ ] Méthodologie du questionnaire : thèmes, format des questions, formule de proximité
- [ ] Diagramme C4 de contexte
- [ ] Terraform : backend de state distant, budget et alertes de coût Azure
- [ ] Authentification GitHub → Azure en OIDC
- [ ] CI minimale qui déploie un site « hello »
- *Fondamentaux* : DNS, TLS, HTTP

### Phase 1 — Pipeline d'extraction (janvier)
- [ ] Schéma de données des positions (avec citation, URL, date, statut)
- [ ] Agent d'extraction + jeu d'évaluation de la qualité
- [ ] Collecte quotidienne et détection des changements
- [ ] Pipeline sur Kubernetes local : CronJob, Jobs par candidat, Secrets, RBAC, chart Helm
- [ ] Début de la validation des données (chaque semaine à partir d'ici)
- *Fondamentaux* : architecture Kubernetes, réseau Linux, réseau des pods

### Phase 2 — Cloud et sécurité (février)
- [ ] AKS en Terraform : VNet, subnets, NSG, private endpoints, contrôle de l'egress
- [ ] NetworkPolicy d'egress (liste blanche des sites des candidats)
- [ ] Workload Identity vers Key Vault
- [ ] Scans : Trivy, Checkov, CodeQL, SBOM
- [ ] Threat model STRIDE (accent : injection de prompt)
- [ ] ADR FinOps : coût du cluster, dimensionnement, arrêt hors traitement
- [ ] Front généré et relu
- *Fondamentaux* : sécurité réseau, IAM Azure

### Phase 3 — Lancement (1er → 15 mars)
- [ ] Fin de la validation des données
- [ ] Relecture de la neutralité par des testeurs de sensibilités différentes
- [ ] Test de charge du site
- [ ] Nom de domaine, DNS, TLS, en-têtes de sécurité
- [ ] Lancement public

### Phase 4 — Après le lancement (avril → juin)
- [ ] GitOps avec ArgoCD
- [ ] Observabilité : Prometheus, Grafana, SLO
- [ ] Résilience, sauvegardes, plan de reprise
- [ ] Contenus pédagogiques (schémas, rappels sur la dette, historique des politiques…)
- [ ] Généralisation multi-élections
- [ ] Préparation CKA / CKAD
