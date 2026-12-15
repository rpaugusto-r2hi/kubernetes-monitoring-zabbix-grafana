# Kubernetes Infrastructure Monitoring

**Lightweight Kubernetes monitoring with Zabbix and Grafana.**

A monitoring architecture designed to provide infrastructure, cluster and executive visibility across Kubernetes environments without requiring application instrumentation or an additional monitoring stack.

## Project Overview

This project addresses the challenge of transforming Kubernetes infrastructure metrics into actionable operational and management insights.

The architecture combines native Zabbix Agent 2 capabilities, Kubernetes API collection, dependent items, Low-Level Discovery and custom Grafana dashboards.

## Key Features

- Control Plane and Worker node monitoring
- Kubernetes API readiness
- Node readiness and resource pressure
- Namespace lifecycle monitoring
- Pod readiness and failure conditions
- Local etcd member health
- API Server certificate expiration
- CPU, memory and filesystem capacity risk
- Multi-environment visibility
- Dynamic dashboard navigation
- Monitoring coverage assessment

## Architecture

Kubernetes → Zabbix Agent 2 → Zabbix → Grafana

The solution uses centralized API collection and dependent items to reduce redundant requests and simplify monitoring configuration.

## Zabbix Templates

| Template | Purpose |
|---|---|
| Node Base | Kubelet and Container Runtime |
| Control Plane | Essential processes, etcd and certificates |
| API Health | API readiness, node inventory and conditions |
| Namespace | Namespace lifecycle and pod health |

## Grafana Dashboards

### Executive Overview

Consolidated platform health, monitoring coverage and infrastructure capacity risk.

### Infrastructure Health

Operational visibility into Linux resources and Kubernetes infrastructure components.

### Cluster Health

Detailed visibility into Kubernetes API readiness, nodes, namespaces and pods.

## Design Principles

- Lightweight architecture
- Read-only Kubernetes API access
- No application instrumentation
- No system.run dependency
- Automated resource discovery
- Separation of operational and executive monitoring
- Explicit handling of missing or incomplete data

## Documentation

- Architecture
- Installation Guide
- Configuration Guide
- Monitoring Strategy
- Troubleshooting

## Project Status

Public reference implementation. Environment-specific configuration and operational validation are required before production deployment.

## Author

**Rui Penteado**

Monitoring & Observability | Zabbix | Grafana | Kubernetes | Python | SRE
