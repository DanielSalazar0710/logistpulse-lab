# LOGISTPULSE

Order and fleet API for a warehouse that runs autonomous mobile robots (AMR). When an order is dispatched, the API picks a free robot with enough battery, plans the route with A\* over a weighted grid, asks an external carrier for the ETA and publishes an event that the fleet consumes.

Built on a reference LOGISTPULSE base and hardened for reliability, consistency and operations.

## Design decisions

| Problem | Decision |
|---|---|
| Lost events when the broker or the transaction fails | **Transactional Outbox** + idempotent consumer + **dead-letter queue** |
| Unreliable external carrier | ETA call **outside the DB transaction**, retries with exponential backoff **only for 5xx** |
| Two dispatches grabbing the same robot | Explicit state machine, optimistic concurrency and DB-level `CHECK` invariants |
| Schema drift | **Flyway** migrations instead of `ddl-auto=update` |
| Slow listings (N+1) | Measured, fixed with entity graphs + index, sort/filter whitelist |
| Stale route cache | Versioned cache key; Redis down degrades to cache-miss with short timeouts |
| Knowing when it breaks | Prometheus metrics, p95 latency, SLOs, alerts and a Grafana dashboard; chaos script that stops one dependency at a time |

## Architecture

```
 Client ──HTTP──▶ API (Spring Boot + Jersey)
                   ├─ OrderService (state machine) ──JPA──▶ PostgreSQL (Flyway)
                   ├─ RoutePlanner (A*, 8 neighbours) ──▶ Redis cache
                   ├─ CarrierClient (RestClient, retries) ──▶ Carrier (WireMock)
                   └─ Outbox ──▶ RabbitMQ ──▶ FleetListener (idempotent, DLQ)
                   /actuator/prometheus ──▶ Prometheus ──▶ Grafana
```

**Stack:** Java 21 · Spring Boot · Jersey (JAX-RS) · JPA/Hibernate · PostgreSQL · Flyway · Redis · RabbitMQ · WireMock · Prometheus · Grafana · Docker Compose · JUnit/Mockito · Postman

## Run

```bash
docker compose up -d --build   # full stack
scripts/smoke.sh               # smoke test
scripts/load.sh                # traffic for the dashboard
scripts/chaos.sh redis         # stop one dependency and measure recovery
```

Quick mode without Docker (H2, local cache, no broker): `mvn spring-boot:run`.

| Service | Port |
|---|---|
| API + web console | 8080 |
| Grafana | 3000 |
| Prometheus | 9090 |
| RabbitMQ console | 15672 |

Tests: `mvn test`. More requests in `requests.http` and `postman/`.

## Authors

Daniel Salazar · Andretty Ochoa
