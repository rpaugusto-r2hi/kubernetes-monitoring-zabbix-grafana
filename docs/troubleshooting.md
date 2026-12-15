# Troubleshooting Guide

## 1. Objetivo

Apresentar procedimentos de diagnóstico para problemas de coleta, processamento, autenticação e visualização da monitoração Kubernetes.

## 2. Zabbix Agent 2

### Serviço indisponível

Verifique:

```bash
systemctl status zabbix-agent2
```

Consulte os logs:

```bash
journalctl -u zabbix-agent2 -n 100 --no-pager
```

Valide a configuração e a disponibilidade do serviço.

### Unsupported Item Key

Teste o UserParameter:

```bash
sudo -u zabbix zabbix_agent2 \
  -c /etc/zabbix/zabbix_agent2.conf \
  -t k8s.api.readiness
```

Possíveis causas:

- UserParameter não configurado.
- Arquivo fora do diretório Include.
- Key incorreta.
- Configuração não carregada.
- Erro de execução do comando.

## 3. Kubernetes API

### Connection Refused ou Timeout

```bash
sudo -u zabbix /usr/bin/kubectl \
  --kubeconfig=/var/lib/zabbix/.kube/config \
  --request-timeout=5s get --raw=/readyz
```

Verifique:

- Endpoint configurado.
- Resolução DNS.
- Roteamento.
- Firewall.
- Porta da API Kubernetes.
- Disponibilidade do endpoint ou VIP.

O Timeout do Zabbix Agent deve comportar o tempo máximo de execução do comando, incluindo o processamento local.

### Unauthorized

Possíveis causas:

- Token expirado.
- Token inválido.
- Credencial não disponível.
- Contexto Kubernetes incorreto.

Revise o mecanismo de autenticação e renovação das credenciais.

### Forbidden

Indica ausência de permissão para o recurso solicitado.

Verifique:

```bash
sudo -u zabbix /usr/bin/kubectl \
  --kubeconfig=/var/lib/zabbix/.kube/config \
  auth can-i list nodes
```

Revise a Service Account, ClusterRole e ClusterRoleBinding.

### Certificate Signed by Unknown Authority

Verifique:

- Certificado da CA.
- Caminho configurado no kubeconfig.
- Permissões de leitura.
- Correspondência entre endpoint e certificado.
- Validade do certificado.

Não desabilite a validação TLS como solução permanente.

## 4. Coleta de Nodes

```bash
sudo -u zabbix zabbix_agent2 \
  -c /etc/zabbix/zabbix_agent2.conf \
  -t k8s.cluster.nodes.get
```

O retorno original deve ser compatível com NodeList.

Após o preprocessing, o Master Item deverá apresentar a estrutura consolidada de summary e nodes.

Verifique:

- JSON válido.
- Inventário completo.
- Preprocessing JavaScript.
- JSONPath dos itens dependentes.
- Regras de descoberta.

## 5. Coleta de Namespaces

```bash
sudo -u zabbix zabbix_agent2 \
  -c /etc/zabbix/zabbix_agent2.conf \
  -t k8s.cluster.namespaces.get
```

Verifique o retorno NamespaceList, o preprocessing e a regra LLD.

Caso um namespace não seja descoberto, revise os filtros de inclusão e exclusão.

## 6. Coleta de Pods

```bash
sudo -u zabbix zabbix_agent2 \
  -c /etc/zabbix/zabbix_agent2.conf \
  -t 'k8s.namespace.pods.get[default]'
```

Substitua default pelo namespace que deseja validar.

Possíveis causas de falha:

- UserParameter flexível não configurado.
- Namespace inexistente.
- Permissões insuficientes.
- Timeout.
- Volume excessivo de dados.
- Incompatibilidade entre o JSON retornado e o preprocessing.

### Invalid Kubernetes PodList Response

Verifique o contrato de dados do Master Item.

Existem duas abordagens possíveis:

1. O agente retorna PodList e o Zabbix consolida os dados.
2. O agente retorna diretamente um JSON consolidado.

O preprocessing deve ser compatível com a abordagem escolhida.

Não utilize um preprocessing que espera PodList quando o agente já retorna summary.

### JSON Excessivamente Grande

Evite a coleta global de todos os pods.

Priorize a coleta por namespace.

Caso o volume continue elevado, avalie a redução dos dados no coletor antes do envio ao Zabbix.

Falhas de coleta não devem ser convertidas em contadores iguais a zero.

## 7. Itens Dependentes

Caso o Master Item esteja atualizado, mas os itens dependentes não apresentem dados, verifique:

- Associação com o Master Item.
- JSONPath configurado.
- Estrutura do JSON.
- Tipo de informação.
- Erros de preprocessing.

Utilize a funcionalidade de teste de preprocessing do Zabbix.

## 8. Low-Level Discovery

Verifique:

- Atualização do Master Item.
- JSONPath da descoberta.
- Macros LLD.
- Filtros de descoberta.
- Item Prototypes.
- Trigger Prototypes.
- Período de retenção de recursos perdidos.

A ausência de triggers descobertas pode estar relacionada à configuração NO_DISCOVER dos prototypes.

## 9. Grafana

### Dashboard sem dados

Verifique:

- Datasource Zabbix.
- Permissões de acesso.
- Variáveis do dashboard.
- Host Groups.
- Hosts.
- Nomes dos itens.
- Intervalo de tempo.
- RefIDs.
- Transformations.

### Business Text não renderiza

Abra o console do navegador e verifique erros JavaScript.

Confirme:

- Disponibilidade do objeto context.
- Estrutura dos DataFrames.
- Existência dos elementos HTML.
- Labels dos campos.
- Compatibilidade da versão do plugin.

### Dados JSON ausentes após Reduce

Itens do tipo texto podem exigir tratamento diferente de séries numéricas.

Revise as transformações e preserve os DataFrames originais quando o JavaScript precisar interpretar JSON, timestamps ou labels.

### Status incorreto

Verifique:

- Value Mapping.
- Conversão de tipos.
- Timestamp das amostras.
- Thresholds.
- Dados ausentes.
- Cobertura dos recursos.

Nunca classifique automaticamente ausência de dados como estado saudável.

### Barra de rolagem ou conteúdo cortado

Verifique:

- Altura disponível do painel.
- CSS aplicado.
- Wrap automatically.
- Dimensionamento dos containers.
- Configuração de grid e flexbox.

A remoção da barra de rolagem não deve ocultar informações relevantes.

### Links de navegação incorretos

Revise:

- Dashboard UID.
- Organização Grafana.
- Variáveis de ambiente.
- Codificação da URL.
- Permissões de acesso ao destino.

## 10. Matriz de Diagnóstico

| Sintoma | Camada provável |
|---|---|
| Unsupported Item Key | Agent 2 |
| Unauthorized | Autenticação |
| Forbidden | RBAC |
| API Timeout | Rede ou Kubernetes API |
| Invalid JSON | Coleta ou preprocessing |
| Dependent Item sem dados | Preprocessing |
| LLD sem recursos | Discovery |
| Dashboard sem dados | Datasource ou queries |
| Painel não renderiza | JavaScript ou HTML |
| Layout incorreto | CSS |
| Link incorreto | Dashboard Navigation |

## 11. Referências

- https://www.zabbix.com/documentation/
- https://kubernetes.io/docs/
- https://grafana.com/docs/

---

Rui Penteado | Monitoring & Observability