# Guia de Configuração

## 1. Organização dos Host Groups

A solução utiliza uma organização hierárquica para separar ambientes e funções dos nodes.

Exemplo de convenção pública:

```text
KUBERNETES/PRD/CONTROL-PLANE
KUBERNETES/PRD/WORKER
KUBERNETES/PRD/CLUSTER

KUBERNETES/HML/CONTROL-PLANE
KUBERNETES/HML/WORKER
KUBERNETES/HML/CLUSTER
```

Os filtros dos dashboards devem ser compatíveis com a convenção adotada.

## 2. Organização dos Hosts

| Host | Environment | Role |
|---|---|---|
| k8s-prd-master-01 | PRD | CONTROL-PLANE |
| k8s-prd-worker-01 | PRD | WORKER |
| k8s-prd-cluster | PRD | CLUSTER |
| k8s-hml-master-01 | HML | CONTROL-PLANE |
| k8s-hml-worker-01 | HML | WORKER |
| k8s-hml-cluster | HML | CLUSTER |

Os nomes acima são exemplos demonstrativos.

O coletor lógico deve possuir uma interface de agente apontando para o servidor responsável pelas consultas à API Kubernetes.

## 3. UserParameters

| Key | Finalidade |
|---|---|
| k8s.api.readiness | Disponibilidade da API |
| k8s.cluster.nodes.get | Inventário dos nodes |
| k8s.cluster.namespaces.get | Inventário dos namespaces |
| k8s.cluster.version.get | Versão Kubernetes |
| k8s.namespace.pods.get[*] | Coleta de pods por namespace |

## 4. Itens Nativos

| Key | Finalidade |
|---|---|
| proc.num[kubelet] | Kubelet |
| proc.num[containerd] | Container Runtime |
| proc.num[kube-apiserver] | API Server |
| proc.num[kube-controller-manager] | Controller Manager |
| proc.num[kube-scheduler] | Scheduler |
| proc.num[etcd] | Etcd |
| web.page.get[127.0.0.1,/health,2381] | Etcd Member Health |

O endpoint local de saúde do etcd depende da configuração do cluster.

## 5. Macros de Configuração

### Node Base

| Macro | Valor de referência |
|---|---|
| {$K8S.PROCESS.DOWN.TIME} | 3m |

### Control Plane

| Macro | Valor de referência |
|---|---|
| {$K8S.PROCESS.DOWN.TIME} | 3m |
| {$K8S.HEALTH.DOWN.TIME} | 15m |
| {$K8S.CERT.WARN} | 30 |
| {$K8S.CERT.CRIT} | 7 |
| {$K8S.APISERVER.CERT.HOST} | Hostname do API Server |

### API Health

| Macro | Valor de referência |
|---|---|
| {$K8S.API.DOWN.TIME} | 10m |
| {$K8S.API.NODATA.TIME} | 30m |
| {$K8S.NODE.DOWN.TIME} | 10m |
| {$K8S.NODE.NETWORK.TIME} | 10m |
| {$K8S.NODE.PRESSURE.TIME} | 10m |

### Namespace

| Macro | Valor de referência |
|---|---|
| {$K8S.NAMESPACE.NODATA.TIME} | 30m |
| {$K8S.PODS.NODATA.TIME} | 30m |
| {$K8S.PODS.DOWN.TIME} | 15m |
| {$K8S.PODS.CRASHLOOP.MAX} | 0 |
| {$K8S.PODS.IMAGEPULL.MAX} | 0 |
| {$K8S.PODS.NOTREADY.MAX} | 0 |
| {$K8S.PODS.FAILED.MAX} | 5 |
| {$K8S.PODS.PENDING.MAX} | 10 |
| {$K8S.PODS.UNKNOWN.MAX} | 0 |

Os valores são referências iniciais e devem ser avaliados conforme a criticidade do ambiente.

## 6. Responsabilidade Operacional

Macro de referência:

```text
{$RESP.OS:"KUBERNETES"}
```

Valor demonstrativo:

```text
KUBERNETES-OPS
```

A macro pode ser utilizada nas tags de triggers para direcionamento dos eventos.

## 7. Low-Level Discovery

### Node Discovery

```text
k8s.nodes.discovery
```

Macros LLD:

```text
{#NODE.NAME}
{#NODE.ROLE}
```

Master Item:

```text
k8s.cluster.nodes.get
```

### Namespace Discovery

```text
k8s.namespaces.discovery
```

Macro LLD:

```text
{#NAMESPACE}
```

Master Item:

```text
k8s.cluster.namespaces.get
```

Os filtros de descoberta devem ser revisados para garantir que as macros de inclusão e exclusão estejam efetivamente referenciadas pela regra LLD.

## 8. Intervalos de Coleta

| Indicador | Intervalo de referência |
|---|---|
| API Readiness | 1m |
| Node Inventory | 5m |
| Namespace Inventory | 5m |
| Pods by Namespace | 5m |
| Kubernetes Version | 12h |
| Etcd Member Health | 5m |
| Certificate Expiration | 6h |

Confirme os intervalos efetivamente definidos nos templates importados.

## 9. Grafana Variables

Variáveis de referência:

| Variável | Finalidade |
|---|---|
| customer | Identificação do ambiente ou organização |
| environment | PRD, HML ou DEV |
| role | Control Plane ou Worker |
| hostname | Identificação do node |
| threshold_enabled | Controle visual de thresholds |

Os valores podem ser nomes completos de grupos ou identificadores simples, dependendo da implementação do dashboard.

## 10. Capacity Thresholds

| Resource | Warning | Critical |
|---|---:|---:|
| CPU | 95% | 99% |
| Memory | 90% | 99% |
| Filesystem | 90% | 95% |

Esses thresholds representam a configuração visual de referência do projeto e não substituem a política de alertas do Zabbix.

## 11. Dashboard Navigation

Os links de drill-down devem preservar:

- Environment.
- Customer, quando aplicável.
- Organização Grafana.
- Intervalo de tempo.
- Variáveis necessárias ao dashboard de destino.

Não utilize URLs ou identificadores de ambientes corporativos na edição pública.

---

Rui Penteado | Monitoring & Observability