
# Kubernetes Infrastructure Monitoring

**Das métricas de infraestrutura à visão executiva.**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-6.0-red)
![Grafana](https://img.shields.io/badge/Grafana-Observability-orange)
![Status](https://img.shields.io/badge/Status-Development-blue)

[English](README.md)

## Visão Geral

Solução de monitoração de infraestrutura Kubernetes utilizando Zabbix Agent 2, Kubernetes API e Grafana.

O projeto tem como objetivo proporcionar visibilidade operacional e executiva sobre ambientes Kubernetes, permitindo identificar indisponibilidades, riscos de capacidade e condições que possam comprometer a operação.

A arquitetura aproveita os recursos nativos das ferramentas, sem a necessidade de uma stack adicional de monitoração ou instrumentação das aplicações.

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

A solução utiliza recursos nativos do Zabbix Agent 2, UserParameters, Master Items, Dependent Items e Low-Level Discovery (LLD).

![Arquitetura da solução](assets/architecture/architecture.svg)

```mermaid
flowchart TD
    A[Kubernetes Cluster] --> B[Zabbix Agent 2]
    B --> C[Zabbix Server / Proxy]
    C --> D[Grafana]
    D --> E[Executive Overview]
    E --> F[Infrastructure Health]
    E --> G[Cluster Health]
```

A coleta centralizada de recursos através da API Kubernetes, combinada com itens dependentes, permite reduzir consultas redundantes e simplificar a manutenção da monitoração.

## Tecnologias Utilizadas

| Tecnologia | Finalidade |
|---|---|
| Kubernetes | Plataforma monitorada |
| Zabbix Agent 2 | Coleta de métricas |
| Zabbix 6.0 | Processamento, descoberta e alertas |
| Grafana | Visualização e análise |
| Business Text | Desenvolvimento dos painéis |
| JavaScript | Processamento e apresentação dos dados |
| JSONPath | Extração de métricas |
| HTML | Estrutura visual |
| CSS | Padronização da identidade visual |
| YAML | Configuração e templates |
| kubectl | Comunicação com a API Kubernetes |

## Camadas de Monitoração

| Camada | Escopo |
|---|---|
| Infrastructure | Recursos Linux e componentes Kubernetes |
| Cluster | API, nodes, namespaces e pods |
| Executive | Saúde da plataforma, cobertura e capacidade |

## Templates Zabbix

A arquitetura utiliza quatro templates modulares, organizados de acordo com suas responsabilidades.

| Template | Finalidade |
|---|---|
| Kubernetes Node Base | Kubelet e Container Runtime |
| Kubernetes Control Plane | Processos essenciais, etcd e certificados |
| Kubernetes API Health | API Readiness, inventário e condições dos nodes |
| Kubernetes Namespace | Ciclo de vida dos namespaces e saúde dos pods |

### Recursos utilizados

- UserParameters.
- Master Items.
- Dependent Items.
- Low-Level Discovery.
- Item Prototypes.
- Trigger Prototypes.
- User Macros.
- Value Mapping.
- Trigger Dependencies.
- JavaScript Preprocessing.
- JSONPath Preprocessing.

## Dashboards Grafana

### 01 — Executive Overview

Visão consolidada dos ambientes Kubernetes, orientada à gestão e à tomada de decisão.

![Executive Overview](assets/screenshots/executive-overview.png)

Principais indicadores:

- Platform Overview.
- Production Health.
- Homologation Health.
- Collection Coverage.
- Infrastructure Capacity Risk.
- Comparativo entre ambientes.
- Navegação para dashboards operacionais.

### 02 — Infrastructure Health

Visão operacional da infraestrutura que sustenta os ambientes Kubernetes.

![Infrastructure Health](assets/screenshots/infrastructure-health.png)

Principais indicadores:

- Conectividade ICMP.
- Disponibilidade do Zabbix Agent.
- Utilização de CPU, memória e filesystem.
- Saúde dos componentes do Control Plane.
- Disponibilidade do Kubelet e Containerd.
- Saúde local do etcd.
- Expiração dos certificados do API Server.

### 03 — Cluster Health

Visão operacional dos recursos e condições reportadas pela API Kubernetes.

![Cluster Health](assets/screenshots/cluster-health.png)

Principais indicadores:

- API Server Readiness.
- Kubernetes Version.
- Node Readiness.
- Memory Pressure.
- Disk Pressure.
- PID Pressure.
- Network Availability.
- Node Scheduling.
- Namespace Lifecycle.
- Pod Readiness.
- Condições de falha dos pods.

> As imagens apresentadas utilizam dados sintéticos para fins demonstrativos.

## Princípios de Arquitetura

- Arquitetura leve e modular.
- Acesso de leitura à API Kubernetes.
- Coleta centralizada de recursos.
- Utilização de recursos nativos do Zabbix.
- Sem dependência de system.run.
- Sem instrumentação de aplicações.
- Descoberta automática de recursos.
- Separação entre visões operacionais e executivas.
- Tratamento explícito de dados ausentes ou incompletos.
- Padronização visual dos dashboards.
- Facilidade de manutenção e expansão.

## Escopo Atual

O projeto está direcionado à monitoração de infraestrutura e da plataforma Kubernetes.

A avaliação de capacidade considera os valores coletados e os thresholds configurados, não representando uma previsão de saturação futura.

A monitoração de pods é consolidada por namespace e não contempla atualmente a disponibilidade individual dos workloads ou a comparação entre réplicas desejadas e disponíveis.

Não fazem parte da implementação atual:

- Workload Monitoring.
- Application Performance Monitoring (APM).
- Distributed Tracing.
- Centralização de logs.
- Monitoração de transações de negócio.
- Testes funcionais de aplicações.
- Validação completa da cadeia de confiança dos certificados.
- Previsão de capacidade baseada em modelos históricos.

## Estrutura do Repositório

```text
kubernetes-monitoring-zabbix-grafana/
├── .github/
│   └── workflows/
├── agent/
├── assets/
│   ├── architecture/
│   └── screenshots/
├── docs/
├── examples/
├── grafana/
│   ├── dashboards/
│   └── design-system/
├── kubernetes/
├── zabbix/
│   └── templates/
├── README.md
├── README.pt-BR.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── ROADMAP.md
├── SECURITY.md
└── .gitignore
```

## Documentação

- [Arquitetura](docs/architecture.md)
- [Guia de instalação](docs/installation.md)
- [Guia de configuração](docs/configuration.md)
- [Estratégia de monitoração](docs/monitoring-strategy.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Dados demonstrativos](examples/README.md)
- [Histórico de alterações](CHANGELOG.md)
- [Política de segurança](SECURITY.md)
- [Guia de contribuição](CONTRIBUTING.md)

## Segurança

A implementação deve respeitar o princípio do menor privilégio.

Recomenda-se utilizar uma Service Account dedicada, permissões RBAC restritas à leitura dos recursos monitorados e proteção adequada do kubeconfig.

Nenhuma credencial, token de autenticação ou informação sensível de ambientes corporativos deve ser armazenada neste repositório.

## Roadmap

O projeto segue uma estratégia de evolução contínua, ampliando a cobertura de monitoração e a visibilidade operacional.

| Versão proposta | Evolução | Status |
|---|---|---|
| v1.0.0 | Kubernetes Infrastructure Monitoring | Desenvolvido |
| v1.1.0 | Interactive Demo Lab | Planejado |
| v1.2.0 | Operating System Monitoring | Planejado |
| v1.3.0 | Application Infrastructure Ecosystem | Planejado |
| v2.0.0 | Kubernetes Workload Monitoring | Planejado |

### Próximas funcionalidades

- [ ] Laboratório demonstrativo com Docker Compose.
- [ ] Provisionamento automatizado do Grafana.
- [ ] Operating System Health.
- [ ] Operating System Details.
- [ ] Application Infrastructure Overview.
- [ ] Infrastructure Monitoring Coverage.
- [ ] Kubernetes Workload Health.
- [ ] Desired versus Ready Replicas.
- [ ] Análise histórica de capacidade.

Consulte o [Roadmap do Projeto](ROADMAP.md) para acompanhar as funcionalidades e versões planejadas.

## Status do Projeto

Implementação de referência em desenvolvimento contínuo.

A utilização em ambientes produtivos requer validação de compatibilidade, permissões, configuração, thresholds e requisitos específicos do ambiente.

## Autor

**Rui Penteado**

Monitoring & Observability

Zabbix | Grafana | Kubernetes | Python | SRE

Projeto desenvolvido com foco em engenharia de monitoração, disponibilidade, visibilidade operacional e evolução contínua de soluções de observabilidade.
