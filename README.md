# KubeMine Dashboards

Grafana dashboards for KubeMine, synchronized directly into Grafana via Git Sync.

## Layout

- `dashboards/` — top-level overview and SLO/budget boards
- `dashboards/gameplay-and-simulation/` — hot-path gameplay, cell simulation, handoffs, players, world state, and world administration
- `dashboards/control-plane-and-messaging/` — gRPC control plane, NATS backbone, drainable outboxes, orchestrator, and registry
- `dashboards/infrastructure/` — Kubernetes workloads, host nodes, NATS/JetStream, CockroachDB, etcd, and KurrentDB
- `dashboards/observability-and-logs/` — Loki log explorer and telemetry pipeline self-monitoring

## Datasource UIDs

All dashboards target the cluster-provisioned datasources by stable UID:

- `prometheus` — Prometheus (`http://prometheus-server:80`)
- `loki` — Loki (`http://loki:3100`)
