# Dados demonstrativos

Dados sintéticos, sem relação com ambientes reais. Não representam evidência de homologação.

| Arquivo | Formato |
|---|---|
| nodes.json | Saída consolidada após preprocessing |
| namespaces.json | Saída consolidada após preprocessing |
| pods.json | Saída consolidada de um namespace, com falha ilustrativa |
| version.json | Exemplo mínimo de resposta da API antes do JSONPath $.gitVersion |

Os três primeiros arquivos não são NodeList, NamespaceList ou PodList originais. Não os utilize como entrada de um preprocessing que espera esses objetos. O exemplo de pods cobre apenas demo-app; a cobertura do inventário de namespaces é intencionalmente parcial. CrashLoopBackOff é uma condição sobreposta à fase do pod, não uma fase adicional.

A versão Kubernetes é ilustrativa, não uma declaração de compatibilidade testada.
