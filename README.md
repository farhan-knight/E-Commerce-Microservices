# CommerceCore

E-commerce backend built as independent microservices, tied together here with Docker Compose. This repo doesn't hold source code — it's the entry point that runs everything together and links out to each service.

## Services

| Service | What it does | Repo | Status |
|---|---|---|---|
| Auth Service | OAuth2 Authorization Server, JWT issuance, roles | [Auth_Service](https://github.com/farhan-knight/Auth_Service) | Working |
| Product Service | Product catalog, search, Redis caching | [Product_Service](https://github.com/farhan-knight/Product_Service) | Working |
| Payment Service | Payment link generation via Stripe | [Payment_Service](https://github.com/farhan-knight/Payment_Service) | In progress |

## How the services talk to each other

Auth Service handles login and issues JWTs. Product Service accepts those tokens and verifies them independently — it doesn't call Auth Service on every request, except to check whether a session has been logged out.

Product Service uses Redis for caching and MySQL for data. All services share one MySQL instance, with separate databases.

## Running it locally

Requires Docker and Docker Compose.

```bash
git clone https://github.com/farhan-knight/CommerceCore.git
cd CommerceCore
docker compose up -d
```

This pulls pre-built images for Auth Service and Product Service from Docker Hub, plus MySQL and Redis, and starts everything on one shared Docker network. Payment Service will be added here once it's finished.

Check everything started:
```bash
docker compose ps
```

## Ports

| Service | Port |
|---|---|
| Auth Service | 8080 |
| Product Service | 9090 |
| MySQL | 3306 |
| Redis | 6379 |

## API docs

Once running:
- `http://localhost:8080/swagger-ui/index.html` — Auth Service
- `http://localhost:9090/swagger-ui/index.html` — Product Service

## Updating a service

Each service builds and pushes its own image independently.

```bash
docker compose pull
docker compose up -d
```
