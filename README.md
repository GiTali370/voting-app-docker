# Application de vote distribuée avec Docker

Application de vote composée de plusieurs modules, conteneurisée avec Docker, lancée avec Docker Compose et déployée en cluster avec Docker Swarm.

## Architecture

| Module | Technologie | Rôle | Port |
|---|---|---|---|
| `vote` | Python / Flask | Page où l'on vote | 8080 |
| `worker` | .NET 7 | Lit les votes dans Redis et les écrit dans PostgreSQL | aucun |
| `result` | Node.js 18 | Page qui affiche les résultats en direct | 8888 |
| `redis` | Redis 7 | File d'attente des votes | interne |
| `db` | PostgreSQL 16 | Stockage des votes | interne |

Trajet d'un vote : `vote` → `redis` → `worker` → `db` → `result`.

## Prérequis

- Docker Desktop installé et lancé.
- Un terminal (PowerShell sous Windows).

## Lancer le projet avec Docker Compose

1. Se placer dans le dossier du projet.

2. Créer le fichier de configuration à partir du modèle :

```powershell
Copy-Item .env.example .env
```

Le fichier `.env` contient l'utilisateur, le mot de passe et le nom de la base PostgreSQL. Il n'est pas versionné (il est dans `.gitignore`). On peut garder les valeurs par défaut.

3. Construire les images et démarrer :

```powershell
docker compose up --build -d
```

4. Vérifier que tout est démarré (colonne STATUS, les services doivent passer en `healthy`) :

```powershell
docker compose ps
```

5. Utiliser l'application :
   - Voter : http://localhost:8080
   - Résultats : http://localhost:8888

6. Arrêter :

```powershell
docker compose down
```

Pour supprimer aussi les données (volumes) : `docker compose down -v`.

## Choix techniques

- **Dockerfiles** : images de base avec version fixée (`python:3.11-slim`, `node:18-alpine`, `dotnet 7.0`), dépendances copiées avant le code (le cache Docker évite de tout réinstaller), utilisateur non-root, `.dockerignore` dans chaque module, build en deux étapes pour le worker.
- **Serveur du vote** : `gunicorn` à la place du serveur de développement de Flask.
- **Compose** :
  - 3 réseaux : `front-net` (accès depuis l'extérieur), `redis-net` et `db-net` (internes, non accessibles depuis l'extérieur) ;
  - 2 volumes : `redis-data` et `db-data` ;
  - un healthcheck par service, et `depends_on` avec `condition: service_healthy`, pour que chaque service attende que celui dont il dépend soit prêt ;
  - `restart: unless-stopped`.
- **Configuration** : les adresses et mots de passe passent par des variables d'environnement, avec le fichier `.env`.

## Docker Swarm

Le déploiement en cluster (1 manager, 2 workers) est décrit dans [SWARM.md](SWARM.md). Il utilise le fichier `docker-stack.yml`.

## Liste des modifications du code

Voir [CHANGEMENTS.md](CHANGEMENTS.md).

## Structure du projet

```
.
├── vote/                  # Dockerfile, .dockerignore, app.py, requirements.txt
├── worker/                # Dockerfile, .dockerignore, Program.cs
├── result/                # Dockerfile, .dockerignore, server.js
├── docker-compose.yml     # lancement local
├── docker-stack.yml       # déploiement Swarm
├── .env.example           # modèle de configuration
├── README.md
├── SWARM.md
└── CHANGEMENTS.md
```
