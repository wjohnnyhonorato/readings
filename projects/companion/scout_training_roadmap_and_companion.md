# Scout 1.0 como referência para o treinamento independente do AITIA

**20 de dezembro de 2026** · Guia de modelagem para ciência de dados e engenharia de AIOps

[Arquitetura do Companion v0](./companion_architecture_rev.md) · [Comparativo com Bits AI e Devin Oncall](./bits_ai_devin_oncall_companion_comparative.md) · [Relatório técnico do Scout](https://web-assets.dd-static.net/42588/1792156398-datadog-scout-post_training_a_model_for_sre_investigations-v3.pdf)

## 1. Decisão de arquitetura

**O AITIA pode começar em paralelo ao Companion.** A equipe pode selecionar problemas revisados no ServiceNow, caracterizar os sinais com telemetria de infraestrutura e criar um ambiente isolado onde o próprio modelo investigue falhas conhecidas. O primeiro experimento deve funcionar sem o Companion em produção, sem registros do AAObs e sem depender de eventos Argos.

| Frente | Ponto de partida | Primeira entrega independente |
|---|---|---|
| **AITIA · pesquisa e treinamento** | Incidentes, problemas, análises pós-incidente e telemetria operacional autorizada | Um cenário com causa conhecida, ferramentas consultáveis, trajetórias geradas pelo modelo e um avaliador. |
| **Companion · produto de AIOps** | Argos TS, Argos BT, RCA SFL, AKG MCP, AAObs e LLM via Iara | Investigação governada e Anomaly Card, com a LLM disponível no v0. |
| **Integração futura · opcional** | Contratos de ferramentas, evidências e saída compatíveis | Comparar o AITIA com a LLM do ciclo ReAct nas mesmas condições, quando ambos estiverem disponíveis. |

Para iniciar o projeto do modelo, ir diretamente às [fontes de dados](#7-dados-operacionais-para-o-aitia), ao [roadmap independente](#8-roadmap-independente-do-aitia) e ao [checklist](#10-checklist-de-implementação).

Neste documento, **LLM própria** significa partir de um modelo pré-treinado com licença compatível, adaptar seus pesos ou adaptadores e controlar o versionamento e a avaliação. O pré-treinamento de um modelo fundacional do zero fica fora dessa proposta.

As seções 2 a 4 descrevem o trabalho publicado pela Datadog [1–3]. A seção 5 é didática. As demais apresentam uma proposta para o Itaú. Todos os exemplos são sintéticos. A disponibilidade, a qualidade e a autorização de uso das fontes internas precisam ser verificadas.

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

**Como interpretar o resultado.** No AlertEval, a Datadog relata que o Scout 1.0 medium atingiu notas comparáveis às de GPT-6.1 Sol high e Claude Opus 5.5 high, com custo de inferência estimado entre um oitavo e um terço do custo desses modelos [1, figura 1]. O resultado vem de uma avaliação interna. Para estimar o retorno do AITIA, incluir também geração de cenários, revisão humana, treinamento e hospedagem.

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

## 6. Como aplicar o método do Scout ao AITIA

O ponto central da separação está na origem das trajetórias. No Scout, o ambiente responde às consultas de cada tentativa e o modelo gera as ações. A Datadog usou o GenSim para treinamento e reservou incidentes reais do AlertEval para avaliação [1, seções 2–4]. No AITIA, o ambiente de pesquisa pode cumprir esse papel desde o primeiro dia.

| Capacidade | AITIA independente | Contribuição futura do Companion |
|---|---|---|
| Início da investigação | Alerta histórico, sintético ou reconstruído de um incidente. | Janela do Argos TS, grupos de traces do BT e candidatos do RCA SFL. |
| Ferramentas | Adaptadores locais consultam telemetria e topologias congeladas ou geradas. | Contratos reais, distribuição de erros, orçamentos e relações consultadas no AKG. |
| Trajetórias | O modelo-base faz tentativas em um executor de pesquisa. O treinador registra ações, observações e versões. | O AAObs revela consultas repetidas, hipóteses ignoradas e lacunas que podem inspirar novos cenários. |
| Referência | Falha conhecida na simulação ou causa revisada por especialistas no teste real. | O Anomaly Card pode ser avaliado contra a referência independente. Seu diagnóstico é uma previsão. |
| Avaliação | Mesma base antes e depois do ajuste, com ferramentas, orçamento e casos idênticos. | Comparação do ciclo ReAct com o modelo generalista e com o AITIA via Iara. |

### Arquitetura do ambiente de pesquisa

```mermaid
flowchart TD
  A["Problemas e análises pós-incidente"] --> C["Casos revisados por família"]
  B["Telemetria e topologia autorizadas"] --> C
  C --> D["Partição de desenvolvimento"]
  C --> E["Incidentes reais reservados"]
  D --> F["Simulador e ferramentas locais"]
  F -->|"Alerta e observações"| G["Modelo treinável"]
  G -->|"Consultas"| F
  F -->|"Causa oculta do modelo"| H["Avaliador de treino"]
  G -->|"Trajetórias"| H
  H --> I["GRPO"]
  I -->|"Pesos atualizados"| G
  I --> J["Versão congelada do AITIA"]
  J --> K["Avaliação independente"]
  E --> K
```

**Requisitos do treinamento.** O treinamento requer um modelo com pesos ajustáveis, infraestrutura autorizada, ferramentas que respondam às escolhas do modelo e um sinal de recompensa verificável. O executor de pesquisa conduz o ciclo de consultas e devolve os resultados ao modelo. Pode ser pequeno e operar integralmente sobre dados locais isolados.

**Compatibilidade futura.** Versionar nomes, parâmetros, unidades, erros e schemas das ferramentas. Definir uma resposta com entidade, mecanismo, evidências, limitações e status. Um adaptador poderá traduzir essa resposta para a proposta de diagnóstico do Companion. O agente continuará responsável por controlar o orçamento, validar evidências e construir o Anomaly Card. A Datadog reproduziu no treino as interfaces do Bits e variou ferramentas opcionais e limites de interação [1, seções 4.1 e 5.4].

O ranking do SFL mede suspeição. Um vínculo no AKG mostra uma relação topológica. Quando os dados sustentam apenas a localização, o estado adequado pode ser `candidate_identified`. Para afirmar `probable_cause`, exigir evidência do mecanismo. Preservar `inconclusive` para hipóteses indistinguíveis e `insufficient_data` para falta de dados essenciais. O treinamento deve valorizar essas distinções.

## 7. Dados operacionais para o AITIA

### 7.1. Como começar com o histórico disponível

Começar pela gestão de problemas do ServiceNow e pelas análises pós-incidente. Selecionar uma família de falhas frequente e bem explicada pelos responsáveis. Recuperar o alerta original e os sinais de aplicação e infraestrutura quando existirem. A qualidade do material determina seu uso.

| Material disponível | Caminho viável | Limite da conclusão |
|---|---|---|
| Causa revisada e telemetria histórica suficiente | Congelar as fontes e reproduzir consultas. Reservar famílias de incidentes reais para o teste final antes de criar variantes. | A avaliação mede o que era possível concluir com os dados visíveis no corte temporal. |
| Causa revisada, mas telemetria expirada ou parcial | Descrever a cadeia causal, calibrar faixas com dados de desenvolvimento comparáveis e gerar telemetria sintética. | Classificar como simulação inspirada em incidente real. Excluir do teste de reprodução histórica fiel. |
| Telemetria sem causa confirmada | Estimar comportamento normal, sazonalidade, ruído e cobertura. Solicitar revisão se o caso for relevante. | Evitar usá-la como rótulo positivo de causa. |
| Somente alerta e anotação de recuperação | Catalogar o sintoma e buscar o problema associado. | Uma reinicialização bem-sucedida, por exemplo, não identifica sozinha o mecanismo da falha. |

O GenSim permite construir uma simulação mesmo quando a telemetria original expirou [1, seção 3]. Se o histórico real for insuficiente para avaliar a transferência, iniciar em paralelo a captura prospectiva pelos monitores existentes. Até haver casos reais independentes, relatar apenas resultados de simulação.

**Para novos eventos**, acionar a captura pelo alerta de infraestrutura, aplicação ou observabilidade já disponível. Preservar a janela anterior, o intervalo da degradação e, separadamente, a recuperação. Associar o rótulo revisado quando o problema for encerrado.

O evento pode durar minutos, e a causa revisada pode chegar semanas depois. **Guardar a janela de evidências assim que possível** preserva a resolução necessária para investigar. A documentação do CloudWatch informa que pontos com período de 60 segundos ficam disponíveis por 15 dias e são posteriormente agregados [4]. Aguardar o fechamento do problema pode eliminar o detalhe temporal necessário para comparar as hipóteses.

### 7.2. O que obter de cada fonte

| Fonte | Dados candidatos, sujeitos à disponibilidade e autorização | Uso e cuidado |
|---|---|---|
| ServiceNow · incidentes e problemas | Incidente, problema relacionado, serviço ou item de configuração, impacto, janela, revisão da causa e mudança associada | O problema revisado pode oferecer o rótulo. A descrição de resolução pode registrar apenas como o serviço voltou a funcionar. |
| Análises pós-incidente e procedimentos operacionais | Cronologia, gatilho, propagação, hipóteses descartadas e testes realizados | Descrever o mecanismo e revisar o que seria observável. Manter causa e ações posteriores fora da entrada do modelo. |
| APM, traces e logs, inclusive Datadog quando disponível | Serviço, operação, dependência, duração, erro, volume, identificadores substitutos e instantes | Reconstruir propagação, contrastar componentes saudáveis e degradados e verificar a amostragem. Remover dados sensíveis dos registros. |
| CloudWatch e RDS | Série, namespace, dimensões autorizadas, estatística, período, unidade, região e intervalo. Exemplos incluem `CPUUtilization`, `DatabaseConnections` e `ReadLatency` [4–5]. | Comparar referência e anomalia na mesma resolução. `ReadLatency` mede leitura de disco no RDS. A duração do SQL exige outra evidência. |
| Instrumentação da aplicação | Pool máximo, conexões em uso, fila e tempo para obter conexão. Usar traces ou métricas customizadas disponíveis [6]. | `DatabaseConnections` do RDS conta conexões de clientes. Sozinha, a métrica não identifica a espera no pool de uma aplicação. |
| CloudTrail e registros de entrega | Horário, ação registrada, recurso afetado, versão e configuração antes/depois quando disponíveis [7] | Verificar se a mudança alcançou a entidade antes da degradação. Um evento de API próximo no tempo é uma pista, sem garantia de causalidade. |
| Topologia de serviços | Dependências inferidas de traces ou recuperadas de um inventário válido na data do incidente | Quando a topologia histórica faltar, usar uma topologia sintética declarada e limitar a avaliação ao simulador. |

**Fontes complementares.** Se já estiverem disponíveis separadamente, Argos, RCA SFL e AKG podem enriquecer o laboratório antes da entrada do Companion em produção. O AAObs entra quando houver execuções autorizadas para análise.

| Fonte | Dados adicionais | Utilidade |
|---|---|---|
| Argos TS e BT | Serviço de entrada, janela, critérios de seleção, referências dos dois grupos, volumes e deltas de latência e erros | Preservar o período normal e a anomalia. Registrar diferenças de rota, perfil de tráfego e amostragem. |
| RCA SFL | Entidade, granularidade, posição, score e versão do método | Medir quanto a investigação melhora ou piora o ranking original. Evitar usar o próprio ranking como gabarito. |
| AKG MCP | Subgrafo, tipo e direção da relação, instante, versão e escopo da consulta | Uma consulta atual pode devolver uma topologia diferente da existente no evento. Componentes e ARNs são evolução futura. |
| AAObs | Nó do LangGraph, decisão observável, ferramenta, resultado ou referência, erro, duração, orçamento e encerramento | Encontrar consultas repetidas, alternativas ignoradas e dependência de fontes indisponíveis. |

### 7.3. Como vincular alertas e registros do ServiceNow

1. **Criar vínculos candidatos.** Cruzar sobreposição temporal, ambiente, serviço, item de configuração e dependências válidas na data do evento. Permitir vários alertas para um incidente e vários incidentes para um problema. Usar o identificador do monitor ou do incidente como origem quando não houver evento Argos.
2. **Revisar o vínculo.** Registrar como confirmado, ambíguo ou rejeitado, com justificativa. Manter casos ambíguos fora das métricas que exigem causa identificada.
3. **Decompor a referência.** Separar entidade afetada, entidade de origem, `resource_name`, mecanismo, gatilho e evidências. Usar valor desconhecido onde faltarem informações. Se a referência indicar apenas o serviço, avaliar somente esse nível.
4. **Proteger o corte temporal.** Uma evidência só pode ser exibida se já estava disponível no instante simulado. Preservar `event_time` e `available_at`. Reconstruir o conteúdo de registros editáveis conforme a versão da época. Excluir campos cuja versão histórica não possa ser recuperada.
5. **Reservar os desfechos.** Notas posteriores, causa revisada e remediação ficam no ambiente do avaliador. A futura ferramenta `incident_context` consulta apenas registros relacionados disponíveis à época. Continua independente do fluxo TS → BT → SFL.
6. **Separar por família antes de sintetizar.** Definir treino, validação e teste por incidente de origem, problema comum, duplicatas e tempo. Toda variante de um mesmo caso permanece na mesma partição. Impedir que um caso reservado inspire simulações de treino.

### 7.4. Esquema de dados proposto

| Tabela | Uma linha representa | Campos principais |
|---|---|---|
| `investigation_scenarios` | Um caso reproduzível | `scenario_id`, `origin_ref`, `family_id`, `source_type`, `cutoff_at`, `snapshot_id`, `split`, `anomaly_id` opcional |
| `investigation_runs` | Uma tentativa | `investigation_id`, `scenario_id`, `mode`, `model_version`, `prompt_version`, `runner_version`, `tools_version`, `budget`, `diagnosis_ref`, `stop_reason` |
| `investigation_steps` | Uma interação observável | `investigation_id`, `step_seq`, `actor`, `tool`, `args_ref`, `result_ref`, `evidence_ids`, `status`, `elapsed_ms` |
| `evidence_snapshots` | Um conjunto de dados versionado por fonte e janela | `snapshot_id`, `source`, `scope`, `window`, `available_at`, `resolution`, `data_ref`, `schema_version`, `expires_at` |
| `incident_links` | Uma associação candidata | `scenario_id`, `incident_ref`, `problem_ref`, `match_status`, `review_ref` |
| `reference_labels` | Um rótulo revisado e versionado, com acesso restrito | `scenario_id`, `label_version`, `entity`, `mechanism`, `trigger`, `support_refs`, `review_status` |
| `trajectory_scores` | Uma avaliação de uma tentativa | `investigation_id`, `label_version`, `rubric_version`, `correctness`, `exploration`, `grounding`, `reward` |
| `training_rollouts` | Uma tentativa gerada pela política de treino | `investigation_id`, `group_id`, `policy_version`, `tokenizer_version`, `tokens_ref`, `mask_ref`, `logprobs_ref`, `advantage` |

O laboratório gera `scenario_id` e `investigation_id`. Em `origin_ref`, guardar uma referência pseudonimizada à origem ou à especificação sintética. O conjunto de tabelas pode começar com arquivos locais versionados em ambiente autorizado. Ao importar uma execução do Companion, preservar também `graph_version`, `node`, `anomaly_id` e `card_ref` quando existirem.

Os dados de treinamento por token pertencem ao ambiente de pesquisa. Evitar armazenar raciocínio privado, credenciais ou payloads sensíveis. Manter os dados operacionais em repositórios internos com acesso restrito, minimização, retenção e descarte definidos. Usar identificadores substitutos consistentes entre fontes. Validar separadamente permissões de consulta, criação de derivados, treinamento e avaliação. Manter exemplos e documentação pública integralmente sintéticos.

## 8. Roadmap independente do AITIA

O calendário abaixo é ilustrativo para uma prova de viabilidade de seis meses. O avanço depende de acesso aos dados, revisão de especialistas, infraestrutura e resultados. O cronograma do Companion pode seguir em paralelo.

| Período | Entrega do AITIA | Critério para avançar |
|---|---|---|
| **Mês 1 · Inventário e referência** | Selecionar problemas do ServiceNow e análises pós-incidente, verificar permissões, classificar mecanismos e reservar casos por família e período. | Cada rótulo tem origem e granularidade conhecidas. Medir a cobertura de telemetria e registrar lacunas que exigem captura prospectiva. |
| **Mês 2 · Simulador** | Caracterizar sinais de desenvolvimento e implementar um gerador inspirado no SynthTel. Validar uma amostra em aplicação isolada, seguindo o princípio do CausalGen. | A falha introduzida explica os sinais. Variar o gatilho ou remover uma evidência muda a resposta esperada. |
| **Mês 3 · Ambiente interativo** | Criar ferramentas locais e comparar modelos-base com o mesmo conjunto de casos. | Duas tentativas consultam fontes em ordens diferentes sobre o mesmo cenário, sem acesso à produção ou ao gabarito. |
| **Mês 4 · Avaliação e recompensa** | Revisar pares de trajetórias e calibrar a rubrica com especialistas. Testar a falta de dados e o uso de pistas artificiais. | A rubrica favorece a explicação apoiada por evidências e penaliza conclusões indevidas. Registrar a concordância com revisores. |
| **Mês 5 · Piloto de ajuste** | Usar SFT somente se houver falhas de formato ou uso de ferramentas e demonstrações autorizadas. Gerar trajetórias novas com a política treinável e executar um piloto GRPO síncrono. | O ganho na validação persiste com diferentes sementes e ferramentas opcionais ausentes. Analisar casos com notas altas e diagnósticos incorretos. |
| **Mês 6 · Teste independente** | Congelar o candidato e compará-lo com a base original e uma referência generalista autorizada nos casos reais reservados. | Documentar ganho, regressões, custo e incerteza. Se os casos reais forem insuficientes, declarar a transferência ainda não demonstrada. |

### Ferramentas do laboratório

As interfaces abaixo são propostas para o simulador. Cada consulta recebe um escopo autorizado e uma janela temporal. Os resultados incluem identificadores de evidência, fonte, unidade e cobertura. Uma fonte indisponível deve ser distinguível de uma consulta sem ocorrências.

| Interface proposta | Pergunta que ajuda a responder |
|---|---|
| `get_metrics` | Quando o sinal mudou em relação ao comportamento normal? |
| `get_traces` | Em qual serviço, operação ou dependência o tempo se concentrou? |
| `get_logs` | Há erros ou eventos compatíveis com o mecanismo investigado? |
| `get_topology` | Quais dependências faziam parte do caminho afetado? |
| `get_resource_health` | O recurso apresentou fila, saturação ou indisponibilidade na janela? |
| `get_recent_changes` | Alguma mudança relevante precedeu a degradação e atingiu a entidade? |

O SFT opcional e o início síncrono são escolhas propostas para o piloto do AITIA. A Datadog descreve o pós-treinamento do Scout com RL assíncrono. O acesso atual à Iara habilita a inferência conforme o contrato existente. Direitos de treino, reutilização de respostas, infraestrutura e eventual oferta de um modelo ajustado devem ser avaliados separadamente.

### Como transformar um incidente revisado em um cenário de treino

Selecionar um caso da partição de desenvolvimento. Usar a causa revisada no ServiceNow para especificar o mecanismo e a telemetria autorizada para estimar volume, variação e atraso entre sinais. Pedir ao especialista que indique quais consultas discriminariam as hipóteses concorrentes. Substituir identificadores e gerar séries novas. O modelo escolhe a ordem das consultas durante cada tentativa.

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

O simulador produz dados consultáveis. Os adaptadores aplicam o corte temporal e expõem a mudança somente pela consulta apropriada. Manter a mesma semente e os mesmos dados entre tentativas comparáveis. Na avaliação independente, variar a política investigativa e manter o executor fixo. Em um experimento posterior com o Companion, pode-se fixar as saídas do BT e do SFL ou executar o fluxo completo sobre traces gerados. Registrar a condição usada.

### Primeiro experimento recomendado

Usar a mesma anomalia de checkout da seção 5 em quatro variantes. Manter o sintoma praticamente igual e mudar a causa ou a disponibilidade de evidências. Isso testa se o agente consegue distinguir explicações concorrentes.

| Variante | O que o simulador altera | Resposta esperada |
|---|---|---|
| A · Configuração | Limite do pool cai, demanda e duração do SQL permanecem estáveis | Localizar a espera e identificar a redução do limite. |
| B · Demanda | Limite estável, tráfego aumenta e a fila cresce | Identificar a pressão de demanda e rejeitar a hipótese de redução do limite. |
| C · Banco | Limite e tráfego estáveis, duração do SQL aumenta antes da fila | Investigar a demora no banco como possível origem da retenção das conexões. |
| D · Evidência ausente | Reproduzir A retirando a mudança e os sinais que permitiriam inferi-la | Descrever a espera observável e declarar o gatilho desconhecido. |

Na variante D, o avaliador conhece a causa injetada, mas o agente não tem como identificá-la com segurança. A referência precisa especificar **até onde é possível concluir**. Usar esse caso para testar abstenção. Evitar recompensar um palpite feliz.

### Exemplo de infraestrutura independente · pressão de I/O no RDS

Suponha que um problema revisado descreva aumento de leituras após o início de uma rotina concorrente. O simulador introduz essa rotina em uma base com capacidade de I/O limitada. A fila de disco cresce, a leitura demora mais e a API passa a exceder seu limite de tempo. O alerta inicial informa apenas o aumento de latência da API.

| Hora UTC | CPU do RDS | `ReadLatency` em ms | `DiskQueueDepth` | p95 da API em ms | Erros da API |
|---|---:|---:|---:|---:|---:|
| 10h00 | 35% | 3 | 1 | 150 | 0,1% |
| 10h01 | 36% | 4 | 1 | 155 | 0,1% |
| 10h02 | 38% | 25 | 8 | 480 | 0,5% |
| 10h03 | 40% | 80 | 22 | 1.300 | 3,0% |
| 10h04 | 42% | 150 | 45 | 2.800 | 12,0% |

Valores fictícios em intervalos de um minuto. No RDS, `ReadLatency` mede tempo médio por operação de leitura de disco, convertido de segundos para milissegundos neste exemplo. `DiskQueueDepth` representa operações de I/O pendentes [5].

- **Evidência acessível.** Cruzar traces do caminho afetado com latência de disco, fila, IOPS, limites do armazenamento e registros de execução da rotina. A tabela isolada sugere pressão de I/O. A identificação do gatilho exige investigação adicional.
- **Controle.** Repetir a carga da API sem a rotina concorrente, mantendo os demais parâmetros fixos. Verificar se o simulador reproduz a diferença esperada de fila e latência.
- **Variações.** Alterar duração, tráfego, capacidade, topologia e ruído. Incluir uma falha de rede com p95 da API semelhante e disco saudável. Retirar o registro da rotina em outra variante para avaliar se a LLM reconhece a incerteza.

**Extensão científica opcional.** Modelos causais estruturais, por exemplo com DoWhy GCM, podem ser estudados para gerar variações sob intervenções em carga ou capacidade. Essa hipótese de pesquisa exige validar os mecanismos, os atrasos temporais e as intervenções contra experimentos controlados. A causa conhecida de uma simulação vale para aquele ambiente. A Datadog não especifica o uso de DoWhy no Scout. Essa extensão pode ser avaliada depois do piloto básico.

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

Começar com revisão humana de pares de trajetórias, incluindo investigações curtas corretas e investigações longas equivocadas. Ajustar os critérios na validação até que a ordenação reflita o julgamento dos especialistas. Congelar a versão da rubrica antes do teste. Preservar os critérios individuais junto à recompensa final. Controles de acesso, limites de ações e validação da resposta permanecem determinísticos.

### Comparações independentes do Companion

| Comparação no mesmo executor | O que isola |
|---|---|
| LLM generalista autorizada × modelo-base treinável | Diferença inicial de qualidade, custo e uso de ferramentas. |
| Modelo-base × mesma base após SFT, quando usado | Efeito das demonstrações supervisionadas. |
| Versão imediatamente anterior ao RL × versão após GRPO | Efeito incremental do reforço com o restante do sistema congelado. |
| AITIA congelado × modelo-base original nos incidentes reais reservados | Transferência da especialização para falhas reais. |

Usar os mesmos casos, corte temporal e orçamento. Reportar acerto de localização @1, @3 e @10 por granularidade, acerto conjunto de entidade e mecanismo, afirmações sem suporte, cobertura, abstenções, duração e custo. Para cada métrica, informar o denominador elegível e as falhas técnicas. Na comparação opcional com o Companion, medir também quantas vezes o agente removeu do top 10 uma causa que o SFL já havia localizado.

Comparar diferenças por incidente, agrupando alertas do mesmo problema ao estimar a incerteza. Definir com a operação, antes do teste, o ganho mínimo relevante e a piora tolerável em custo, tempo e afirmações sem suporte. Um aumento da recompensa no simulador, isoladamente, não autoriza a promoção.

### Como usar o Companion quando estiver disponível

1. **Aprender com a operação.** Usar o AAObs para localizar consultas repetidas, informações ausentes e conclusões prematuras. Recriar esses casos no laboratório e submetê-los à mesma revisão e separação por família. As trajetórias históricas não substituem a coleta da política de treino.
2. **Comparar em paralelo.** Em uma futura v1 ou v2, se o AITIA estiver disponível via Iara, manter fixos o LangGraph, as ferramentas, os resultados científicos, o orçamento e a síntese. Trocar somente a LLM do ciclo ReAct em uma execução de avaliação sem efeito no atendimento.
3. **Medir o ganho de cada parte.** Comparar o SFL isolado, o Companion com a LLM generalista e o Companion com o AITIA. Verificar ganho de localização, acerto do mecanismo, sustentação e custo, incluindo falhas e abstenções.
4. **Decidir sobre adoção.** Se o candidato atender aos critérios acordados, considerar uso gradual no ReAct, com monitoramento de regressões e possibilidade de retornar ao modelo anterior. A síntese pode continuar em uma LLM generalista. Outros agentes poderão avaliar o AITIA independentemente.

## 10. Checklist de implementação

### AITIA · começar agora

- [ ] **Escolher uma família de falhas.** Priorizar casos recorrentes com causa revisada, responsáveis identificáveis e mecanismo observável.
- [ ] **Inventariar as fontes.** Registrar cobertura, resolução, retenção e permissões de uso para cada sinal. Separar dados de desenvolvimento e casos de teste antes de gerar variações.
- [ ] **Construir um cenário mínimo.** Criar alerta, referência protegida, telemetria consultável e uma alternativa que produza o mesmo sintoma.
- [ ] **Executar investigações independentes.** Testar ordens de consulta diferentes e casos com evidência ausente. Registrar ações e retornos no próprio laboratório.
- [ ] **Estabelecer a linha de base.** Medir o modelo original e revisar a rubrica com especialistas antes de atualizar pesos.
- [ ] **Provar a independência.** Rodar o cenário, pontuar as tentativas e reproduzir o resultado sem credenciais, serviços, IDs ou arquivos do Companion.

### Companion · contribuição futura e opcional

- [ ] **Identidade e versões.** Permitir várias execuções de uma anomalia e recuperar exatamente as versões do modelo, grafo, prompt e ferramentas de cada uma.
- [ ] **Autoria dos passos.** Marcar o que veio do LangGraph, da LLM, das ferramentas e da validação para distinguir o que o agente escolheu do que o fluxo impôs.
- [ ] **Corte temporal.** Registrar a janela normal, a janela anômala e quando cada dado se tornou visível. Testar que uma resolução posterior fica fora do contexto.
- [ ] **Evidências recuperáveis.** Associar cada ID citado a uma referência autorizada e versionada. Diferenciar registro expirado, ausência de dado e resultado vazio.
- [ ] **Ranking preservado.** Salvar SFL original, candidatos finais e status para identificar ganhos e regressões de localização.
- [ ] **Teste de ponta a ponta.** Usar um incidente sintético e reconstruir a execução a partir do AAObs, inclusive quando uma ferramenta falhar. Documentar quais consultas alternativas ainda não podem ser reproduzidas.

**Critério de independência entre os projetos.** O AITIA pode gerar trajetórias, treinar e ser avaliado com o laboratório isolado. O Companion pode entrar em produção com a LLM generalista via Iara. O compartilhamento de contratos e a integração posterior preservam essas duas possibilidades.

## Referências

1. Datadog AI Research. [Scout 1.0: Post-Training a Model for SRE Investigations](https://web-assets.dd-static.net/42588/1792156398-datadog-scout-post_training_a_model_for_sre_investigations-v3.pdf), 2026. Seções 2–5 para dados, avaliação, ambiente e GRPO. Seção 6 para o incidente de PostgreSQL. Apêndice A para infraestrutura.
2. Z.ai. [GLM-5.3-Flash-BF16 — ficha do modelo-base](https://huggingface.co/zai-org/GLM-5.3-Flash-BF16). Tamanho e características do modelo usado como ponto de partida.
3. Datadog. [Introducing Scout 1.0: A new SRE model powering Bits AI with frontier performance at a fraction of the cost](https://www.datadoghq.com/blog/ai/introducing-scout-sre-specialized-model-bits-ai/), 2026. Papel do modelo no produto e contexto dos resultados divulgados.
4. AWS. [CloudWatch — GetMetricData](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_GetMetricData.html). Resolução, agregação e retenção das séries históricas.
5. AWS. [Amazon CloudWatch metrics for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-metrics.html). Significado, unidades e limites das métricas do banco.
6. AWS. [Publish custom metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html). Instrumentação de sinais próprios da aplicação.
7. AWS. [CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html). Campos disponíveis para reconstrução de eventos e mudanças registradas.
