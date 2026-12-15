# Arquitetura da Solução

## 1. Visão Geral

O Kubernetes Infrastructure Monitoring foi desenvolvido com o objetivo de proporcionar visibilidade operacional e executiva sobre ambientes Kubernetes, utilizando Zabbix e Grafana.

A arquitetura prioriza simplicidade, modularidade, baixo impacto de coleta e facilidade de sustentação.

## 2. Arquitetura Lógica

```mermaid
flowchart TD
    subgraph K8S[Kubernetes Cluster]
        CP[Control Plane]
        WK[Worker Nodes]
        API[Kubernetes API]
    end

    CP --> AGENT[Zabbix Agent 2]
    WK --> AGENT
    API --> AGENT

    AGENT --> ZBX[Zabbix Server / Proxy]

    ZBX --> GRAFANA[Grafana]

    GRAFANA --> EXEC[Executive Overview]
    GRAFANA --> INFRA[Infrastructure Health]
    GRAFANA --> CLUSTER[Cluster Health]

    EXEC -. Drill-down .-> INFRA
    EXEC -. Drill-down .-> CLUSTER
```

## 3. Camadas de Monitoração

### 3.1 Infrastructure Layer

Responsável pela monitoração dos servidores que sustentam o cluster Kubernetes.

Indicadores:

- ICMP Availability.
- Zabbix Agent Availability.
- CPU Utilization.
- Memory Utilization.
- Filesystem Utilization.
- Kubelet.
- Container Runtime.
- API Server.
- Controller Manager.
- Scheduler.
- Etcd Process.
- Etcd Member Health.
- API Server Certificate Expiration.

A monitoração de sistema operacional complementa os templates específicos de Kubernetes.

### 3.2 Cluster Layer

Responsável pela coleta das informações disponibilizadas pela API Kubernetes.

Indicadores:

- API Server Readiness.
- Kubernetes Version.
- Node Inventory.
- Node Readiness.
- Node Conditions.
- Namespace Lifecycle.
- Pod Readiness.
- Pod Failure Conditions.

A coleta é centralizada em um coletor lógico por ambiente.

### 3.3 Executive Layer

Responsável pela consolidação dos indicadores técnicos em informações relevantes para a gestão.

Indicadores:

- Platform Health.
- Environment Health.
- Collection Coverage.
- Infrastructure Capacity Risk.
- Comparativo entre ambientes.

## 4. Estratégia de Coleta

A solução combina duas modalidades de coleta:

### Coleta local

Utiliza recursos nativos do Zabbix Agent 2 para monitorar processos, conectividade local e certificados.

### Coleta centralizada

Utiliza UserParameters e kubectl para consultar a API Kubernetes através de um kubeconfig dedicado.

Os dados coletados são processados por Master Items, Dependent Items e Low-Level Discovery.

## 5. Organização dos Templates

```mermaid
flowchart TD
    CP[Kubernetes Control Plane] --> NB[Kubernetes Node Base]
    API[Kubernetes API Health] --> NS[Kubernetes Namespace]
```

O template Control Plane herda os itens do Node Base.

O template API Health herda os itens e regras de descoberta do Namespace.

Essa abordagem evita duplicidade de configuração e facilita a manutenção.

## 6. Processamento dos Dados

```mermaid
flowchart LR
    API[Kubernetes API] --> MASTER[Master Item]
    MASTER --> PRE[Preprocessing]
    PRE --> DEP[Dependent Items]
    PRE --> LLD[Low-Level Discovery]
    LLD --> PROTO[Item Prototypes]
    DEP --> ALERT[Triggers]
    PROTO --> ALERT
```

O processamento utiliza JavaScript e JSONPath para extrair os indicadores relevantes.

## 7. Segurança

A arquitetura considera:

- Service Account dedicada.
- RBAC com permissões de leitura.
- Validação TLS da API Kubernetes.
- Proteção do kubeconfig.
- Separação das credenciais.
- Ausência de execução remota através de system.run.

## 8. Decisões de Arquitetura

- Reutilizar a infraestrutura Zabbix existente.
- Evitar consultas individuais para cada indicador.
- Utilizar descoberta automática de recursos.
- Coletar pods individualmente por namespace.
- Separar monitoração lógica e física.
- Diferenciar indisponibilidade de ausência de dados.
- Manter dashboards operacionais e executivos independentes.

## 9. Limitações

A solução não substitui ferramentas de APM, tracing distribuído ou centralização de logs.

A coleta de processos não representa, isoladamente, a saúde funcional de um componente.

A monitoração de certificados considera a expiração, não a validação completa da cadeia de confiança.

A avaliação de capacidade utiliza valores atuais e thresholds, não modelos preditivos.

---

Rui Penteado | Monitoring & Observability