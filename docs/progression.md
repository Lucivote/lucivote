# Progression

## Échelle

- **0** — jamais pratiqué
- **1** — notions, je comprends quand on m'explique
- **2** — je sais faire avec la documentation
- **3** — je sais faire seul et expliquer mes choix
- **4** — je sais concevoir, diagnostiquer une panne et former quelqu'un

Un niveau n'est validé que par une **preuve** : lien vers une PR, un ADR, un exercice ou un incident résolu.

## Matrice de compétences

| Domaine | Compétence | Niveau | Preuve | Dernière mise à jour |
|---|---|---|---|---|
| Git / GitHub | Organisation, rulesets, protection de branche | 2 | Ruleset `protect-main` (id 29428005) fait seul avec la doc | 2026-12-13 |
| Git / GitHub | Commits signés SSH | 1 | Config faite par Claude ; diagnostic et concepts vus en séance | 2026-12-13 |
| Réseau | DNS | ? | | |
| Réseau | TCP/IP, routage, NAT | ? | | |
| Réseau | HTTP, TLS, certificats | ? | | |
| Réseau | VNet, subnets, NSG, private endpoints | 0 | | |
| Linux | Processus, permissions, systemd | ? | | |
| Conteneurs | Docker, images, multi-stage | ? | | |
| Kubernetes | Pods, Jobs, CronJobs, Services | 0 | | |
| Kubernetes | RBAC, NetworkPolicy, Secrets | 0 | | |
| Kubernetes | Helm | 0 | | |
| Kubernetes | AKS, Workload Identity | 0 | | |
| Cloud Azure | IAM, identités managées, Key Vault | ? | | |
| IaC | Terraform, modules, state distant | ? | | |
| CI/CD | GitHub Actions, OIDC | 0 | | |
| CI/CD | GitLab CI | ? | Mission précédente | |
| Sécurité | Threat modeling (STRIDE) | ? | | |
| Sécurité | Scans (CodeQL, Trivy, Checkov), SBOM | 0 | | |
| Sécurité | RGPD appliqué à un produit | ? | | |
| Observabilité | Logs, métriques, traces, SLO | ? | | |
| Architecture | ADR, C4, analyse de compromis | ? | | |
| FinOps | Estimation et suivi des coûts Azure | ? | | |
| IA agentique | Conception d'agent, évaluations, garde-fous | ? | | |
| IA agentique | Sécurité des agents (injection de prompt) | 0 | | |

Les `?` sont à évaluer lors d'une première séance d'assessment.

## Journal des séances

### 2026-12-13 — Cadrage
- Abandon de NeuroPlan au profit de Lucivote : l'objectif est l'architecture, le DevSecOps, le cloud et l'IA, pas le code applicatif.
- Décisions : GitHub (organisation dédiée), monorepo, AGPL-3.0, site statique avec calcul côté client, Kubernetes local puis AKS pour le pipeline, validation des positions par PR.
- Réalisé : organisation `lucivote`, repo `lucivote`, licence AGPL-3.0 (fichier LICENSE initialement vide, recréé depuis le modèle), transfert du repo depuis le compte personnel vers l'organisation.
- En cours : ruleset `protect-main`, clés SSH d'authentification et de signature.
- Prochaine séance : arborescence du monorepo, puis méthodologie du questionnaire.

### 2026-12-13 — Signature SSH des commits
- Constat : les commits locaux étaient déjà signés ; le `N` de `git log %G?` venait de l'absence de `gpg.ssh.allowedSignersFile` (échec de *vérification*, pas de *signature*).
- Vu en mode mentor : signer ≠ vérifier ; authentification (qui pousse) ≠ signature (qui est l'auteur) ; niveaux de config Git et `--show-origin` ; `man` sous PowerShell = alias de `Get-Help` ; deux OpenSSH sur la machine (Git pour Windows et Windows), chacun avec son agent.
- Réalisé par Paul : service Windows `ssh-agent` en démarrage automatique, clé chargée dans l'agent. Ruleset `protect-main` déjà actif (suppression, force-push, PR obligatoire, signatures obligatoires).
- Réalisé par Claude (à la demande de Paul, faute de temps) : `core.sshCommand` et `gpg.ssh.program` vers l'OpenSSH de Windows, fichier `~/.ssh/allowed_signers` (namespace `git`), config globale.
- Vérifié : signature et push sans passphrase, `G` en local, « Verified » sur GitHub.
- Choix assumé : une seule clé ed25519 (avec passphrase) pour l'authentification et la signature. À reconsidérer si la clé doit aller sur une autre machine.
- Questions ouvertes : *rebase and merge* compatible avec les signatures obligatoires ? Paul est-il dans la bypass list du ruleset ?
- Prochaine séance : 2FA obligatoire dans l'organisation, arborescence du monorepo, puis méthodologie du questionnaire.
