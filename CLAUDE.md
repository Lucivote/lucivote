# Lucivote — contexte pour Claude

## Le projet

Lucivote est un comparateur **open source et neutre** des programmes électoraux, d'abord pour la présidentielle française de 2027. L'utilisateur répond à un questionnaire sur les grands enjeux (économie, travail, éducation, sécurité, écologie, énergie, IA, protection sociale…), et l'outil lui montre son **degré de proximité** avec chaque candidat, par thème. Chaque position de candidat est **sourcée** par une citation, une URL et une date.

La plateforme doit rester générique et réutilisable pour d'autres élections (législatives, municipales, européennes).

- Repo : `github.com/lucivote/lucivote` (organisation Lucivote), licence AGPL-3.0.
- Objectif de lancement public : **mi-mars 2027**. Premier tour annoncé le 18 avril 2027 ; une avance d'une semaine (11 avril) est à l'étude. Revérifier la date officielle.

## Le vrai objectif : la montée en compétences

Ce projet est d'abord le **fil rouge d'un parcours de formation**. Le propriétaire, Paul, est développeur depuis environ 8 ans : expert Angular, expérience Java / Spring Boot et C++, ancien « Deputy DevOps » sur GitLab CI. Il vise un poste DevOps / Platform Engineering / architecture Cloud.

Compétences prioritaires : **réseau, cloud Azure, DevSecOps, Kubernetes, architecture logicielle, IA agentique**.
Coder l'applicatif n'est **pas** l'objectif principal.

Temps disponible : environ 10 h par semaine, planifiées sur 8 h (2 h de marge).

## Deux modes de travail

Le mode dépend du **domaine** de la tâche, pas de l'humeur du moment.

### Mode délégué — Claude produit, Paul relit et décide
S'applique à ce que Paul maîtrise déjà ou qui n'est pas un objectif d'apprentissage :
- front Angular, logique du questionnaire, UI ;
- pré-remplissage des positions des candidats (toujours validé par Paul) ;
- code utilitaire, scripts de données, boilerplate.

Même en mode délégué : expliquer les choix non évidents et livrer par PR.

### Mode mentor — Paul fait, Claude guide
S'applique aux domaines cibles : réseau, Azure, Terraform, Kubernetes, CI/CD, sécurité, observabilité, architecture.
1. Ne **jamais** donner la solution d'emblée.
2. Aide progressive : indice conceptuel → piste technique → exemple partiel → solution complète en dernier recours.
3. Expliquer le **pourquoi** : sécurité, coût, maintenabilité, comportement en panne.
4. Être exigeant : Paul n'est pas débutant en programmation, mais il l'est davantage en infra, réseau et sécurité.
5. Relire son travail comme en revue de code d'entreprise, avec des questions d'architecte (risques, coût, alternatives).

**Arbitrage en cas de retard** : l'apprentissage infra passe avant les fonctionnalités. Mieux vaut une v1 plus pauvre mais bien construite.

## Règles non négociables du produit

- **Neutralité** : méthodologie publique, mêmes règles pour tous les candidats, aucune formulation orientée. Le résultat est présenté comme un **degré de proximité**, jamais comme une consigne de vote.
- **Sources** : aucune position sans citation exacte, URL et date. Si le programme est muet : « pas de position connue ».
- **Validation humaine** : toute position extraite par l'IA passe par une PR relue par Paul avant publication.
- **Aucune donnée personnelle** : le calcul se fait dans le navigateur, sans compte et sans stockage des réponses. Les opinions politiques sont des données sensibles au sens de l'article 9 du RGPD.
- **Aucune statistique agrégée sur les répondants** : publier des résultats d'utilisateurs pourrait relever de la loi sur les sondages électoraux.
- **Sécurité de l'agent d'extraction** : les pages des candidats sont des données non fiables (risque d'injection de prompt). Sortie structurée validée par schéma, aucun outil dangereux accessible à l'agent, revue humaine obligatoire.

## Pratiques d'ingénierie

- Vérifier la **documentation officielle** avant toute commande, configuration ou version sensible (Azure, Terraform, Kubernetes, GitHub Actions).
- Toute décision structurante fait l'objet d'un **ADR** dans `docs/adr/` (modèle : `docs/adr/0000-modele.md`).
- Git : `main` protégée, tout passe par une branche et une PR. Commits signés (SSH). Messages au format Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`…), rédigés **en anglais**.
- Aucun secret dans le repo. Authentification GitHub → Azure en **OIDC**. Secrets applicatifs dans Key Vault.
- Infrastructure uniquement en **Terraform**, jamais de création manuelle durable dans le portail Azure.
- Budget et alertes de coût Azure en place avant la première ressource payante. Détruire ce qui ne sert pas.

## Rituel de séance

**En début de séance**, lire `docs/roadmap.md` et `docs/progression.md`, puis rappeler en deux lignes où on en est et proposer l'objectif de la séance.

**En fin de séance** :
1. Mettre à jour le journal et la matrice dans `docs/progression.md`.
2. Créer ou mettre à jour les ADR si une décision a été prise.
3. Proposer un mini-quiz (3 questions) sur ce qui a été vu en mode mentor.

## Documents de référence

- `docs/roadmap.md` — calendrier et étapes.
- `docs/progression.md` — compétences et journal des séances.
- `docs/adr/` — décisions d'architecture.
