# Estratégia de Monitoração

## 1. Objetivo

Transformar métricas de infraestrutura Kubernetes em informações relevantes para identificação de falhas, prevenção de riscos e tomada de decisão.

A estratégia considera disponibilidade, saúde operacional, capacidade e cobertura da monitoração.

## 2. Dimensões de Monitoração

| Dimensão | Objetivo |
|---|---|
| Availability | Identificar indisponibilidade |
| Health | Identificar condições operacionais anormais |
| Capacity | Identificar riscos de saturação |
| Coverage | Identificar ausência ou insuficiência de dados |
| Inventory | Identificar recursos monitorados |

## 3. Disponibilidade

A disponibilidade é avaliada através de diferentes indicadores:

- ICMP.
- Zabbix Agent Availability.
- Process Availability.
- API Server Readiness.
- Node Readiness.

Esses indicadores são complementares.

Um servidor acessível por ICMP não significa necessariamente que seus componentes Kubernetes estejam operacionais.

Da mesma forma, um processo em execução não garante que o serviço esteja funcional.

## 4. Saúde do Cluster

A saúde lógica do cluster considera:

- Disponibilidade da API.
- Node Readiness.
- Memory Pressure.
- Disk Pressure.
- PID Pressure.
- Network Unavailable.
- Unschedulable Nodes.
- Namespace Lifecycle.
- Pod Readiness.

As condições devem ser avaliadas de acordo com sua natureza.

Por exemplo, um node marcado como Unschedulable pode representar uma manutenção planejada e não necessariamente uma falha.

## 5. Saúde dos Pods

A estratégia utiliza indicadores agregados por namespace.

Condições monitoradas:

- Running.
- Ready.
- Not Ready.
- Pending.
- Failed.
- Succeeded.
- Unknown.
- Terminating.
- CrashLoopBackOff.
- ImagePullBackOff.

Pods finalizados com sucesso não devem ser automaticamente classificados como indisponíveis.

As condições CrashLoopBackOff e ImagePullBackOff representam estados de containers e não fases independentes de pods.

A contabilização deve evitar duplicidade dentro da mesma categoria.

## 6. Estratégia de Alertas

A configuração utiliza:

- Janelas de avaliação.
- Thresholds configuráveis.
- Quantidade mínima de amostras.
- Dependências entre triggers.
- Identificação da equipe responsável.

O objetivo é reduzir alertas decorrentes de condições transitórias e evitar notificações redundantes.

### Dependências

Falhas de coleta devem ser diferenciadas de falhas dos recursos monitorados.

Exemplos:

- Etcd Process Down pode suprimir alertas dependentes de Etcd Member Health.
- API Server Process Down pode suprimir alertas de ausência de dados do certificado.
- Cluster Nodes Data Unavailable pode suprimir alertas dependentes das condições dos nodes.

As dependências devem ser validadas de acordo com os templates efetivamente importados.

## 7. Política de Alertas de Pods

A ativação de alertas de pods deve considerar o comportamento esperado de cada namespace.

Durante a implantação inicial, recomenda-se validar os indicadores antes de habilitar os Trigger Prototypes.

Namespaces com workloads temporários, Jobs ou rotinas de processamento podem apresentar condições diferentes de serviços persistentes.

## 8. Capacity Risk

A avaliação de capacidade considera:

- CPU Utilization.
- Memory Utilization.
- Filesystem Utilization.

Cada node é contabilizado apenas uma vez por categoria de risco.

Para filesystem, considera-se a maior utilização atual entre os pontos de montagem monitorados.

A estratégia não representa previsão de saturação futura.

## 9. Collection Coverage

A ausência de dados não deve ser interpretada como condição saudável.

A cobertura considera:

- Existência de dados.
- Validade dos valores.
- Atualização das amostras.
- Consistência das informações.
- Recursos esperados e efetivamente monitorados.

Quando não houver inventário independente, a cobertura representa apenas os recursos identificados nas consultas.

## 10. Classificação Visual

| Status | Color | Significado |
|---|---|---|
| Healthy | #22c55e | Condição normal |
| Warning | #eab308 | Atenção operacional |
| Critical | #ef4444 | Falha ou condição crítica |
| Partial Data | #a855f7 | Cobertura incompleta |
| Unknown | #64748b | Estado desconhecido |
| Informational | #93c5fd | Informação complementar |

## 11. Visibilidade Executiva

O Executive Overview apresenta informações consolidadas e permite navegação para os dashboards operacionais.

O objetivo é responder:

- O ambiente está operacional?
- Existe algum risco identificado?
- A monitoração possui cobertura suficiente?
- Qual camada necessita de investigação?

A visão executiva não substitui o diagnóstico operacional.

## 12. Evolução Contínua

Possíveis evoluções:

- Avaliação histórica de capacidade.
- Identificação de saturação persistente.
- Indicadores de disponibilidade por período.
- Integração com inventário independente.
- Testes automatizados de preprocessing.
- Validação automatizada dos templates.
- Aprimoramento das políticas de alertas.

---

Rui Penteado | Monitoring & Observability