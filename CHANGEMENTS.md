# Modifications apportées au code d'origine

Ce fichier liste les changements faits dans le code fourni, et la raison de chacun.

## Code applicatif

| Fichier | Modification | Pourquoi |
|---|---|---|
| `vote/app.py` | L'adresse de Redis est lue dans la variable `REDIS_HOST` (valeur par défaut `localhost`). `debug=True` est retiré. | Dans Docker, Redis est un autre conteneur, donc plus sur `localhost`. Le mode debug ne doit pas rester en production. |
| `vote/requirements.txt` | Versions fixées (`Flask==3.0.3`, `redis==5.0.8`) et ajout de `gunicorn==22.0.0`. | Build identique à chaque fois, et serveur adapté à la production. |
| `worker/Program.cs` | Les adresses de PostgreSQL et Redis, l'utilisateur, le mot de passe et le nom de la base sont lus dans `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` et `REDIS_HOST`. Tous les `localhost` sont remplacés. | Le worker doit trouver `db` et `redis` dans le réseau Docker. |
| `worker/Program.cs` | À chaque tour de boucle, écriture de la date dans `/tmp/worker-alive`. | Le worker n'a pas de port web : son healthcheck vérifie que ce fichier est récent. |
| `worker/Program.cs` | Les messages d'attente de la base affichent l'erreur (`Waiting for db: ...`). | Pour comprendre les problèmes de connexion dans les logs. |
| `result/server.js` | Connexion à PostgreSQL par variables d'environnement (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`). Transport Socket.IO limité à `websocket`. | Même raison que le worker. Avec plusieurs réplicas en Swarm, le mode « polling » casse les connexions. |
| `result/views/app.js` | `io.connect({transports: ["websocket"]})`. | Le navigateur doit utiliser le même transport que le serveur. |

## Fichiers ajoutés

| Fichier | Rôle |
|---|---|
| `vote/Dockerfile`, `worker/Dockerfile`, `result/Dockerfile` | Construction des 3 images |
| `vote/.dockerignore`, `worker/.dockerignore`, `result/.dockerignore` | Exclure du build les fichiers inutiles |
| `docker-compose.yml` | Lancement local de toute l'application |
| `docker-stack.yml` | Déploiement sur le cluster Swarm |
| `.env.example` | Modèle des variables de configuration |
| `README.md`, `SWARM.md`, `CHANGEMENTS.md` | Documentation |

## Fichiers modifiés ou supprimés

| Fichier | Modification | Pourquoi |
|---|---|---|
| `.gitignore` | Ajout de `.env` | Ne pas envoyer les mots de passe sur GitHub |
| `run/` (dossier) | Supprimé | Demandé par le sujet : Docker remplace ces scripts de lancement |
