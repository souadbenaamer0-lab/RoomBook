# RoomBook - Docker Compose

## Présentation

RoomBook est une API de consultation des salles,
conteneurisée avec Docker et Docker Compose.

## Technologies utilisées

- Python Flask
- Gunicorn
- PostgreSQL
- Redis
- Nginx
- Adminer
- Docker Compose

## Architecture

- Proxy Nginx : port 8000
- API Flask : port interne 5000
- PostgreSQL : stockage des salles
- Redis : compteur de visites
- Adminer : port 8080, profil outils
- Réseau frontend : Proxy et API
- Réseau backend : API, PostgreSQL et Redis

## Installation et démarrage

```powershell
git clone https://github.com/souadbenaamer0-lab/RoomBook.git
cd RoomBook
Copy-Item .env.example .env
```

Configurer les variables du fichier .env, puis lancer :

```powershell
docker compose up -d --build
```

## Accès à l'application

http://localhost:8000/salles

## Vérification de la santé de l'API

http://localhost:8000/sante

## Vérification des services

```powershell
docker compose ps
```

## Mise à l'échelle

```powershell
docker compose up -d --scale api=3
docker compose restart proxy
```

## Activation d'Adminer

```powershell
docker compose --profile outils up -d --scale api=3
```

Adminer est accessible sur :

http://localhost:8080

## Vérification des réseaux

```powershell
docker network ls
```

## Vérification des volumes

```powershell
docker volume ls
```

## Arrêt de l'application

```powershell
docker compose --profile outils down
```

## Sécurité

- Le fichier .env est exclu du dépôt Git.
- Les données sont conservées dans des volumes nommés.
- L'API, PostgreSQL et Redis ne sont pas directement exposés.
- Les services sont isolés dans deux réseaux.
- L'application utilise un utilisateur non root.
- Les services disposent de contrôles de santé.