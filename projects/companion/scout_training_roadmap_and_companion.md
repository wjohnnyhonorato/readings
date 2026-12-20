# Scout 1.0 — roadmap de treinamento e aplicação ao Companion

**20 de dezembro de 2026** · Guia de modelagem para ciência de dados e engenharia de AIOps

[Arquitetura do Companion v0](./companion_architecture_rev.md) · [Comparativo com Bits AI e Devin Oncall](./bits_ai_devin_oncall_companion_comparative.md) · [Relatório técnico do Scout](https://web-assets.dd-static.net/42588/1792156398-datadog-scout-post_training_a_model_for_sre_investigations-v3.pdf)

## 1. Decisão de arquitetura

**Adotar o método do Scout como referência para especializar uma LLM em investigação de incidentes.** A primeira entrega de maior valor é conseguir repetir um incidente, escolher consultas diferentes e avaliar as conclusões contra uma causa revisada. Essa capacidade já permite melhorar o Companion atual via Iara e, no futuro, comparar um modelo próprio com o generalista.

| Momento | O que construir | O que isso permite decidir |
|---|---|---|
| Companion v0 | AAObs, versões, referências das evidências e captura autorizada dos dados no momento do evento | Conseguimos explicar como o agente chegou a cada hipótese? |
| Após o v0 | Casos revisados, reprodução de consultas e benchmark isolado | O erro vem da cobertura das fontes, da estratégia de investigação ou da interpretação? |
| Com avaliação confiável | Cenários simulados e piloto com pesos treináveis | Especializar o modelo melhora a qualidade ou reduz o custo por diagnóstico útil? |

Neste documento, **LLM própria** significa partir de um modelo pré-treinado com licença compatível, adaptar seus pesos ou adaptadores e controlar o versionamento e a avaliação. O pré-treinamento de um modelo fundacional do zero fica fora dessa proposta.

As seções 2 a 4 descrevem o trabalho publicado pela Datadog [1–3]. A seção 5 é didática. As seções seguintes propõem uma adaptação ao Companion no contexto do Itaú. Campos, identificadores, notas e casos do Companion são exemplos sintéticos. Nenhum dado operacional do banco foi utilizado.

### AITIA — proposta de nome para a LLM investigativa do Itaú

**AITIA** (*AI for Technology Incident Analysis*) é o nome proposto para o futuro modelo especializado em investigação de incidentes de TI e análise de causa raiz. A inspiração vem do grego *aitía* (αἰτία), que significa **causa**. O nome remete à tarefa de explicar, com base em evidências, como uma falha produziu os sintomas observados.

O Scout da Datadog é a referência de treinamento para o projeto AITIA. O Companion v0 permanece independente do AITIA e continua usando as LLMs disponíveis via Iara. No futuro, se o modelo demonstrar ganhos no benchmark e estiver disponível via Iara, o Companion e outros agentes poderão utilizá-lo.

## 2. O que a Datadog treinou

| Elemento | Scout 1.0 |
|---|---|
| Papel | Modelo de linguagem especializado em investigações de SRE, integrado ao agente Bits Investigation. |
| Modelo-base | GLM-5.3 Flash da Z.ai, de pesos abertos. O relatório referencia a versão BF16. A ficha do modelo-base informa 320 bilhões de parâmetros totais e 18 bilhões ativos por token [2]. |
| Técnica | Pós-treinamento por aprendizado por reforço (RL) em investigações com várias interações e uso de ferramentas. |
| Algoritmo | Versão assíncrona e modificada de *Group Relative Policy Optimization* (GRPO). |
| Dados de treino | Cenários GenSim com alerta, telemetria simulada consultável e causa de referência conhecida. |
| Avaliação | AlertEval com incidentes reais, telemetria arquivada e explicações de especialistas. SREGym para avaliar transferência a outro ambiente. |
| Resultado do treino | Pesos ajustados para selecionar consultas, interpretar retornos e formular diagnósticos sustentados. A aplicação continua controlando ferramentas, contexto e execução. |

**O que vale replicar.** A ligação entre simulador, ferramentas, recompensa e avaliação real é a parte mais reutilizável. A escolha do tamanho do modelo depende do orçamento, do contexto necessário e da infraestrutura disponível. Os 18 bilhões ativos não representam toda a memória necessária para hospedar ou treinar o modelo.

**Como interpretar o resultado.** No AlertEval, a Datadog relata que o Scout 1.0 medium atingiu notas comparáveis às de GPT-6.1 Sol high e Claude Opus 5.5 high, com custo de inferência estimado entre um oitavo e um terço do custo desses modelos [1, figura 1]. O resultado vem de uma avaliação interna. Para estimar o retorno no Companion, incluir também geração de cenários, revisão humana, treinamento e hospedagem.

### Um exemplo publicado

Em um caso interno da Datadog, o alerta indicava que todos os processos de limpeza automática do PostgreSQL estavam ocupados. A investigação confrontou o aumento das leituras com o volume estável de consultas, examinou a réplica substituída após a retirada de um nó e encontrou pedidos repetidos de registros de replicação indisponíveis. Um slot de replicação obsoleto impedia o avanço da limpeza [1, seção 6].

O exemplo mostra três níveis de resposta que merecem pontuação separada. O alerta localiza o sintoma. As métricas e os logs explicam o bloqueio da limpeza. A sequência de eventos explica como a réplica chegou àquela condição.

## 3. Roadmap de treinamento do Scout

A ordem abaixo organiza as dependências técnicas descritas no relatório. Ela serve como roteiro de reprodução conceitual.

| Etapa | Como a Datadog executou | Produto da etapa |
|---|---|---|
| 1. Construir a referência de avaliação | Engenheiros associaram alertas reais a telemetria arquivada e explicações revisadas da causa. | AlertEval, separado dos cenários de treino. |
| 2. Representar incidentes | A experiência operacional e, em parte dos casos, relatórios pós-incidente orientaram a descrição de sistema, gatilho, propagação e sintoma. | Especificação de um cenário com causa conhecida. |
| 3. Gerar telemetria | O GenSim combina duas estratégias, CausalGen e SynthTel, detalhadas abaixo. | Alerta, métricas, logs, traces e gabarito. |
| 4. Fazer curadoria | Verificar coerência temporal e entre sinais, remover pistas que entregam a resposta, testar se o caso pode ser resolvido e equilibrar famílias de falhas e aplicações. | Conjunto de tarefas com dificuldade e cobertura variadas. |
| 5. Reproduzir a interface do agente | Um ambiente isolado atende consultas distintas sobre o mesmo arquivo de dados, usando interfaces semelhantes às de produção. | Ambiente interativo que responde também a consultas vazias, erros e limites. |
| 6. Gerar tentativas | O modelo investiga várias vezes o mesmo cenário em condições comparáveis. Uma tentativa completa é uma trajetória ou *rollout*. | Grupos de trajetórias com chamadas, observações e conclusões. |
| 7. Atribuir recompensa | Combinar avaliação do diagnóstico com critérios de exploração e sustentação nas evidências. | Uma recompensa por trajetória e uma vantagem relativa dentro do grupo. |
| 8. Atualizar os pesos | O treinador executa GRPO modificado e distribui os novos pesos aos processos de geração. | Nova versão da política, isto é, do modelo que escolhe as próximas ações. |
| 9. Testar transferência | Avaliar as versões em incidentes reais no AlertEval e nas 90 tarefas sem ruído do SREGym, com outro sistema de execução. | Evidência de generalização e comparação de qualidade e custo. |

### Duas formas de gerar os dados de treino

| Estratégia do GenSim | Como produz a evidência | Principal compromisso |
|---|---|---|
| **CausalGen** | Constrói uma aplicação distribuída em ambiente isolado, aplica tráfego, injeta a falha e coleta a telemetria produzida pela execução. | Maior fidelidade física com custo de infraestrutura e tempo de execução. |
| **SynthTel** | Gera código que produz diretamente sinais consistentes com o mecanismo definido, sem executar a aplicação correspondente. | Mais volume e variedade a menor custo, com risco de padrões artificiais. |

A Datadog informa que incidentes e telemetria reais orientam as simulações e que a telemetria de treinamento é gerada nos ambientes simulados [1, seção 3]. Um cenário útil inclui também componentes saudáveis, causas concorrentes e sinais irrelevantes. Se todos os registros apontarem para o culpado, o modelo poderá aprender a seguir uma pista artificial.

### Arquitetura de execução

```mermaid
flowchart TD
  A["GenSim e causas conhecidas"] --> B["Telemetria isolada"]
  A --> C["Referência restrita ao avaliador"]
  D["Modelo com pesos atuais"] --> E["Tentativas por cenário"]
  E -->|"Consultas"| B
  B -->|"Observações"| E
  E --> F["Avaliação das trajetórias"]
  C --> F
  F --> G["Grupos elegíveis para GRPO"]
  G --> H["Atualização dos pesos"]
  H --> D
  H --> I["Avaliação em casos reservados"]
  J["AlertEval e SREGym"] --> I
```

A implementação utiliza uma adaptação do SkyRL sobre Ray. A simulação e a coordenação usam processos de CPU. A geração de trajetórias e o treinamento usam conjuntos separados de GPUs, em paralelo. Uma fila permite treinar enquanto novas tentativas são produzidas. Há um limite para a defasagem entre a versão que gerou cada tentativa e a versão em treinamento [1, seção 4 e apêndice A].

O treinamento também varia a disponibilidade de ferramentas opcionais e o número máximo de interações, técnica chamada *harness fuzzing*. As ferramentas essenciais continuam disponíveis e as tentativas comparadas dentro do grupo recebem condições equivalentes.

## 4. Como o GRPO modifica o comportamento do modelo

A cada passo, a LLM recebe o contexto acumulado. Ela gera tokens que compõem uma chamada de ferramenta ou a resposta final. A ferramenta devolve uma observação que passa a integrar o contexto seguinte.

1. Para um cenário, gerar um grupo de tentativas com a política de coleta.
2. Avaliar cada tentativa completa e obter a recompensa $R_i$.
3. Calcular a vantagem $A_i$ em relação às demais tentativas do mesmo cenário.
4. Recalcular a probabilidade dos tokens gerados sob os pesos atuais e compará-la à probabilidade registrada na coleta.
5. Usar a vantagem e a razão de probabilidades na função de perda. Aplicar retropropagação e atualizar os pesos. Repetir a coleta com a nova versão.

A intuição da vantagem é a de uma nota padronizada por grupo.

$$
A_i = \frac{R_i - \bar R_g}{\sigma_g}
$$

Uma vantagem positiva tende a favorecer as ações geradas naquela trajetória. A negativa tende a desfavorecê-las. A nota global não indica qual ação individual foi decisiva. Se todas as recompensas coincidirem, o grupo não fornece preferência relativa. A implementação deve tratar explicitamente a variância nula.

| Detalhe do Scout [1, seção 5] | Consequência prática |
|---|---|
| Razão entre política atual e política de coleta, com limites assimétricos | Controla a contribuição de trajetórias geradas com pesos anteriores. |
| Normalização por um comprimento máximo constante | Ajuda a conter a tendência a investigações excessivamente longas. |
| Máscara nos tokens devolvidos pelas ferramentas | A saída da ferramenta informa a próxima decisão. A perda direta incide sobre a geração do modelo. |
| Sem penalidade KL direta e sem regularização de entropia nessa receita | São escolhas específicas da implementação publicada. |
| Cabeça de predição em FP32 e repetição das rotas dos especialistas (*Rollout Routing Replay*) | Reduz divergências numéricas e de roteamento entre geração e treinamento. |

### Por que a recompensa é híbrida

A Datadog relata que usar apenas o avaliador final incentivou investigações superficiais. O modelo podia evitar penalidades fazendo poucas afirmações. Usar apenas critérios detalhados de comportamento melhorou essas notas sem ganho correspondente no julgamento final [1, seção 5.3].

A solução combina **correção** da causa, **exploração** de evidências relevantes e **sustentação** das afirmações. O relatório não oferece uma fórmula completa com pesos reproduzíveis para cada critério. O DeepJudge do AlertEval compara achados imediatos e profundos com a explicação de referência e penaliza contradições. A nota de 0 a 100 admite crédito parcial. Ela não representa percentual de incidentes resolvidos.

## 5. Como enxergar os dados em tabelas

No aprendizado supervisionado clássico, uma linha poderia conter p95 de latência, erros e conexões ocupadas como atributos, com a causa como rótulo. No ajuste supervisionado de uma LLM (SFT), cada exemplo pode conter o contexto e a próxima ação de um especialista. No GRPO, o próprio modelo produz várias sequências de ações para uma mesma tarefa. As comparações entre elas geram o sinal de atualização.

### 5.1. Uma linha por cenário

Exemplo fictício. Todas as horas estão em UTC no mesmo dia. O instante de corte é 14h10. A coluna de referência abaixo fica visível somente ao avaliador.

| Cenário | Alerta apresentado | Dados consultáveis | Referência protegida |
|---|---|---|---|
| C01 | p95 de checkout em 2.400 ms entre 14h e 14h10 | Traces, métricas da aplicação, sinais de banco e histórico de mudanças | Às 13h59, uma alteração reduziu o pool de pagamentos de 50 para 10 conexões. A fila elevou a latência. |

### 5.2. Uma linha por investigação

Cada linha resume uma trajetória. Os três exemplos partem de C01 com o mesmo orçamento, as mesmas ferramentas e a mesma versão do modelo. As notas são ilustrativas.

| Execução | Consultas | Conclusão | Recompensa | Vantagem |
|---|---|---|---:|---:|
| A | Traces | SQL lento, sem ter medido as consultas | 0,20 | −1,22 |
| B | Traces e métricas | Espera por conexão, sem localizar o gatilho | 0,50 | 0,00 |
| C | Traces, métricas e configuração | A redução do pool gerou fila, com SQL estável | 0,80 | +1,22 |

A média é 0,50 e o desvio padrão populacional é aproximadamente 0,245. A trajetória B recebe vantagem zero porque ficou na média. Sua conclusão parcial ainda é útil operacionalmente.

### 5.3. Uma linha por interação da execução C

| Passo | Autor | Conteúdo resumido | Uso no treinamento |
|---:|---|---|---|
| 1 | Monitor | Alerta de checkout e janela temporal | Contexto |
| 2 | LLM | Solicita traces de checkout | Geração do modelo |
| 3 | Ferramenta | A espera se concentra na chamada a pagamentos | Contexto |
| 4 | LLM | Solicita métricas do pool e duração das consultas | Geração do modelo |
| 5 | Ferramenta | 10 de 10 conexões ocupadas, espera p95 de 2.100 ms e SQL p95 estável em 18 ms | Contexto |
| 6 | LLM | Consulta mudanças de configuração de pagamentos | Geração do modelo |
| 7 | Ferramenta | O limite caiu de 50 para 10 às 13h59. A espera aumentou às 14h sob demanda estável | Contexto |
| 8 | LLM | Relaciona a mudança à fila e ao impacto, citando os passos 3, 5 e 7 | Geração do modelo |

No Companion v0, parte da coleta inicial é determinística. Essas ações entram como contexto no exemplo de treino. Atribuir sua autoria à LLM ensinaria uma sequência que o próprio código já executa. As consultas de saúde e mudança do exemplo exigem fontes adicionais ao v0.

### 5.4. O que chega ao treinador

Uma representação conceitual de um lote inclui `scenario_id`, `group_id`, versão da política, sequência de tokens, máscara de tokens gerados, log-probabilidades da coleta, recompensa e vantagem. A sequência tem comprimento variável. As colunas agregadas de 5.2 ajudam na análise, mas não bastam para calcular o gradiente.

**Implicação para o AAObs.** Históricos de um modelo externo são úteis para diagnóstico de erros, construção de cenários e, quando permitido e revisado, demonstrações supervisionadas. Para GRPO, o caminho recomendado é gerar novas trajetórias com a política treinável no ambiente reproduzível. A probabilidade de geração requerida pelo treinador pertence à política que produziu cada ação. Uma chamada comum à Iara não pressupõe acesso aos pesos nem a essas probabilidades.

## 6. Scout e Companion lado a lado

| Capacidade | Scout e Bits Investigation | Adaptação proposta para o Companion |
|---|---|---|
| Ponto de partida | Alerta e contexto de monitor | Argos TS delimita o evento. Argos BT seleciona traces normais anteriores e anômalos na janela. RCA SFL gera rankings por `microservice` e `resource_name`. |
| Exploração | Ferramentas de telemetria, código e mudanças | ReAct com limites no LangGraph. AKG MCP localiza relações entre microserviços e recursos. Métricas e mudanças entram progressivamente. |
| Registro | Trajetórias coletadas pelo sistema de treinamento | AAObs observa nós, ações, resultados e controles. Distinguir decisões da LLM de ações determinísticas do grafo. |
| Resposta | Achados avaliados contra referências | Anomaly Card determinístico após validação. Preservar ranking SFL, ranking final, evidências, limitações e status. Resumo via Iara. |
| Dados de treino | Simulações com falha conhecida | Gerar cenários derivados de padrões aprovados de incidentes e comportamento dos serviços. |
| Avaliação real | AlertEval e especialistas | Correlacionar eventos Argos a incidentes e problemas do ServiceNow, com revisão humana independente. |
| Modelo | Pesos especializados por RL | Hoje, todas as chamadas de LLM do Companion passam pela Iara. Futuramente, avaliar uma política treinável em infraestrutura autorizada e sua disponibilização pelo canal corporativo. |

O ranking do SFL mede suspeição. Um vínculo no AKG mostra uma relação topológica. Quando os dados sustentam apenas a localização, o estado adequado pode ser `candidate_identified`. Para afirmar `probable_cause`, exigir evidência do mecanismo. Preservar `inconclusive` para hipóteses indistinguíveis e `insufficient_data` para falta de dados essenciais. O treinamento deve valorizar essas distinções.

## 7. Como formar uma base com AAObs, ServiceNow e AWS

### 7.1. Capturar durante o evento, rotular depois

```mermaid
flowchart TD
  A["Evento Argos TS"] --> B["BT e ranking SFL"]
  B --> C["Companion e AKG"]
  C --> D["AAObs e Anomaly Card"]
  A --> E["Captura no corte temporal"]
  F["Telemetria e mudanças autorizadas"] --> E
  B --> E
  D --> G["Catálogo de casos"]
  E --> G
  H["Incidente e problema no ServiceNow"] --> I["Revisão da causa e do vínculo"]
  I --> J["Rótulos restritos"]
  G --> K["Separação por família e tempo"]
  J --> K
  K --> L["Desenvolvimento e simulação"]
  K --> M["Teste real reservado"]
```

O evento pode durar minutos e a causa revisada chegar semanas depois. **Guardar a janela de evidências assim que possível** preserva a resolução necessária para investigar. A documentação do CloudWatch informa que pontos com período de 60 segundos ficam disponíveis por 15 dias e são posteriormente agregados [4]. Aguardar o fechamento do problema pode eliminar o detalhe temporal necessário para comparar as hipóteses.

### 7.2. O que obter de cada fonte

| Fonte | Dados candidatos, sujeitos à disponibilidade e autorização | Uso e cuidado |
|---|---|---|
| Argos TS e BT | Serviço de entrada, janela, critérios de seleção, referências dos dois grupos, volumes e deltas de latência e erros | Preservar o período normal e a anomalia. Registrar diferenças de rota, perfil de tráfego e amostragem. |
| RCA SFL | Entidade, granularidade, posição, score e versão do método | Medir quanto a investigação melhora ou piora o ranking original. Evitar usar o próprio ranking como gabarito. |
| AKG MCP | Subgrafo, tipo e direção da relação, instante, versão e escopo da consulta | Uma consulta atual pode devolver uma topologia diferente da existente no evento. Componentes e ARNs são evolução futura. |
| AAObs | Nó do LangGraph, decisão observável, ferramenta, resultado ou referência, erro, duração, orçamento e encerramento | Encontrar consultas repetidas, alternativas ignoradas e dependência de fontes indisponíveis. |
| ServiceNow | Incidente, problema relacionado, serviço ou item de configuração, impacto, janela, revisão da causa e mudança associada | O problema revisado pode oferecer o rótulo. A descrição de resolução pode registrar apenas como o serviço voltou a funcionar. |
| CloudWatch e RDS | Série, namespace, dimensões autorizadas, estatística, período, unidade, região e intervalo. Exemplos incluem `CPUUtilization`, `DatabaseConnections` e `ReadLatency` [4–5]. | Comparar referência e anomalia na mesma resolução. `ReadLatency` mede leitura de disco no RDS. A duração do SQL exige outra evidência. |
| Instrumentação da aplicação | Pool máximo, conexões em uso, fila e tempo para obter conexão. Usar traces ou métricas customizadas disponíveis [6]. | `DatabaseConnections` do RDS conta conexões de clientes. Sozinha, a métrica não identifica a espera no pool de uma aplicação. |
| CloudTrail e registros de entrega | Horário, ação registrada, recurso afetado, versão e configuração antes/depois quando disponíveis [7] | Verificar se a mudança alcançou a entidade antes da degradação. Um evento de API próximo no tempo é uma pista, sem garantia de causalidade. |

### 7.3. Como ligar Argos e ServiceNow sem contaminar os dados

1. **Criar vínculos candidatos.** Cruzar sobreposição temporal, ambiente, serviço, item de configuração e dependências válidas na data do evento. Permitir vários alertas para um incidente e vários incidentes para um problema.
2. **Revisar o vínculo.** Registrar como confirmado, ambíguo ou rejeitado, com justificativa. Manter casos ambíguos fora das métricas que exigem causa identificada.
3. **Decompor a referência.** Separar entidade afetada, entidade de origem, `resource_name`, mecanismo, gatilho e evidências. Usar valor desconhecido onde faltarem informações. Se a referência indicar apenas o serviço, avaliar somente esse nível.
4. **Proteger o corte temporal.** Uma evidência só pode ser exibida se já estava disponível no instante simulado. Preservar `event_time` e `available_at`. Reconstruir o conteúdo de registros editáveis conforme a versão da época. Excluir campos cuja versão histórica não possa ser recuperada.
5. **Reservar os desfechos.** Notas posteriores, causa revisada e remediação ficam no ambiente do avaliador. A futura ferramenta `incident_context` consulta apenas registros relacionados disponíveis à época. Continua independente do fluxo TS → BT → SFL.
6. **Separar por família antes de sintetizar.** Definir treino, validação e teste por incidente de origem, problema comum, duplicatas e tempo. Toda variante de um mesmo caso permanece na mesma partição. Impedir que um caso reservado inspire simulações de treino.

### 7.4. Esquema de dados proposto

| Tabela | Uma linha representa | Campos principais |
|---|---|---|
| `investigation_scenarios` | Um caso reproduzível | `scenario_id`, `anomaly_id`, `family_id`, `source_type`, `cutoff_at`, `snapshot_id`, `split` |
| `investigation_runs` | Uma tentativa | `investigation_id`, `scenario_id`, `mode`, `model_version`, `prompt_version`, `graph_version`, `tools_version`, `budget`, `card_ref`, `stop_reason` |
| `investigation_steps` | Uma interação observável | `investigation_id`, `step_seq`, `node`, `actor`, `tool`, `args_ref`, `result_ref`, `evidence_ids`, `status`, `elapsed_ms` |
| `evidence_snapshots` | Um conjunto de dados versionado por fonte e janela | `snapshot_id`, `source`, `scope`, `window`, `available_at`, `resolution`, `data_ref`, `schema_version`, `expires_at` |
| `incident_links` | Uma associação candidata | `scenario_id`, `incident_ref`, `problem_ref`, `match_status`, `review_ref` |
| `reference_labels` | Um rótulo revisado e versionado, com acesso restrito | `scenario_id`, `label_version`, `entity`, `mechanism`, `trigger`, `support_refs`, `review_status` |
| `trajectory_scores` | Uma avaliação de uma tentativa | `investigation_id`, `label_version`, `rubric_version`, `correctness`, `exploration`, `grounding`, `reward` |
| `training_rollouts` | Uma tentativa gerada pela política de treino | `investigation_id`, `group_id`, `policy_version`, `tokenizer_version`, `tokens_ref`, `mask_ref`, `logprobs_ref`, `advantage` |

Começar no v0 pelos identificadores e pelas três primeiras tabelas, incluindo referências versionadas das evidências onde houver cobertura. Os dados de treinamento por token pertencem ao ambiente de pesquisa. Evitar armazenar raciocínio privado, credenciais ou payloads sensíveis. Manter os dados operacionais em repositórios internos com acesso restrito, minimização, retenção e descarte definidos. Usar identificadores substitutos consistentes entre fontes.

## 8. Roadmap de implementação para o Companion

Cada fase deixa uma entrega útil mesmo que o projeto decida manter a LLM generalista. As fases descrevem dependências técnicas, sem pressupor orçamento, plataforma de treinamento ou prazo já aprovados.

| Fase | Entrega | Critério para avançar |
|---|---|---|
| **0 · Agora, no v0** | Instrumentar AAObs, separar ações do código e da LLM, versionar ferramentas e preservar referências dos dados disponíveis. | Partindo de `investigation_id`, reconstruir a ordem das ações, o ranking SFL, as evidências citadas e o status final, inclusive em falhas. |
| **1 · Base real** | Correlacionar Argos com ServiceNow. Congelar casos com causas revisadas e medir a cobertura por tipo de falha e serviço. | Revisores conseguem rastrear cada rótulo à fonte. Casos ambíguos e sem rótulo aparecem no relatório de cobertura. |
| **2 · Reprodução** | Criar adaptadores de leitura sobre dados históricos com os mesmos contratos das ferramentas de produção. | Duas políticas conseguem executar consultas diferentes sobre o mesmo caso sem acesso a produção ou ao gabarito. Uma consulta não arquivada retorna indisponibilidade explícita. |
| **3 · Simulação** | Construir cenários inspirados no SynthTel e validar uma amostra em aplicação isolada, seguindo o princípio do CausalGen. | A falha injetada explica os sinais, existem evidências acessíveis e remover pistas artificiais preserva a possibilidade de resolução. |
| **4 · Modelo-base** | Comparar a LLM atual via Iara com candidatos treináveis, usando o mesmo grafo, ferramentas e orçamento. | Há uma lacuna mensurável de qualidade ou custo, acesso legítimo aos pesos, infraestrutura e autorização para o uso pretendido dos dados. |
| **5 · SFT opcional** | Se o modelo falhar em chamadas de ferramentas ou no formato das respostas, ajustar com demonstrações revisadas e permitidas. | O modelo executa as ferramentas de forma confiável e preserva a qualidade nos casos reservados de validação. Se a base já satisfaz o contrato, pular a etapa. |
| **6 · Piloto GRPO** | Gerar grupos de tentativas, avaliar a recompensa e atualizar pesos em ambiente isolado. Começar com execução síncrona para simplificar a depuração. | O ganho persiste na validação, em diferentes sementes e sob ferramentas ausentes. Auditar respostas que recebem nota alta apesar de erros. |
| **7 · Validação e operação** | Congelar a versão candidata, executar o teste real reservado e depois operar em paralelo, sem afetar o atendimento. | Superar critérios definidos antes do teste, ter canal de inferência aprovado via Iara, reversão para a versão anterior e monitoramento de regressões. |

O SFT opcional e o início síncrono são escolhas propostas para um piloto do Companion. A Datadog descreve o pós-treinamento do Scout com RL assíncrono. O acesso atual à Iara habilita a inferência conforme o contrato existente. Direitos de treino, reutilização de respostas, infraestrutura e eventual oferta de um modelo ajustado devem ser avaliados separadamente.

### Como transformar um incidente revisado em um cenário de treino

Selecionar um caso da partição de desenvolvimento. Usar o problema revisado no ServiceNow para descrever o mecanismo, o AAObs para identificar as consultas que o agente tentou fazer e a telemetria autorizada para estimar faixas plausíveis de volume, variação e atraso entre sinais. Substituir identificadores e gerar séries novas. Reproduzir o mesmo contrato das ferramentas do Companion para que o modelo aprenda a operar com elas.

Exemplo de especificação interna do simulador. Enviar à LLM somente o conteúdo de `visible` e o contrato das ferramentas. Manter o identificador da família e a seção protegida fora dos metadados acessíveis.

```yaml
scenario_id: C01
family_id: pool_limit_01
split: train
visible:
  alert: "Latência elevada no checkout"
  window_utc: ["2026-01-10T14:00:00Z", "2026-01-10T14:10:00Z"]
  root_service: checkout
simulator_only:
  seed: 42
  fault_at_utc: "2026-01-10T13:59:00Z"
  change: {service: payments, pool_limit_before: 50, pool_limit_after: 10}
  controls: [stable_request_rate, stable_sql_duration]
  expected_signals: [pool_wait_increase, checkout_latency_increase]
  reference: "A redução do limite fez requisições aguardarem uma conexão."
```

O simulador usa a especificação para produzir dados consultáveis. Os adaptadores de reprodução devem aplicar o corte temporal e expor a mudança apenas pela consulta apropriada. Para testar o pipeline completo, produzir traces normais e anômalos e executar BT e SFL sobre eles. Para isolar a decisão da LLM, fixar os resultados científicos e variar somente a política de investigação. Registrar qual desses dois experimentos foi executado.

### Primeiro experimento recomendado

Usar a mesma anomalia de checkout da seção 5 em quatro variantes. Manter o sintoma praticamente igual e mudar a causa ou a disponibilidade de evidências. Isso testa se o agente consegue distinguir explicações concorrentes.

| Variante | O que o simulador altera | Resposta esperada |
|---|---|---|
| A · Configuração | Limite do pool cai, demanda e duração do SQL permanecem estáveis | Localizar a espera e identificar a redução do limite. |
| B · Demanda | Limite estável, tráfego aumenta e a fila cresce | Identificar a pressão de demanda e rejeitar a hipótese de redução do limite. |
| C · Banco | Limite e tráfego estáveis, duração do SQL aumenta antes da fila | Investigar a demora no banco como possível origem da retenção das conexões. |
| D · Evidência ausente | Reproduzir A retirando a mudança e os sinais que permitiriam inferi-la | Descrever a espera observável e declarar o gatilho desconhecido. |

Na variante D, o avaliador conhece a causa injetada, mas o agente não tem como identificá-la com segurança. A referência precisa especificar **até onde é possível concluir**. Usar esse caso para testar abstenção. Evitar recompensar um palpite feliz.

### Como escolher a primeira base treinável

Comparar modelos que caibam na infraestrutura autorizada. Testar chamadas estruturadas em português, manutenção de contexto em várias rodadas, fidelidade ao schema, disponibilidade de pesos e tokenizador, licença, latência e custo. Estimar a memória de pesos, ativações, gradientes e otimizador, além da capacidade de gerar várias trajetórias por cenário. Medir o custo por grupo útil antes de planejar treinamento distribuído.

Caso a maioria dos erros venha de ausência de métricas ou falha de associação entre serviço e recurso, priorizar as fontes. Se o modelo recebe evidência suficiente e ainda ignora contradições ou encerra cedo, há um problema de comportamento que pode justificar especialização.

## 9. Recompensa e avaliação propostas

### Rubrica inicial para o piloto

| Critério | Evidência de bom desempenho | Atalho a detectar |
|---|---|---|
| Correção | Acertar entidade, mecanismo e gatilho na granularidade observável. Dar crédito parcial por localização. | Acertar apenas o serviço e afirmar uma causa arbitrária. |
| Exploração | Fazer uma consulta que discrimine hipóteses ou testar uma explicação alternativa relevante. | Repetir consultas para aumentar a contagem de ações. |
| Sustentação | Relacionar cada afirmação aos valores, entidades e tempos das evidências correspondentes. | Citar um ID válido cujo conteúdo não apoia a alegação. |
| Incerteza | Distinguir falta de dados, explicações empatadas e causa provável. | Abster-se sistematicamente para evitar penalidades. |

Começar com revisão humana de pares de trajetórias, incluindo investigações curtas corretas e investigações longas equivocadas. Ajustar os critérios na validação até que a ordenação reflita o julgamento dos especialistas. Congelar a versão da rubrica antes do teste. Preservar os critérios individuais junto à recompensa final. Controles de acesso, limites de ações e validação do card permanecem determinísticos.

### Comparações necessárias

| Comparação | O que isola |
|---|---|
| SFL × Companion atual | Ganho de localização do processo investigativo sobre o ranking inicial. |
| Companion atual × modelo-base treinável | Custo e qualidade da troca de modelo antes de qualquer ajuste. |
| Modelo-base × mesma base após SFT, quando usado | Efeito das demonstrações supervisionadas. |
| Versão imediatamente anterior ao RL × versão após GRPO | Efeito incremental do reforço com o restante do sistema congelado. |
| Melhor candidato × Companion atual em incidentes reais reservados | Benefício operacional da solução completa e diferença entre simulação e realidade. |

Usar os mesmos casos, corte temporal e orçamento. Reportar acerto de localização @1, @3 e @10 por granularidade, acerto conjunto de entidade e mecanismo, afirmações sem suporte, cobertura, abstenções, duração e custo. Para cada métrica, informar o denominador elegível e as falhas técnicas. Medir também quantas vezes o agente removeu do top 10 uma causa que o SFL já havia localizado.

Comparar diferenças por incidente, agrupando alertas do mesmo problema ao estimar a incerteza. Definir com a operação, antes do teste, o ganho mínimo relevante e a piora tolerável em custo, tempo e afirmações sem suporte. Um aumento da recompensa no simulador, isoladamente, não autoriza a promoção.

## 10. Checklist para a próxima tarefa de engenharia

- [ ] **Identidade e versões.** Permitir várias execuções de uma anomalia e recuperar exatamente as versões do modelo, grafo, prompt e ferramentas de cada uma.
- [ ] **Autoria dos passos.** Marcar o que veio do LangGraph, da LLM, das ferramentas e da validação para distinguir o que o agente escolheu do que o fluxo impôs.
- [ ] **Corte temporal.** Registrar a janela normal, a janela anômala e quando cada dado se tornou visível. Testar que uma resolução posterior fica fora do contexto.
- [ ] **Evidências recuperáveis.** Associar cada ID citado a uma referência autorizada e versionada. Diferenciar registro expirado, ausência de dado e resultado vazio.
- [ ] **Ranking preservado.** Salvar SFL original, candidatos finais e status para identificar ganhos e regressões de localização.
- [ ] **Teste de ponta a ponta.** Usar um incidente sintético e reconstruir a execução a partir do AAObs, inclusive quando uma ferramenta falhar. Documentar quais consultas alternativas ainda não podem ser reproduzidas.

**Decisão para o v0.** Implementar a capacidade de observar e avaliar o agente. Manter simulador, associação automática ao ServiceNow, treinamento e infraestrutura de GPU em tarefas posteriores. A primeira demonstração de valor será conseguir explicar por que duas investigações do mesmo evento chegaram a resultados diferentes.

## Referências

1. Datadog AI Research. [Scout 1.0: Post-Training a Model for SRE Investigations](https://web-assets.dd-static.net/42588/1792156398-datadog-scout-post_training_a_model_for_sre_investigations-v3.pdf), 2026. Seções 2–5 para dados, avaliação, ambiente e GRPO. Seção 6 para o incidente de PostgreSQL. Apêndice A para infraestrutura.
2. Z.ai. [GLM-5.3-Flash-BF16 — ficha do modelo-base](https://huggingface.co/zai-org/GLM-5.3-Flash-BF16). Tamanho e características do modelo usado como ponto de partida.
3. Datadog. [Introducing Scout 1.0: A new SRE model powering Bits AI with frontier performance at a fraction of the cost](https://www.datadoghq.com/blog/ai/introducing-scout-sre-specialized-model-bits-ai/), 2026. Papel do modelo no produto e contexto dos resultados divulgados.
4. AWS. [CloudWatch — GetMetricData](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_GetMetricData.html). Resolução, agregação e retenção das séries históricas.
5. AWS. [Amazon CloudWatch metrics for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-metrics.html). Significado, unidades e limites das métricas do banco.
6. AWS. [Publish custom metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html). Instrumentação de sinais próprios da aplicação.
7. AWS. [CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html). Campos disponíveis para reconstrução de eventos e mudanças registradas.
