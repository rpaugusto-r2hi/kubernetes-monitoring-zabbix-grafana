# Guia de Instalação

## 1. Pré-requisitos

- Cluster Kubernetes operacional.
- Zabbix Server ou Proxy.
- Zabbix Agent 2 instalado nos nodes monitorados.
- Grafana com datasource Zabbix configurado.
- Plugin Business Text compatível com os dashboards.
- kubectl disponível no servidor coletor.
- Acesso de rede à API Kubernetes.
- Permissões administrativas para implantação da monitoração.

A implementação de referência utiliza templates no formato de exportação Zabbix 6.0. Outras versões devem ser avaliadas antes da implantação.

## 2. Clonar o Repositório

```bash
git clone <REPOSITORY_URL>
cd kubernetes-monitoring-zabbix-grafana
```

Substitua REPOSITORY_URL pela URL pública do projeto.

## 3. Configurar o Acesso Kubernetes

Revise os manifestos disponíveis no diretório kubernetes/.

```bash
kubectl apply -f kubernetes/service-account.yaml

kubectl apply -f kubernetes/cluster-role.yaml

kubectl apply -f kubernetes/cluster-role-binding.yaml
```

Esses comandos devem ser executados por um administrador autorizado.

## 4. Validar as Permissões

```bash
kubectl auth can-i list nodes \
  --as=system:serviceaccount:monitoring:zabbix-monitoring

kubectl auth can-i list namespaces \
  --as=system:serviceaccount:monitoring:zabbix-monitoring

kubectl auth can-i list pods --all-namespaces \
  --as=system:serviceaccount:monitoring:zabbix-monitoring

kubectl auth can-i get /readyz \
  --as=system:serviceaccount:monitoring:zabbix-monitoring

kubectl auth can-i get /version \
  --as=system:serviceaccount:monitoring:zabbix-monitoring
```

Resultado esperado: yes.

O administrador que executar esses testes precisa possuir permissão de impersonation.

## 5. Configurar o Kubeconfig

Utilize o arquivo:

```text
kubernetes/kubeconfig.example.yaml
```

Crie o diretório de configuração no servidor coletor:

```bash
sudo install -d -m 700 \
  -o zabbix -g zabbix \
  /var/lib/zabbix/.kube
```

Configure:

- Endpoint da API Kubernetes.
- Certificado da autoridade certificadora.
- Arquivo de autenticação.
- Contexto Kubernetes.

Localização de referência:

```text
/var/lib/zabbix/.kube/config
/var/lib/zabbix/.kube/ca.crt
/var/lib/zabbix/.kube/token
```

Os arquivos de autenticação devem ser provisionados através de um procedimento autorizado, incluindo renovação do token.

Proteja os arquivos:

```bash
sudo chown -R zabbix:zabbix /var/lib/zabbix/.kube
sudo chmod 600 /var/lib/zabbix/.kube/config
sudo chmod 600 /var/lib/zabbix/.kube/token
sudo chmod 644 /var/lib/zabbix/.kube/ca.crt
```

## 6. Validar a Comunicação com a API

```bash
sudo -u zabbix /usr/bin/kubectl \
  --kubeconfig=/var/lib/zabbix/.kube/config \
  --request-timeout=5s get --raw=/readyz
```

Resultado esperado:

```text
ok
```

Valide também:

```bash
sudo -u zabbix /usr/bin/kubectl \
  --kubeconfig=/var/lib/zabbix/.kube/config \
  --request-timeout=5s get --raw=/version
```

## 7. Configurar os UserParameters

Confirme o diretório Include utilizado pelo Zabbix Agent 2.

```bash
grep -E '^[[:space:]]*Include=' \
  /etc/zabbix/zabbix_agent2.conf
```

Copie o arquivo de configuração para o diretório efetivamente utilizado pelo agente.

Exemplo:

```bash
sudo install -m 644 agent/kubernetes.conf \
  /etc/zabbix/zabbix_agent2.d/kubernetes.conf
```

Valide a configuração antes de reiniciar o serviço:

```bash
sudo -u zabbix zabbix_agent2 \
  -c /etc/zabbix/zabbix_agent2.conf \
  -t k8s.api.readiness
```

A resposta deve conter o valor ok antes do preprocessing realizado pelo Zabbix Server.

Após a validação:

```bash
sudo systemctl restart zabbix-agent2
sudo systemctl status zabbix-agent2
```

## 8. Importar os Templates Zabbix

Acesse a interface administrativa do Zabbix e importe os templates disponíveis no diretório zabbix/templates/.

Ordem recomendada para importação individual:

1. Kubernetes Node Base.
2. Kubernetes Namespace.
3. Kubernetes Control Plane.
4. Kubernetes API Health.

A ordem considera as dependências de herança entre templates.

## 9. Associar os Templates

| Tipo de Host | Template |
|---|---|
| Worker Node | Kubernetes Node Base |
| Control Plane | Kubernetes Control Plane |
| Cluster Collector | Kubernetes API Health |

Os templates herdados não precisam ser associados novamente ao mesmo host.

Mantenha também o template Linux utilizado para monitoração do sistema operacional.

## 10. Importar os Dashboards Grafana

Importe os arquivos disponíveis em grafana/dashboards/.

- Infrastructure Health.
- Cluster Health.
- Executive Overview.

Configure o datasource Zabbix e revise as variáveis de ambiente, grupos, hosts e links de navegação.

## 11. Validação Final

- [ ] API Readiness respondendo corretamente.
- [ ] Inventário de nodes atualizado.
- [ ] Namespaces descobertos.
- [ ] Coleta de pods por namespace funcionando.
- [ ] Itens dependentes atualizados.
- [ ] Processos Kubernetes monitorados.
- [ ] Certificados monitorados.
- [ ] Dashboards apresentando dados.
- [ ] Links de navegação funcionando.
- [ ] Política de alertas revisada.
- [ ] Ausência de credenciais nos arquivos versionados.

---

Rui Penteado | Monitoring & Observability