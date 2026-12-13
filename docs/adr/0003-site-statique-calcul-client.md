# ADR-0003 — Site statique et calcul de proximité côté client

- **Statut** : Accepté
- **Date** : 2026-12-13

## Contexte
Les réponses au questionnaire révèlent des opinions politiques, qui sont des données sensibles au sens de l'article 9 du RGPD. En 2022, l'application Elyze a été contrôlée par la CNIL pour sa collecte de données. Publier des statistiques sur les répondants pourrait par ailleurs relever de la loi sur les sondages électoraux. Le trafic attendu est très irrégulier (pics lors des débats).

## Options envisagées
1. **Backend applicatif** qui reçoit les réponses et calcule le résultat — permet des statistiques, mais impose une base légale, de la sécurité et un coût de scalabilité.
2. **Site statique**, données publiques téléchargées par le navigateur, calcul local — aucune réponse ne quitte l'appareil.

## Décision
Site statique servi via CDN, calcul de proximité entièrement dans le navigateur. Aucun compte, aucun stockage des réponses, aucune statistique sur les répondants.

## Conséquences
- Surface d'attaque minimale, coût faible, montée en charge assurée par le CDN.
- Pas d'analyse des usages au-delà d'une mesure d'audience anonyme et sans cookie (à décider).
- Le monitoring porte sur la disponibilité et la **qualité des données**, pas sur les utilisateurs.
- L'infrastructure « intéressante » se concentre sur le pipeline de collecte et d'extraction.
