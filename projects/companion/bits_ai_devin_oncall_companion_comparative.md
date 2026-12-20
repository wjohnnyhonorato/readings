# Bits AI, Devin Oncall e Companion — comparativo de investigação de incidentes

**20 de dezembro de 2026** · [Arquitetura-alvo do Companion v0, revisão 2](./companion_architecture_rev.md) · [Versão analisada](https://github.com/wjohnnyhonorato/readings/blob/2de64f64998be69d72a55fbf8200f709f9c17e2b/projects/companion/companion_architecture_rev.md)

## 1. Recomendação

**Manter a arquitetura do Companion v0 e medir primeiro a qualidade da localização da falha.** A combinação de Argos TS, Argos BT e RCA SFL permite começar a investigação com uma comparação explícita entre traces normais e anômalos. O Companion preserva o ranking inicial, registra quais evidências levaram à revisão de cada hipótese e permite medir se o agente melhorou o resultado do SFL.

A principal lacuna aparece depois da localização. O AKG mostra relações entre entidades. Para explicar **por que** uma dependência falhou naquele intervalo, o agente precisa consultar evidências do seu comportamento durante a anomalia. O estudo GALA explora essa combinação de grafo e telemetria local. [7] Essa é a prioridade técnica após a primeira entrega.

| Pergunta operacional | Referência para a decisão |
|---|---|
| Onde começar a investigar entre dezenas de serviços e operações? | O Companion tem uma hipótese de vantagem mensurável na localização por `microservice` e `resource_name`. |
| Que condição operacional explica a falha? | O Bits AI reúne, conforme a configuração, traces, métricas, logs, mudanças e telemetria de bancos de dados. [1–3] |
| Qual mudança de código está envolvida e como validar uma correção? | O Devin Oncall conecta a investigação ao repositório, à reprodução do defeito e à preparação de uma correção testada. [4] |

**Limite da análise.** A comparação reúne capacidades públicas dos fornecedores e o desenho pretendido do Companion. A disponibilidade no ambiente corporativo depende de integrações, licenças e permissões. Ainda não há resultados de um teste comum aos três produtos. Uma capacidade ausente da documentação consultada permanece desconhecida.

## 2. Comparação técnica

Aqui, **Bits AI** designa o Bits Investigation da Datadog. **Devin Oncall** é o produto da Cognition voltado à operação de plantão. O uso de um agente de desenvolvimento Devin com acesso ao AKG via MCP constitui um cenário separado no benchmark.

| Dimensão | Bits AI [1–3, 5] | Devin Oncall [4] | Companion v0 [arquitetura](./companion_architecture_rev.md) |
|---|---|---|---|
| Início da investigação | Alertas de monitores, testes sintéticos, erros ou solicitações pelo Bits Chat. | Agrupa alertas relacionados, elimina repetições e acompanha o incidente. | Parte de um evento Argos TS identificado por `anomaly_id`. Cada execução recebe um `investigation_id`. |
| Hipóteses iniciais | Formula e testa explicações com a telemetria disponível. | Usa alertas, conhecimento do serviço, histórico e contexto de engenharia. | O BT seleciona dois grupos de traces. O SFL calcula rankings por serviço e operação antes da primeira interpretação da LLM. |
| Busca de evidências | Consulta APM, logs, métricas, Watchdog, eventos, mudanças, código e outras fontes habilitadas. | Cruza infraestrutura, logs, traces, deploys e código conforme os acessos. | Consulta resultados de TS, BT e SFL. Explora relações entre microserviços e recursos via AKG MCP. |
| Revisão de hipóteses | Refina ou descarta hipóteses conforme surgem evidências. Pode encerrar como inconclusivo. | Atualiza achados, impacto e linha do tempo conforme recebe novos dados. | ReAct com limites no LangGraph. Registra evidências favoráveis, contrárias e lacunas. Pode incluir um candidato fora do SFL com origem rastreável. |
| Contexto adicional | Integração com ServiceNow. Conexão a servidores MCP externos em prévia na documentação consultada. | Usa memória de alertas, procedimentos e informações sobre responsáveis pelos serviços. | `incident_context` será uma ferramenta independente para registros relacionados no ServiceNow. Fica fora do v0. |
| Entrega ao plantão | Conclusão sustentada por evidências ou resultado inconclusivo. | Escalonamento, comunicação no canal do incidente e, quando aplicável, reprodução e abertura de um pull request com testes. | Anomaly Card estruturado e resumo via Iara. A investigação opera em modo de leitura. |
| Avaliação e controle | A Datadog descreve uma plataforma interna de reprodução de investigações e testes de regressão. | A página pública descreve o fluxo operacional. Ela não permite verificar um protocolo interno de avaliação equivalente. | AAObs registra a trajetória do StateGraph. O controle determinístico valida referências, valores, janelas e formato do card. |

**Implicação competitiva.** Formular hipóteses, chamar ferramentas e revisar conclusões já fazem parte da oferta de mercado. Até o acesso ao AKG pode se tornar compartilhado se uma integração MCP for autorizada. O diferencial a demonstrar é quanto a seleção de traces e a investigação governada melhoram a localização, a explicação e o tempo de resposta.

## 3. Exemplo de diagnóstico

Considere um incidente hipotético de aumento da latência no checkout.

| Evidência disponível | Conclusão defensável | Próxima verificação |
|---|---|---|
| O TS delimita a anomalia. O BT encontra aumento de latência no grupo anômalo. | Houve degradação nos traces comparados. | Verificar se rotas, volume amostral e perfil das requisições são comparáveis. |
| O SFL coloca `payments` e a operação `POST /authorize` no topo. | Há um candidato para investigação. O score mede suspeição, sem interpretação de probabilidade causal. | Separar tempo gasto no serviço e espera por dependências. |
| O AKG relaciona `payments` a um banco de dados. | Existe uma dependência plausível. A topologia sozinha não demonstra saturação. | Buscar espera por conexão, conexões ativas, limites e latência das consultas. |
| Em uma evolução futura, métricas mostram o pool no limite, aumento da espera por conexão e duração estável das consultas. | A fila por conexão passa a ser um mecanismo provável. Ainda é necessário explicar o que levou o pool ao limite. | Investigar aumento de concorrência, mudança de configuração ou retenção de conexões. |

Com apenas as três primeiras linhas, o card deve indicar **`candidate_identified`**. A quarta pode sustentar **`probable_cause`** para o mecanismo observado, conforme os critérios do projeto. Se as explicações permanecerem indistinguíveis, usar `inconclusive`. Se faltarem dados essenciais para investigar, usar `insufficient_data`.

Essa distinção evita que o acerto do serviço seja contabilizado como acerto da causa completa. O Watchdog RCA também distingue a mudança de estado, a falha observada e o impacto no usuário. [3]

## 4. O que preservar e o que ajustar

Manter o fluxo determinístico **TS → BT → SFL**, a exploração pelo AKG, o ReAct limitado e o acesso à LLM exclusivamente pelo cliente centralizado da Iara. Preservar o ranking original e a conclusão investigativa em campos distintos. O Anomaly Card continua sendo a saída oficial mesmo se a síntese falhar. O controle de qualidade verifica propriedades formais. A validade da explicação depende da evidência observada.

As cinco propostas abaixo complementam a revisão 2. Os nomes das novas ferramentas são sugestões de interface. A publicação do v0 pode seguir com as quatro fontes previstas.

| Prioridade | Proposta | Critério de aceite |
|---|---|---|
| 1 · v0, se os dados já existirem | `analyze_trace_evidence(anomaly_id, microservice, resource_name=None)` aprofunda os dois grupos do BT para um candidato. | Retornar quantidade de traces, participação do candidato, deltas de erro, latência inclusiva e exclusiva, rotas e dependências relevantes. Indicar campos ausentes e possíveis diferenças de composição. |
| 2 · v0 | Preparar a reprodução das investigações a partir do AAObs. | Registrar versões de modelo, prompt e ferramentas, corte temporal e referências a dados autorizados. Uma nova execução deve poder testar uma consulta diferente sobre o mesmo estado dos dados. |
| 3 · v0 | Ampliar o benchmark da seção 15 da arquitetura. | Preservar os cenários A–D. Adicionar Bits AI e Devin Oncall quando disponíveis. Medir separadamente localização, mecanismo e sustentação. |
| 4 · próxima entrega | `get_resource_health` consulta a saúde de um recurso identificado pelo AKG na janela do TS e em um período de referência. | Retornar métricas pertinentes ao tipo de recurso, como filas, conexões, CPU ou memória, com unidade, intervalo e cobertura. Distinguir dado ausente de valor normal. |
| 5 · próxima entrega | `get_recent_changes` recupera deploys e mudanças de configuração ou infraestrutura das entidades investigadas. | Vincular mudança, entidade, versão e horário. Exigir evidência de impacto compatível antes de atribuir a falha à mudança. |

**Dois cuidados de implementação**

- A análise detalhada dos traces reaproveita dados do BT e do SFL. Ela ajuda a distinguir execução local de espera por dependências. Contar a mesma observação duas vezes inflaria a sustentação da hipótese.
- O AAObs registra o caminho percorrido. Para testar caminhos alternativos, é necessário preservar uma versão consultável dos dados ou usar um ambiente de reprodução. Se apenas as respostas originais estiverem disponíveis, limitar a avaliação àquela trajetória. [5, 6]

Manter no planejamento posterior o `incident_context`, o servidor MCP do Companion para consumo por outros agentes e as técnicas avançadas já descritas na arquitetura. A comparação atual não justifica adiar a entrega para introduzir múltiplos agentes ou treinar um modelo próprio.

## 5. Como demonstrar o diferencial

### Cenários

| ID | Configuração | Pergunta que o teste responde |
|---|---|---|
| A | RCA SFL isolado | Quanto o ranking quantitativo já resolve? |
| B | Devin com AKG via MCP | Qual é a referência para quem conecta o grafo a um agente de desenvolvimento? |
| C | ReAct simples com TS, BT, SFL e AKG | Quanto se obtém entregando as mesmas fontes a um agente simples? |
| D | Companion v0 completo | Quanto agregam a gestão de hipóteses, o controle de execução e a validação do diagnóstico? |
| E | Bits AI com integrações autorizadas | Qual é o resultado da investigação com as fontes de observabilidade disponíveis no ambiente? |
| F | Devin Oncall com integrações autorizadas | Qual é o resultado quando o agente também pode explorar o código e o contexto do plantão? |

**Comparação controlada.** A × D mede o ganho sobre o SFL na localização. C × D estima a contribuição da arquitetura agêntica, mantendo modelo, fontes, orçamento e condições de execução tão próximos quanto possível.

**Comparação operacional.** B, D, E e F recebem os mesmos casos e o mesmo horizonte temporal. Cada produto usa os acessos efetivamente autorizados. Registrar as fontes disponíveis, a cobertura e os limites de cada execução. Diferenças de acesso influenciam o resultado e impedem atribuir todo o ganho ao algoritmo.

### Protocolo mínimo

1. Selecionar incidentes com causa revisada por especialistas e vínculo validado entre evento Argos e registro de incidente ou problema. Rotular separadamente serviço, operação e mecanismo quando conhecidos.
2. Definir o momento inicial e o corte dos dados. Reservar o diagnóstico final, a resolução e os registros posteriores para avaliação. Impedir que a própria resposta esteja no contexto de investigação.
3. Quando um produto não permitir reproduzir o histórico sem dados futuros, avaliá-lo em paralelo durante novos incidentes, em modo de leitura. Reportar os resultados prospectivos separadamente.
4. Definir antes do teste como tratar causas múltiplas, empates, resultados inconclusivos e falhas técnicas. Avaliar as conclusões sem identificar o produto perante os revisores, quando possível.
5. Comparar os mesmos incidentes por pares. Publicar número de casos, diferenças entre soluções e intervalos de confiança. Separar casos com cobertura comum da cobertura total de cada solução.

### Métricas de decisão

| Métrica | Como calcular ou interpretar |
|---|---|
| Localização @1, @3 e @10 | Fração dos incidentes rotulados em que uma causa aceita aparece entre os primeiros k candidatos. Medir `microservice` e `resource_name` separadamente. O @10 atende ao acompanhamento do Beagle. |
| Acerto do mecanismo | Fração dos casos com mecanismo conhecido em que a explicação é compatível com o diagnóstico revisado. |
| Acerto conjunto | Fração dos casos com os dois rótulos em que a mesma hipótese acerta entidade e mecanismo. |
| Sustentação | Proporção de afirmações relevantes apoiadas em evidências verificáveis. Contar separadamente atribuições causais sem suporte. |
| Cobertura e abstenção | Informar quantos casos receberam diagnóstico, ficaram inconclusivos, tiveram dados insuficientes ou falharam tecnicamente. Medir também o acerto entre os casos respondidos. |
| Tempo e custo | Medir o tempo até o primeiro achado útil e até a conclusão, com mediana e p90. Registrar o custo por investigação quando disponível. |

Para o acerto global, manter abstenções e falhas no denominador dos casos elegíveis. Se um produto devolver uma única hipótese, avaliar apenas o que foi explicitamente entregue. Não completar o ranking por inferência. Comparar o @1 entre as soluções e informar o tamanho das listas ao apresentar @3 e @10.

**Regra de decisão.** Definir previamente o ganho mínimo útil e os limites aceitáveis de tempo, custo e alegações sem suporte. Se o Companion melhorar a localização, mas não o acerto conjunto, apresentar o ganho como **melhoria de localização** e priorizar as fontes que permitam testar o mecanismo. Se D não superar C, usar o AAObs para localizar as etapas que consomem orçamento sem melhorar o diagnóstico.

## 6. Referências

### Documentação e engenharia dos fornecedores

1. Datadog — [Bits Investigation · Investigate Issues](https://docs.datadoghq.com/bits_ai/bits_investigation/investigate_issues/). Entradas, fontes de dados, teste de hipóteses e encerramento inconclusivo.
2. Datadog — [Bits Investigation · Integrations and Settings](https://docs.datadoghq.com/bits_ai/bits_investigation/configure/). Integrações com GitHub, ServiceNow e servidores MCP externos.
3. Datadog — [Watchdog Root Cause Analysis](https://docs.datadoghq.com/watchdog/rca/). Distinção entre mudança de estado, falha e impacto.
4. Cognition — [Devin Oncall](https://devin.ai/oncall). Agrupamento de alertas, memória, investigação, escalonamento e correção assistida.
5. Datadog Engineering — [How we built a real-world evaluation platform for autonomous SRE agents at scale](https://www.datadoghq.com/blog/engineering/bits-ai-eval-platform/). Reprodução de investigações e identificação de regressões.

### Trabalhos de 2026 que orientam a avaliação

6. [Cloud-OpsBench: A Reproducible Benchmark for Agentic Root Cause Analysis in Cloud Systems](https://arxiv.org/abs/2603.00468). Fundamenta a reprodução do estado do ambiente e a avaliação das evidências ao longo da investigação.
7. [GALA: Graph-Augmented LLM Agents for Root Cause Analysis and Incident Response in Microservices](https://arxiv.org/abs/2608.08968). Explora o uso do grafo para direcionar a busca de evidências de diferentes fontes ao redor dos candidatos.

Os trabalhos apoiam escolhas de desenho e avaliação. Nenhum deles estabelece um vencedor entre os três produtos deste comparativo.
