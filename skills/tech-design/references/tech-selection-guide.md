# Technology Selection Guide

Common patterns to reference during the Step 1 technology selection phase.

---

## Web Backend

| Requirement Signal | Recommended | Notes |
|--------------------|-------------|-------|
| Python team, ML adjacent | FastAPI | Async native, auto OpenAPI docs |
| Node team, real-time heavy | Express / Fastify | Large ecosystem |
| Java team, enterprise | Spring Boot | Mature, verbose |
| High concurrency, low latency | Go (Gin/Echo) | Low memory footprint |
| Rapid prototyping | Django (Python) | Batteries included |

## Database

| Requirement Signal | Recommended | Notes |
|--------------------|-------------|-------|
| Structured data + transactions | PostgreSQL | Default choice for most apps |
| Document / flexible schema | MongoDB | Avoid if you need joins |
| Time-series data | TimescaleDB (PG ext) or InfluxDB | |
| Graph relationships | Neo4j | Specialized; only when graph traversal is core |
| Global scale, multi-region | CockroachDB / PlanetScale | Higher complexity |

## Cache / Session

| Use case | Recommended |
|----------|-------------|
| General cache + Pub/Sub + Streams | Redis |
| Simple key-value, no Pub/Sub needed | Redis (still fine) or Memcached |
| Distributed rate limiting | Redis + Lua scripts |

## Message Queue

| Requirement Signal | Recommended |
|--------------------|-------------|
| Already have Redis, low volume | Redis Streams |
| High volume, replay needed | Kafka |
| Simple task queue | Celery + Redis/RabbitMQ |
| Cloud-native | AWS SQS / Google Pub/Sub |

## Real-Time Communication

| Pattern | Recommended |
|---------|-------------|
| Server-to-client push only | SSE |
| Bidirectional | WebSocket |
| RPC between services | gRPC |

## Deployment

| Scale / context | Recommended |
|-----------------|-------------|
| Single server, small team | Docker Compose |
| Multi-service, medium scale | Kubernetes (k3s for small clusters) |
| Serverless, event-driven | AWS Lambda / Cloud Run |
| Managed simplicity | Railway / Render / Fly.io |

## Observability Stack

| Need | Recommended |
|------|-------------|
| Metrics + dashboards | Prometheus + Grafana |
| Distributed tracing | OpenTelemetry + Jaeger |
| Log aggregation | Loki + Grafana or ELK |
| All-in-one cloud | Datadog / New Relic |
