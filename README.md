# KubeMine Dashboards

Grafana dashboards for KubeMine, synchronized directly into Grafana via Git Sync.

## Layout

- `dashboards/` — top-level landing boards (`KubeMine — Overview`, `KubeMine — SLOs, Budgets & Alerts`)
- `dashboards/Gameplay/` — cell simulation, chat & commands, handoff & spatial directory, player & gateway, world state & administration
- `dashboards/Control Plane/` — gRPC control plane, backbone & drainable outboxes, moderation & permissions, orchestrator & registry
- `dashboards/Infrastructure/` — Kubernetes workloads, nodes & network, NATS & JetStream, CockroachDB, etcd, KurrentDB, Temporal
- `dashboards/Observability/` — Loki logs explorer, service health, telemetry pipeline self-monitoring

## Datasource UIDs

All dashboards target the cluster-provisioned datasources by stable UID:

- `prometheus` — Prometheus (`http://prometheus-server:80`)
- `loki` — Loki (`http://loki:3100`)
