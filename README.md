![CI/CD](https://github.com/bosspridi/devops-projet/actions/workflows/ci-cd.yml/badge.svg)

# devops-projet

API de gestion de tâches (Node.js, Express) pour le projet DevOps en binôme.

Binôme : Jasmin et Sydney.

## Démarrer

Prérequis : Node.js 22 ou plus.

- `npm ci` : installe exactement les versions du package-lock.json
- `npm run lint` : vérifie le style du code
- `npm test` : lance les tests
- `npm run test:coverage` : lance les tests avec un seuil de 80 % de lignes couvertes
- `npm start` : démarre l'API sur http://localhost:3000

## Routes

| Route | Rôle | Réponses |
| --- | --- | --- |
| GET / | Message et version déployée | 200 |
| GET /health | État de l'application | 200 |
| GET /tasks | Liste des tâches (filtre optionnel ?done=true ou ?done=false) | 200 |
| POST /tasks | Crée une tâche à partir de title (et priority optionnelle) | 201, 400 |
| GET /tasks/:id | Lit une tâche | 200, 404 |
| PATCH /tasks/:id | Modifie done | 200, 400, 404 |
| DELETE /tasks/:id | Supprime une tâche | 204, 404 |
| GET /stats | Nombre de tâches : total, faites, à faire | 200 |

Les tâches sont gardées en mémoire : la liste repart à zéro à chaque redémarrage.

## Le pipeline CI/CD

Fichier : .github/workflows/ci-cd.yml

- Job ci : lint, tests avec seuil de couverture de 80 %, en parallèle sur Node 22 et Node 24. L'artefact app.zip est construit une seule fois (Node 24).
- Job deploy-staging : déploiement automatique sur le port 3001, puis test de fumée (santé, version, création et relecture d'une tâche).
- Job deploy-production : déploiement sur le port 3002 après approbation de l'autre membre du binôme (environnement protégé, Prevent self-review), puis test de fumée en lecture seule.
- Job release : création automatique d'une release GitHub v1.0.N après chaque mise en production réussie.
- Les déploiements s'exécutent sur un runner auto-hébergé, uniquement après une fusion dans main.

## Règles de collaboration

- Aucun push direct sur main : tout passe par une pull request liée à une issue (Closes #N).
- Chaque pull request est relue et approuvée par l'autre membre, et la CI doit être verte (ruleset de la branche main).
- La production ne change que par le pipeline, après approbation par l'autre membre.
- Dependabot surveille chaque semaine les dépendances npm et les actions GitHub.

## Retour arrière (rollback)

Le workflow Rollback production (onglet Actions, Run workflow) reconstruit une release existante à partir de son numéro (par exemple v1.0.12) et la remet en production, après approbation.