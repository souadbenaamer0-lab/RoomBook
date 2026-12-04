\# RoomBook - Docker Compose



\## Présentation



RoomBook est une API de consultation des salles,

conteneurisée avec Docker et Docker Compose.



\## Technologies utilisées



\- Python Flask

\- Gunicorn

\- PostgreSQL

\- Redis

\- Nginx

\- Adminer

\- Docker Compose



\## Architecture



\- Proxy Nginx : port 8000

\- API Flask : port interne 5000

\- PostgreSQL : stockage des salles

\- Redis : compteur de visites

\- Adminer : port 8080, profil outils



\## Installation et démarrage



```bash

git clone URL\_DU\_DEPOT

cd RoomBook

cp .env.example .env

```



Configurer les variables du fichier .env, puis lancer :



```bash

docker compose up -d --build

```



\## Accès à l'application



http://localhost:8000/salles



\## Vérification des services



```bash

docker compose ps

```



\## Mise à l'échelle



```bash

docker compose up -d --scale api=3

docker compose restart proxy

```



\## Activation d'Adminer



```bash

docker compose --profile outils up -d

```



\## Arrêt de l'application



```bash

docker compose down

```



\## Sécurité



Le fichier .env est exclu du dépôt Git.

Les données sont conservées dans des volumes nommés.

L'API et les bases de données ne sont pas directement exposées.

