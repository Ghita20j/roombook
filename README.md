# RoomBook - API de réservation de salles

API Flask conteneurisée : nginx (reverse proxy) + API + PostgreSQL + Redis, orchestrés avec Docker Compose.

## Lancer le projet en 3 commandes

```bash
git clone https://github.com/Ghita20j/roombook.git && cd roombook
cp .env.example .env        # puis renseigner les valeurs
docker compose up -d --build
```

L'API répond sur http://localhost:8000/salles

## Outils (facultatif)

```bash
docker compose --profile outils up -d   # Adminer sur http://localhost:8080
```
