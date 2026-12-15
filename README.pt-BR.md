# Kubernetes Infrastructure Monitoring

**Das métricas de infraestrutura à visão executiva.**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-6.0-red)
![Grafana](https://img.shields.io/badge/Grafana-Observability-orange)
![Status](https://img.shields.io/badge/Status-Development-blue)

[English](README.md)

## Visão Geral

Solução de monitoração de infraestrutura Kubernetes
utilizando Zabbix Agent 2, Kubernetes API e Grafana.

O projeto tem como objetivo proporcionar visibilidade
operacional e executiva sobre ambientes Kubernetes,
permitindo identificar indisponibilidades, riscos de
capacidade e condições que possam comprometer a operação.

A arquitetura aproveita os recursos nativos das ferramentas,
sem a necessidade de uma stack adicional de monitoração
ou instrumentação das aplicações.

## Objetivos

- Centralizar a monitoração da infraestrutura Kubernetes.
- Identificar proativamente riscos operacionais.
- Automatizar a descoberta de recursos.
- Reduzir consultas redundantes à API Kubernetes.
- Padronizar a coleta e a apresentação das informações.
- Transformar métricas técnicas em indicadores gerenciais.
- Facilitar a sustentação e o troubleshooting dos ambientes.

## Principais Funcionalidades

- Monitoração de Control Plane e Worker Nodes.
- Disponibilidade da API Kubernetes.
- Node Readiness e Node Conditions.
- Monitoração de namespaces e pods.
- Identificação de CrashLoopBackOff e ImagePullBackOff.
- Saúde dos membros locais do etcd.
- Expiração dos certificados do API Server.
- Utilização de CPU, memória e filesystem.
- Avaliação de riscos de capacidade.
- Descoberta automática de recursos.
- Monitoração de múltiplos ambientes.
- Indicadores de cobertura da monitoração.
- Navegação integrada entre dashboards.

## Arquitetura

A solução utiliza recursos nativos do Zabbix Agent 2,
UserParameters, Master Items, Dependent Items e
Low-Level Discovery (LLD).

```mermaid
flowchart TD
    A[Kubernetes Cluster] --> B[Zabbix Agent 2]
    B --> C[Zabbix Server]
    C --> D[Grafana]
    D --> E[Executive Overview]
    E --> F[Infrastructure Health]
    E --> G[Cluster Health]