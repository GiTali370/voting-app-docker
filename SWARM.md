# Déploiement avec Docker Swarm

Ce document explique comment construire un cluster Swarm (1 manager + 2 workers), déployer l'application de vote dessus, et vérifier qu'elle reste disponible si un nœud disparaît.

## 1. Principe

Je n'ai qu'un seul PC. Pour simuler 3 machines, j'utilise 3 conteneurs `docker:dind` (Docker dans Docker). Chaque conteneur se comporte comme une machine qui a son propre Docker :

| Nœud | Rôle | Port vote | Port result |
|---|---|---|---|
| node1 | manager | 8080 | 8888 |
| node2 | worker | 8081 | 8889 |
| node3 | worker | 8083 | 8891 |

(Play With Docker, qui aurait pu servir, est arrêté depuis le 1er mars 2026.)

## 2. Prérequis

- Docker Desktop lancé.
- Un compte Docker Hub (le mien : `aniceckr`).
- Les 3 images publiées sur Docker Hub, en dépôts publics, car les nœuds les téléchargent eux-mêmes :
  - `aniceckr/voting-vote:1.0`
  - `aniceckr/voting-worker:1.0`
  - `aniceckr/voting-result:1.0`

Publication des images (depuis le dossier du projet, avec `.env` présent) :

```powershell
docker login
docker compose build
docker compose push
```

## 3. Créer les 3 nœuds

Toutes les commandes sont lancées dans PowerShell, sur mon PC.

```powershell
docker network create swarm-net

docker run -d --privileged --name node1 --hostname node1 --network swarm-net -e "DOCKER_TLS_CERTDIR=" -p 8080:8080 -p 8888:8888 docker:dind
docker run -d --privileged --name node2 --hostname node2 --network swarm-net -e "DOCKER_TLS_CERTDIR=" -p 8081:8080 -p 8889:8888 docker:dind
docker run -d --privileged --name node3 --hostname node3 --network swarm-net -e "DOCKER_TLS_CERTDIR=" -p 8083:8080 -p 8891:8888 docker:dind
```

Vérification (attendre quelques secondes que les 3 démarrent) :

```powershell
docker ps --filter "name=node"
```

## 4. Créer le cluster

Chaque commande qui concerne un nœud commence par `docker exec nodeX`, pour être exécutée dans ce nœud et non sur mon PC.

1. Récupérer l'adresse IP de node1 :

```powershell
$IP = docker exec node1 hostname -i
```

2. Initialiser le Swarm sur node1, qui devient le manager :

```powershell
docker exec node1 docker swarm init --advertise-addr $IP
```

3. Récupérer le jeton pour ajouter des workers :

```powershell
$TOKEN = docker exec node1 docker swarm join-token worker -q
```

4. Ajouter node2 et node3 :

```powershell
docker exec node2 docker swarm join --token $TOKEN "${IP}:2377"
docker exec node3 docker swarm join --token $TOKEN "${IP}:2377"
```

5. Vérifier le cluster :

```powershell
docker exec node1 docker node ls
```

Résultat attendu : 3 nœuds `Ready`, node1 avec le statut `Leader`.

## 5. Déployer l'application

Le fichier `docker-stack.yml` est la version de `docker-compose.yml` adaptée à Swarm :

- pas de `build` (Swarm utilise les images de Docker Hub) ;
- pas de `depends_on` ni de `restart` (ignorés par Swarm) ;
- une section `deploy` par service ;
- réseaux de type `overlay`.

Répartition des services :

| Service | Mode | Résultat |
|---|---|---|
| vote | `global` | 1 conteneur sur chaque nœud (3 au total) |
| result | `global` | 1 conteneur sur chaque nœud (3 au total) |
| worker | `replicated`, 1 réplica | 1 conteneur, placé par Swarm |
| redis | 1 réplica, sur le manager | 1 conteneur sur node1 |
| db | 1 réplica, sur le manager | 1 conteneur sur node1 |

Redis et PostgreSQL sont fixés sur le manager (`node.role == manager`) pour que leurs volumes de données restent toujours sur la même machine.

Commandes :

```powershell
docker cp docker-stack.yml node1:/docker-stack.yml
docker exec node1 docker stack deploy -c /docker-stack.yml vote-app
```

Suivre le démarrage (le premier lancement télécharge les images, il faut patienter) :

```powershell
docker exec node1 docker stack services vote-app
docker exec node1 docker stack ps vote-app
```

Résultat attendu quand tout est prêt :

```
vote    global      3/3
result  global      3/3
worker  replicated  1/1
redis   replicated  1/1
db      replicated  1/1
```

## 6. Utiliser l'application

- Vote : http://localhost:8080
- Résultats : http://localhost:8888

Grâce au routing mesh de Swarm, ces adresses fonctionnent même si le conteneur n'est pas sur le nœud qui reçoit la requête. Les autres nœuds répondent aussi : 8081 / 8889 (node2) et 8083 / 8891 (node3).

## 7. Test de panne : un nœud disparaît

Je simule la perte de node2 :

```powershell
docker exec node2 docker swarm leave
docker exec node1 docker node rm node2
docker exec node1 docker stack services vote-app
```

Ce que j'ai observé :

- `vote` et `result` passent à 2/2 : il ne reste que deux nœuds, donc deux conteneurs de chaque.
- `worker` revient à 1/1 : si le worker était sur node2, Swarm le recrée sur un autre nœud.
- Les deux sites restent accessibles sur http://localhost:8080 et http://localhost:8888, et sur les ports de node3 (8083 et 8891).
- Les votes continuent de s'afficher dans la page des résultats.

C'est le fonctionnement normal de Swarm : il compare en permanence l'état voulu (« un conteneur vote par nœud ») à l'état réel et corrige l'écart.

## 8. Tout arrêter et nettoyer

```powershell
docker exec node1 docker stack rm vote-app
docker rm -f node1 node2 node3
docker network rm swarm-net
```

## 9. Problèmes rencontrés

| Problème | Cause | Solution |
|---|---|---|
| `This node is not a swarm manager` | Commande lancée sur mon PC et non dans le nœud | Ajouter `docker exec node1` devant |
| Le worker restait `unhealthy` | `Program.cs` utilisait encore `localhost` | Utiliser `DB_HOST` et `REDIS_HOST`, puis reconstruire et republier l'image |
| `push access denied` | Image nommée avec un mauvais identifiant | Nommer les images `aniceckr/...` |
| Mon PC avait rejoint le Swarm | `docker swarm join` lancé sans `docker exec` | `docker swarm leave`, puis `docker node rm` depuis node1 |
