# Kubernetes Infrastructure Monitoring

**From infrastructure metrics to executive visibility.**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-6.0-red)
![Grafana](https://img.shields.io/badge/Grafana-Observability-orange)
![Status](https://img.shields.io/badge/Status-Development-blue)

[Português](README.pt-BR.md)

## Overview

A lightweight Kubernetes infrastructure monitoring architecture using Zabbix Agent 2, Kubernetes API and Grafana.

The project focuses on infrastructure availability, operational health, resource capacity and executive visibility without requiring application instrumentation or an additional monitoring stack.

## Key Features

- Control Plane and Worker node monitoring.
- Kubernetes API readiness.
- Node readiness and resource pressure.
- Namespace lifecycle and pod health.
- Local etcd member health.
- API Server certificate expiration.
- CPU, memory and filesystem capacity assessment.
- Automated resource discovery.
- Multi-environment monitoring.
- Executive and operational dashboards.

## Architecture

Kubernetes → Zabbix Agent 2 → Zabbix Server → Grafana

The solution combines native agent metrics, UserParameters, Master Items, Dependent Items and Low-Level Discovery.

## Monitoring Layers

| Layer | Scope |
|---|---|
| Infrastructure | Linux resources and Kubernetes components |
| Cluster | API, nodes, namespaces and pods |
| Executive | Platform health, monitoring coverage and capacity risk |

## Zabbix Templates

| Template | Description |
|---|---|
| Kubernetes Node Base | Kubelet and Container Runtime |
| Kubernetes Control Plane | Essential processes, etcd and certificates |
| Kubernetes API Health | API readiness and node conditions |
| Kubernetes Namespace | Namespace lifecycle and pod health |

## Grafana Dashboards

### Infrastructure Health

Operational visibility into Kubernetes infrastructure components and Linux resources.

### Cluster Health

Monitoring of Kubernetes API readiness, node conditions, namespaces and pods.

### Executive Overview

Consolidated platform health and infrastructure capacity risk across multiple environments.

## Design Principles

- Lightweight monitoring architecture.
- Read-only Kubernetes API access.
- Centralized API collection.
- No application instrumentation.
- No system.run dependency.
- Automated resource discovery.
- Explicit handling of missing monitoring data.
- Separation of operational and executive visibility.

## Documentation

- [Architecture](docs/architecture.md)
- [Installation Guide](docs/installation.md)
- [Configuration Guide](docs/configuration.md)
- [Monitoring Strategy](docs/monitoring-strategy.md)
- [Troubleshooting](docs/troubleshooting.md)

## Roadmap

The project follows a continuous improvement strategy,
expanding infrastructure monitoring, operational
visibility and Kubernetes monitoring capabilities.

See the [Project Roadmap](ROADMAP.md) for planned
features and future releases.

## Project Status

Public reference implementation under development.

Environment-specific configuration, compatibility testing and operational validation are required before production deployment.

## Author

**Rui Penteado**

Monitoring & Observability | Zabbix | Grafana | Kubernetes | Python | SRE