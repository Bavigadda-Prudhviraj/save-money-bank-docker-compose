# 🏦 Save Money Bank — Cloud-Native Banking Microservices

A banking platform built as right-sized **Spring Boot microservices** following **15-factor** principles, with service discovery, centralised config, an OAuth2-secured API gateway, event-driven messaging and a full **Grafana observability stack**. This repository holds the **Docker Compose** setup that runs the whole system, with one environment per folder.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

## Services

| Service | Repository | Role | Port |
|---|---|---|---|
| Accounts | [accounts_svc](https://github.com/Bavigadda-Prudhviraj/accounts_svc) | Customer and account management | — |
| Cards | [cards_svc](https://github.com/Bavigadda-Prudhviraj/cards_svc) | Card issuing and management | — |
| Loans | [loans_svc](https://github.com/Bavigadda-Prudhviraj/loans_svc) | Loan management | — |
| Message | [Message](https://github.com/Bavigadda-Prudhviraj/Message) | Async notifications over RabbitMQ (Spring Cloud Stream) | — |
| Gateway | [gateway_server](https://github.com/Bavigadda-Prudhviraj/gateway_server) | Spring Cloud Gateway — single entry point, OAuth2 / OIDC, Resilience4j, Redis rate limiting | 8072 |
| Eureka | [eureka-server](https://github.com/Bavigadda-Prudhviraj/eureka-server) | Service discovery | 8070 |
| Config | [config_svc](https://github.com/Bavigadda-Prudhviraj/config_svc) | Spring Cloud Config Server, backed by [save-money-bank-config](https://github.com/Bavigadda-Prudhviraj/save-money-bank-config) | 8071 |

## Architecture

```mermaid
flowchart LR
    client([Client]) -->|OAuth2 token| gw[Gateway Server<br/>Spring Cloud Gateway]
    kc[Keycloak<br/>Auth server] -. issues tokens .-> client
    gw -->|validates JWT| kc
    gw --> acc[Accounts]
    gw --> cards[Cards]
    gw --> loans[Loans]
    gw --- redis[(Redis<br/>rate limiting)]
    acc --> accdb[(MySQL)]
    cards --> cardsdb[(MySQL)]
    loans --> loansdb[(MySQL)]
    acc -->|events| mq[[RabbitMQ]]
    mq --> msg[Message service]
    eureka[Eureka Server] -. discovery .- gw & acc & cards & loans
    config[Config Server] -. config .- gw & acc & cards & loans
```

## Highlights

- **Service discovery & client-side load balancing** with Eureka
- **Centralised, per-environment configuration** with Spring Cloud Config
- **Security:** Keycloak as the OAuth2 / OpenID Connect server; the gateway acts as a resource server
- **Resilience:** circuit breakers, retries and Redis-backed rate limiting at the gateway (Resilience4j)
- **Event-driven messaging:** RabbitMQ with Spring Cloud Stream for notifications
- **Health-aware startup:** services start only after MySQL, Config Server and Eureka report healthy
- **Observability:** OpenTelemetry Java agent → **Tempo** (traces), **Loki** + **Alloy** (logs, stored in RustFS), **Prometheus** (metrics), all in **Grafana**
- **Container limits** per service and one shared Docker network

## Observability stack

| Tool | Purpose | URL |
|---|---|---|
| Grafana | Dashboards for logs, metrics and traces | http://localhost:3000 |
| Prometheus | Metrics scraping | http://localhost:9090 |
| Loki (read/write/backend) + Alloy | Log collection and storage | via Grafana |
| Tempo | Distributed tracing (OTLP on 4318) | via Grafana |
| RabbitMQ UI | Message broker management | http://localhost:15672 |
| Keycloak | Identity and access | http://localhost:7080 |

## Run it

Requires Docker Desktop (allow ~8 GB RAM for the full stack).

```bash
git clone https://github.com/Bavigadda-Prudhviraj/save-money-bank-docker-compose.git
cd save-money-bank-docker-compose/prod     # or default / dev / qa / stage
docker compose up -d
```

All requests go through the gateway at **http://localhost:8072**. Stop everything with `docker compose down`.

## Repository layout

```
default/ dev/ qa/ stage/ prod/   # one docker-compose.yml + common-config.yml per environment
observability/                    # Grafana, Loki, Alloy, Prometheus and Tempo configuration
```

---

Built by **[Bavigadda Prudhviraj](https://github.com/Bavigadda-Prudhviraj)** · [Portfolio](https://bavigadda-prudhviraj.netlify.app)
