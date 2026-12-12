# Companion v0 — Architecture & Engineering Guide

**Baseline:** revisão consolidada de 12/12/2026 (rev. 2)  
**Finalidade:** orientar o code agent na evolução do POC para a primeira versão produtiva do Companion.

## 1. Objetivo e premissas

O Companion é um **Scientific RCA Agent Harness**: agente de investigação de incidentes de TI que combina métodos científicos de localização de falhas, exploração topológica, gestão de hipóteses, evidências rastreáveis e execução governada. O v0 deve entrar em produção rapidamente, com uma arquitetura simples e extensível. Sua superioridade frente a Devin + AKG MCP deve ser demonstrada por benchmark, não presumida.

| Componente | Responsabilidade | Escopo |
|---|---|---|
| Argos TS | Detectar e delimitar a janela temporal da anomalia. | v0 |
| Argos BT | Selecionar traces normais no passado e traces anômalos dentro da janela retornada pelo TS. | v0 |
| RCA SFL | Gerar ranking de hipóteses por microservice e resource_name com base nos grupos do BT. | v0 |
| AKG MCP | Recuperar relações entre microserviços e recursos de infraestrutura. | v0 |
| AAObs | Registrar a trajetória observável do agente a partir do StateGraph do LangGraph. | v0 |
| Iara | Camada corporativa obrigatória de acesso a LLMs externas. | v0 |
| Anomaly Card | Contrato estruturado oficial de saída, construído deterministicamente após validação. | v0 |
| Final Summary | Síntese em linguagem natural via Iara a partir do card validado. | v0 |
| incident_context | Recuperar registros de incidentes relacionados no ServiceNow (SNOW). | Futuro |
| RCA causal | Complementar o SFL com inferência causal. | Futuro |
| Langfuse | Observabilidade externa ao agente. | Fora do escopo |

**Distinção obrigatória:** Anomaly Context é o contexto científico produzido pela cadeia Argos TS → Argos BT → RCA SFL. A tool `incident_context` é independente dessa cadeia e recuperará registros de incidentes no ServiceNow como contexto adicional. Não implementá-la no v0.

Não assumir que AKG já disponibiliza componentes e ARNs: são extensões futuras. Não pressupor acesso a métricas, logs, mudanças ou saúde operacional de recursos não oferecidos pelas fontes atuais.

### Princípio arquitetural e invariantes

> **A LLM raciocina; o harness controla, executa e verifica.**

- Preservar a entrada por `anomaly_id` e identificar cada execução por `investigation_id`.
- Toda operação que demande LLM utiliza exclusivamente a Iara por meio de um client centralizado. Nenhum nó acessa diretamente um provider externo.
- Tools read-only são a fonte dos fatos operacionais; interpretações da LLM são hipóteses, não fatos novos.
- O Anomaly Card é o contrato oficial do Structured RCA Output, construído deterministicamente a partir de evidências e da proposta diagnóstica validada.
- O resumo textual é derivado do card validado, sem alterar fatos ou introduzir evidências.
- Novos candidatos podem surgir do SFL ou da investigação via AKG, desde que tenham origem e evidências rastreáveis.

### Orientações ao code agent

- Antes de implementar, inspecionar o código existente, os contratos reais das integrações e as instruções do projeto. Reutilizar o que funciona no POC.
- Este documento é uma baseline arquitetural, não uma descrição de funcionalidades já implementadas. Nomes de classes, nós e campos são conceituais: adaptar aos contratos existentes.
- Evoluir incrementalmente, com testes do comportamento esperado e validação humana. Não reconstruir o agente nem antecipar itens futuros sem aprovação.
- Manter a interface de consumo desacoplada do motor investigativo. Não alterar algoritmos dos produtos científicos sem tarefa específica.
- Não confundir localização de candidato, identificação de mecanismo e confirmação de causa raiz.
- Preservar o SDD-Fast: leitura mínima, tarefas pequenas em `CURRENT_TASK.md`, controle de escopo, validação por comportamento observável, testes e aprovação humana. Não executar o backlog automaticamente.
- Este documento é a referência arquitetural do v0 produtivo. O `AGENTS.md` e o `README.md` anteriores ainda descrevem a primeira fatia do POC e devem ser harmonizados em tarefa própria, preservando suas regras de desenvolvimento e segurança.

## 2. Fundamentação científica — 20 trabalhos de 2026

A revisão de origem selecionou estudos empíricos, benchmarks, arquiteturas de RCA e aplicações industriais pela relevância técnica para o Companion. A seção Referências apresenta nomes e links. Trabalhos formalmente publicados em 2026 podem possuir versões preliminares anteriores; preprints são evidências complementares, não equivalentes automaticamente a artigos revisados por pares.

| ID | Trabalho | Contribuição |
|---|---|---|
| R01 | GALA / GALA+ (ASE) | Ranking científico inicial e exploração topológica. |
| R02 | HERO (ASE) | Investigação centrada em hipóteses. |
| R03 | KRCA (ASE, industrial) | Delimitação do espaço investigativo e restrições causais. |
| R04 | OpsAgent (ASE, industrial) | Processamento estruturado da telemetria e diagnóstico auditável. |
| R05 | TSGuard (FSE) | Conhecimento operacional para diagnóstico. |
| R06 | StepFly (FSE) | Automação de procedimentos investigativos. |
| R07 | SuperDRI (VLDB, demo) | Investigação orientada por grafos e consumo via MCP. |
| R08 | Knsight (EMNLP, industrial) | Conhecimento especializado e evolução de agentes RCA. |
| R09 | Stalled, Biased, and Confused (FORGE) | Falhas recorrentes de raciocínio, ancoragem e falta de progresso. |
| R10 | RCLAgent (IEEE) | Exploração orientada por topologia e agregação de evidências. |
| R11 | RCAgentBench (IEEE/ACM IWQoS) | Ferramentas padronizadas e avaliação multimodal. |
| R12 | TRAC-RCA (Scientific Reports) | Conhecimento histórico e síntese temporal de anomalias. |
| R13 | Cloud-OpsBench (preprint) | Avaliação do diagnóstico e da completude das evidências. |
| R14 | ORCA-bench (preprint) | Avaliação de code agents generalistas em cenários realistas. |
| R15 | OpsHarness (preprint) | Especialização de agentes generalistas por meio de harness. |
| R16 | Rethinking Tool Design (preprint) | Impacto da abstração e composição das ferramentas. |
| R17 | Free to Look, Free to Reason (preprint) | Limitações de workflows excessivamente rígidos. |
| R18 | Beyond Fault Localization (preprint) | Avaliação de trajetórias e utilização de evidências. |
| R19 | A Multi-Dataset Benchmark (preprint) | Localização, mecanismo e fundamentação do diagnóstico. |
| R20 | Auditable Graph-Guided RCA (preprint) | Execução delimitada e validação auditável. |

### Achados que mais influenciam a arquitetura

- **GALA+ [R01]:** integrar ranking algorítmico e exploração topológica é uma estratégia próxima da combinação SFL + AKG. A revisão anterior reportou Top-1 de 51,14% (STRIX isolado) e 74,44% (GALA+) em Online Boutique. O algoritmo é diferente do SFL; não extrapolar o ganho para o Companion.
- **Free to Look, Free to Reason [R17]:** harnesses simples e maior liberdade investigativa obtiveram resultados favoráveis em experimentos comparativos. Preservar autonomia do LLM; evitar uma sequência rígida de raciocínio.
- **Rethinking Tool Design [R16]:** ferramentas diagnósticas especializadas atingiram 82,8% de Top-1, contra 85,4% de uma configuração baseada em Python, em um experimento com Qwen3.7-Plus, consumindo menos da metade do tempo por caso. Mais tools nem sempre melhoram a localização.
- **Cloud-OpsBench e Beyond Fault Localization [R13, R18]:** localizar corretamente a entidade não garante uma trajetória ou explicação sustentada por evidências. Avaliar ambos.
- **ORCA-bench e OpsHarness [R14, R15]:** agentes generalistas são baselines relevantes. O harness e as capacidades operacionais podem oferecer ganhos, mas nenhum resultado externo garante superioridade local.

## 3. Convergência científica e decisões

Classificação qualitativa: forte = convergência de estudos ou problemas empíricos; moderada = resultados dependentes do domínio, modelo ou implementação; engenharia consolidada = prática de software produtivo, não necessariamente ganho de acurácia.

| Elemento | Sustentação | Decisão | Referências indicativas |
|---|---|---|---|
| Tool-Augmented Reasoning | Forte | v0 | R01, R04, R11, R16 |
| Preparação científica do contexto | Forte | v0 | R01, R03, R04 |
| Topology-Guided Investigation | Forte | v0 | R01, R03, R07, R10, R20 |
| Hypothesis Management | Moderada a forte | v0 simplificado | R01, R02, R09, R18 |
| Evidence Grounding | Forte | v0 | R13, R18, R19, R20 |
| Trajectory Evaluation | Forte como método de avaliação | Base no v0: AAObs e benchmark | R09, R13, R18 |
| ReAct | Moderada | v0 | R09, R13, R17 |
| Context Engineering seletivo | Moderada | v0 simplificado | R01, R04, R09, R17 |
| Quality Gate determinístico | Engenharia consolidada | v0 | R20; decisão de engenharia |
| Structured Output | Engenharia consolidada | v0 | Decisão de engenharia |
| Bounded Execution | Engenharia consolidada | v0 | R20; decisão de engenharia |
| Incident Context Retrieval | Moderada a forte | Evolução | R05, R07, R12, R15 |
| Diagnostic Playbooks | Moderada | Evolução | R05, R06, R17 |
| Verificador semântico independente | Moderada | Evolução | R18, R20 |
| Agent Improvement Loop | Promissora | Evolução | R04, R08, R15 |
| Multiagentes | Resultados heterogêneos | Não priorizar | R04, R09, R10, R17 |
| Tree of Thoughts | Insuficiente para este caso | Não priorizar | R17 |

A classificação não é uma meta-análise. As referências motivam decisões arquiteturais, mas não demonstram que a implementação específica seja universalmente superior.

## 4. Reference Architecture

```mermaid
flowchart TD
    REQ[anomaly_id] --> TS
    subgraph H[Companion - LangGraph Agent Harness]
        subgraph A[Anomaly Context Builder]
            TS[Argos TS: janela] --> BT[Argos BT: grupos de traces]
            BT --> SFL[RCA SFL: ranking de hipóteses]
        end
        SFL --> I[Initialize Investigation State]
        I --> R[Investigation Engine: Bounded ReAct]
        R <--> T[Investigation Tools]
        R <--> S[Investigation State and Evidence Store]
        R --> Q[Diagnostic Quality Gate]
        Q -->|Reinvestigar se possível| R
        Q -->|Válido ou abstenção| O[Build Anomaly Card - Structured RCA Output]
        O --> F[Generate Final Summary via Iara]
    end
    T <--> AKG[AKG MCP]
    T <--> ART[Resultados científicos e artefatos]
    AA[AAObs] -. observa .-> H
    GOV[Runtime Governance] -. controla .-> H
    R -. chamadas LLM .-> L[llm.py - Iara Client]
    F -. chamadas LLM .-> L
    L --> IA[Iara - acesso corporativo]
    IA --> EXT[LLMs externas autorizadas]
    O --> CLIENT[Consumidor]
    F --> CLIENT
```

AAObs, Runtime Governance e a integração de acesso à LLM via Iara são transversais. Existem quatro fontes investigativas principais: TS, BT, SFL e AKG. A Iara não é uma fonte de evidências nem um modelo: é o produto corporativo que intermedeia o acesso autorizado a modelos externos. Card e resumo são representações complementares do mesmo resultado.

### 4.1. Iara — integração corporativa obrigatória de LLM

A Iara é o produto do Itaú que oferece acesso a LLMs externas por meio de um client autenticado com chave de acesso específica. A permissão e a chave já existem e foram utilizadas no POC, conforme informado pelo responsável pelo projeto. Reaproveitar o client e a configuração existentes.

- Usar `notebooks/poc_iara.ipynb` como referência técnica; extrair apenas a configuração e as chamadas necessárias, sem copiar o notebook inteiro para produção.
- Centralizar a integração em `src/companion/llm.py` ou módulo equivalente existente. Os módulos de domínio não devem conhecer detalhes do provider ou da autenticação.
- Preservar mecanismos corporativos de autenticação. Nunca registrar a chave no código, Git, prompts, estado, evidências ou AAObs.
- Todas as chamadas à LLM — tool calling, interpretação, proposta diagnóstica, resumo e eventual verificador semântico futuro — passam pelo client da Iara. Não acessar outro provider diretamente, inclusive em caso de falha.
- Verificar suporte real a tool calling, saídas estruturadas, identificação do modelo e métricas de uso; não presumir capabilities não demonstradas pelo client.
- Testes unitários podem usar doubles do adaptador. Testes de integração devem exercitar a Iara autorizada quando o ambiente permitir.

```mermaid
flowchart TD
    subgraph C[Companion - LangGraph]
        R[ReAct Investigator] --> L[Client centralizado - llm.py]
        F[Final Summary] --> L
        X[Qualquer outro nó que use LLM] --> L
    end
    L -->|Autenticação corporativa| I[Iara]
    I --> P[Provider externo autorizado]
```

| Componente | Uso de LLM via Iara |
|---|---|
| Anomaly Context Builder, TS, BT, SFL e AKG MCP | Não há chamada à LLM pelo Companion para executar essas integrações. |
| ReAct Investigator | Sim, para decisões investigativas e proposta de diagnóstico. |
| Hypothesis Management | A interpretação pode usar o Investigator; atualização do estado é controlada por código. |
| Working Context, Evidence Store, Quality Gate e Anomaly Card Builder | Não no v0: processamento determinístico. |
| Final Summary | Sim, a partir do card validado. |
| AAObs e Runtime Governance | Não: registro e controle programático. |
| Verificador semântico futuro | Sim, se implementado. |

### 4.2. Organização do código e Tool Registry

Preservar a estrutura modular definida no projeto; criar módulos apenas quando houver responsabilidade concreta. Stack: Python, uv, LangGraph, Pydantic, pytest, Iara e integração MCP do AKG; LangChain Core se necessário. Manter `main.py` pequeno.

```text
src/companion/
├── graph.py        # StateGraph
├── state.py        # estado e reducers
├── models.py       # contratos tipados
├── llm.py          # client centralizado da Iara
├── card.py         # construção determinística do Anomaly Card
├── prompts.py      # instruções investigativas e síntese
└── tools/
    ├── anomaly.py  # integrações Argos
    ├── rca.py      # integração RCA SFL
    └── registry.py # tools registradas
```

Estrutura de referência, não inspeção da árvore real do código. Adaptadores do AKG, contexto, hipóteses, evidências, Quality Gate e AAObs podem ganhar módulos próprios quando necessário. Reutilizar o registry central para tools com contratos explícitos e allowlist. A cadeia obrigatória TS → BT → SFL pode reutilizar os adaptadores diretamente, sem delegar sua ordem à LLM. Adicionar tools investigativas não deve exigir redesenho do ciclo ReAct.

## 5. Anomaly Context Builder

Executar TS → BT → SFL deterministicamente antes do ReAct. Existe dependência lógica entre as etapas; não consumir chamadas ao LLM para decidir sua ordem.

| Fonte | Contexto necessário |
|---|---|
| TS | Entidade afetada, janela temporal e sinal anômalo. |
| BT | Grupos normal e anômalo, tamanho amostral, critérios de seleção e deltas de latência/erros quando disponíveis. |
| SFL | Ranking por microservice e resource_name, scores, método e granularidade. |
| Data Quality | Dados ausentes, limitações e inconsistências temporais ou amostrais. |

Preservar referências às execuções e artefatos originais. Validar que os grupos do BT correspondem à janela e ao escopo do TS e que o SFL utiliza os grupos corretos.

O BT seleciona populações condicionadas por critérios; composição de tráfego, volume, rotas e cobertura de spans podem afetar comparações. O SFL mede suspeição, não causalidade nem probabilidade de ser a causa raiz.

**Fundamentação:** R01, R03, R04, R16.

## 6. Investigation Engine

### 6.1 Bounded ReAct

Manter a técnica ReAct do POC em LangGraph, cercada por preparação e validação determinísticas. O LLM, acessado exclusivamente via Iara, pode selecionar entidades, consultar tools registradas, avaliar observações, revisar hipóteses e propor conclusão.

```mermaid
flowchart LR
    A[Analisar contexto] --> B[Selecionar ação]
    B --> C[Executar tool]
    C --> D[Avaliar evidência e atualizar estado]
    D --> A
    A -->|Propor conclusão| Q[Quality Gate]
```

O código controla permissões, orçamento, timeouts, consistência do estado e condições de saída. Não criar planner separado, múltiplos agentes ou reflexão obrigatória a cada chamada. Não impor ordem investigativa rígida depois da preparação inicial.

**Fundamentação:** R09, R13, R15, R16, R17.

### 6.2 Hypothesis Management

Manter hipóteses explícitas no StateGraph. Inicializar candidatos a partir do SFL, permitir novas hipóteses a partir das evidências e preservar o ranking original separadamente do resultado investigativo.

| Campo conceitual | Finalidade |
|---|---|
| hypothesis_id | Identificador da hipótese. |
| entity | Entidade e granularidade: microservice, resource_name ou recurso. |
| origin | Origem: SFL, AKG ou investigação agêntica. |
| original_rank / original_score | Ranking e score originais quando disponíveis. |
| supporting_evidence_ids | Evidências favoráveis. |
| contradicting_evidence_ids | Evidências contrárias. |
| missing_evidence | O que falta verificar. |
| status | Em investigação, fortalecida, enfraquecida ou inconclusiva, por exemplo. |

Exemplo fictício: payment-service aparece em primeiro no SFL; AKG informa sua relação com um banco de dados. O agente pode criar uma hipótese sobre o banco, mas essa relação não confirma uma falha operacional.

Não implementar atualização bayesiana, reranking agêntico complexo ou probabilidades arbitrárias produzidas pelo LLM.

**Fundamentação:** R01, R02, R09, R18.

## 7. Topology-Guided Investigation — AKG MCP

AKG é a principal ferramenta de exploração durante o ReAct. Usá-lo para recuperar dependências, relacionar microserviços a recursos, avaliar caminhos plausíveis de propagação e encontrar candidatos adicionais.

```mermaid
flowchart TD
    BFF[BFF: sintoma] --> P[Payment: candidato SFL]
    BFF --> C[Catalog]
    P --> R[Cache]
    P --> D[Database: novo candidato possível]
    C --> S[Storage]
```

Criar um adaptador para as tools realmente disponibilizadas pelo MCP, normalizando entidades, relações, direção e referências de consulta. Inspecionar o contrato real, sem inventar nomes ou propriedades. Tratar consultas sem resultado, dados ausentes e erros.

**Limitação:** topologia não é causalidade. Uma relação com um recurso não comprova que ele estava degradado durante o incidente. Sem telemetria complementar, declarar a hipótese como não confirmada.

**Fundamentação:** R01, R03, R07, R10, R20.

## 8. Investigation State, Evidence Store e Context Engineering

Utilizar estado estruturado do LangGraph com persistência e referências a artefatos volumosos. Não é necessário banco de grafos adicional ou memória complexa.

```python
# Contrato conceitual; adaptar tipos e reducers ao projeto.
class InvestigationState(TypedDict):
    anomaly_id: str
    investigation_id: str
    anomaly_context: AnomalyContext | None
    hypotheses: list[Hypothesis]
    evidence: list[Evidence]
    messages: list
    errors: list[ExecutionError]
    budget: InvestigationBudget
    proposed_rca: RCAProposal | None
    quality_result: QualityResult | None
    anomaly_card: AnomalyCard | None
    final_summary: str | None
```

Separar a proposta do LLM, o resultado da validação e o card oficial. Preservar `anomaly_id`, erros e resumo final do contrato anterior. Os tipos e campos são conceituais: adaptar aos modelos existentes sem criar um segundo contrato de saída concorrente com `anomaly_card`.

Cada evidência precisa de identidade e proveniência próprias. Exemplo fictício:

```json
{
  "evidence_id": "E001",
  "source": "rca_sfl",
  "entity": "payment-service",
  "observation": {
    "rank": 1,
    "ochiai_score": 0.82
  },
  "artifact_ref": "rca-run-123",
  "limitations": ["Suspicion score is not causal probability"]
}
```

Quando aplicável, registrar também janela temporal, método, parâmetros e identificadores da fonte. Não modificar os fatos originais ao atualizar hipóteses.

| Estrutura | Conteúdo |
|---|---|
| Investigation State | Hipóteses e evidências persistentes. |
| Working Context | Informações necessárias para a próxima decisão do LLM. |
| Source Artifacts | Resultados originais e artefatos referenciados. |

Montar o Working Context com filtros e IDs em Python: escopo, candidatos, evidências pertinentes, lacunas e ações recentes. Preservar evidências contrárias e limitações. Não usar a janela do LLM como banco de dados nem introduzir RAG para recuperar o próprio estado.

**Fundamentação:** R01, R04, R09, R13, R18, R20.

## 9. Diagnostic Quality Gate

Validar deterministicamente a proposta de diagnóstico antes da construção e publicação do Anomaly Card. A LLM propõe interpretações e candidatos; o código verifica referências, preserva fatos originais e controla os estados diagnósticos permitidos.

| Verificação | Objetivo |
|---|---|
| Evidence IDs | Referências existem e pertencem à investigação. |
| Entidades | Candidatos possuem origem rastreável no SFL ou nas evidências da investigação, inclusive via AKG; não exigir presença no ranking inicial. |
| Scores e valores | Preservar valores estruturados das fontes originais. |
| Consistência temporal | Evidências observacionais correspondem ao escopo apropriado. |
| Schema | Resultado respeita o contrato de dados. |
| Limitações | Lacunas e ausências conhecidas estão declaradas. |

Aprovar, reinvestigar se houver ação viável e orçamento, ou abster-se. Não criar loops indefinidos. O gate garante propriedades formais, não a correção semântica ou causal. O verificador independente baseado em LLM é evolução posterior.

**Fundamentação:** R13, R18, R20; controles determinísticos são decisão de engenharia.

## 10. AAObs — Agent Auto Observability

Componente obrigatório no v0. Deve observar a trajetória do StateGraph sem determinar as decisões investigativas.

| Categoria | Dados a registrar |
|---|---|
| Execution | Nós percorridos, duração e status. |
| Tools | Nome, argumentos, resultado ou referência, erros. |
| State Changes | Alterações de hipóteses e evidências. |
| Decisions | Ação escolhida e hipótese investigada, quando disponíveis. |
| Resources | Tokens, latência e quantidade de chamadas, quando disponíveis. |
| Termination | Motivo de encerramento. |
| Versions | Versões de agente, modelo, prompts e tools. |

Correlacionar eventos pelo identificador da investigação; preservar ordenação e proteger informações sensíveis. Não depender de acesso ao raciocínio privado do LLM: registrar decisões observáveis e justificativas estruturadas quando necessárias.

Os registros devem permitir avaliar chamadas redundantes, investigações superficiais, hipóteses ignoradas, evidências não utilizadas e encerramentos prematuros. Avaliação automática avançada de trajetória pode evoluir depois.

Datadog LLMObs e Langfuse estão fora do escopo.

**Fundamentação:** R09, R13, R14, R18.

## 11. Structured RCA Output — Anomaly Card e Final Summary

Preservar o **Anomaly Card** como contrato oficial de saída estruturada. Structured RCA Output é a evolução desse card, não um segundo diagnóstico. O Quality Gate valida a proposta investigativa e o código constrói o card deterministicamente, preferencialmente com Pydantic, em `card.py`.

| Seção conceitual | Responsabilidade |
|---|---|
| Identification | Identificadores da anomalia e da investigação. |
| Detection | Janela, entidade afetada e sinais do Argos TS. |
| Observed Change | Caracterização dos grupos normal e anômalo do Argos BT. |
| Scientific RCA | Ranking original do SFL, separado do ranking final. |
| Investigative Assessment | Status, candidatos ranqueados, mecanismos suspeitos e alternativas. |
| Hypotheses and Evidence References | Hipóteses e IDs de evidências favoráveis e contrárias. |
| Limitations | Lacunas e dados indisponíveis. |
| Investigation Metadata | Referências da execução, AAObs, versões e erros pertinentes. |

Preencher campos factuais diretamente dos resultados tipados e do estado validado. Registrar interpretações da LLM como hipóteses, sem confundi-las com fatos. A construção determinística não garante a correção semântica ou causal das interpretações. Campos desconhecidos permanecem nulos, ausentes ou explicitamente indisponíveis. Evoluir o schema existente sem duplicar informações.

Exemplo fictício e simplificado (os IDs pressupõem evidências correspondentes):

```json
{
  "anomaly_id": "ARGOS-123",
  "investigation_id": "RCA-001",
  "detection": {
    "target": "checkout-route",
    "window_start": "2026-12-01T10:00:00Z",
    "window_end": "2026-12-01T10:15:00Z",
    "signal": "latency"
  },
  "observed_change": {
    "normal_group_ref": "BT-001-normal",
    "anomalous_group_ref": "BT-001-anomalous"
  },
  "scientific_rca": {
    "method": "SFL",
    "ranking_ref": "rca-run-123"
  },
  "assessment": {
    "diagnostic_status": "candidate_identified",
    "root_cause_candidates": [
      {
        "rank": 1,
        "hypothesis_id": "H001",
        "microservice": "payment-service",
        "resource_name": "POST /payment",
        "evidence_ids": ["E001", "E002"],
        "mechanism": null
      }
    ],
    "alternative_hypotheses": []
  },
  "hypotheses_ref": "RCA-001-hypotheses",
  "missing_evidence": ["Database operational metrics"],
  "limitations": ["Fault mechanism not confirmed"],
  "investigation_metadata": {
    "companion_version": "0.1.0",
    "aaobs_trace_ref": "TRACE-001",
    "errors": []
  }
}
```

| Status diagnóstico | Significado |
|---|---|
| candidate_identified | Candidato localizado, sem evidência suficiente do mecanismo. |
| probable_cause | Hipótese de causa suficientemente sustentada pelas evidências disponíveis, conforme critérios acordados. |
| inconclusive | Não foi possível distinguir as hipóteses. |
| insufficient_data | Dados necessários à investigação indisponíveis. |

Não declarar causa confirmada apenas com score SFL, topologia ou conclusão do LLM. Não gerar confidence score numérico sem calibração empírica. Sem telemetria adicional, o resultado pode se limitar a candidatos e linhas investigativas.

### 11.1. Final Summary — síntese via Iara

Após construir e validar o Anomaly Card, gerar resumo curto exclusivamente via Iara, usando o client centralizado. Responder o que aconteceu, onde, quais candidatos foram encontrados, evidências que os sustentam e limitações.

Entregar ao resumidor somente o card validado, com fatos e referências necessários, não o histórico bruto. A síntese não é nova investigação: não chama ferramentas, altera ranking ou eleva status. Aplicar verificações determinísticas de integridade onde possível (IDs, entidades, valores e status); avaliar fidelidade semântica em testes e benchmark.

Reservar orçamento para a chamada quando possível. Se a Iara falhar, o orçamento acabar ou o resumo violar uma invariante verificável, preservar e devolver o card válido, registrar o erro e omitir o resumo ou usar síntese determinística claramente identificada. Nunca recorrer diretamente a outro provider.

## 12. StateGraph do v0

```mermaid
flowchart TD
    START([START - anomaly_id]) --> B[Build Anomaly Context]
    B --> I[Initialize Investigation State]
    I --> A[Investigation Agent: Bounded ReAct via Iara]
    A -->|Tool call autorizada| T[Execute Tools]
    T --> U[Update Investigation State]
    U --> D{Orçamento e progresso permitem continuar?}
    D -->|Sim| A
    D -->|Não| Q[Diagnostic Quality Gate]
    A -->|Proposta de diagnóstico| Q
    Q -->|Lacuna corrigível e orçamento disponível| A
    Q -->|Aprovar ou abster-se| O[Build Anomaly Card - Structured RCA Output]
    B -->|Dados essenciais indisponíveis| Q
    O --> F[Generate Final Summary via Iara]
    F --> END([END])
    O -->|Resumo indisponível| END
    AA[AAObs] -. observa .-> B
    AA -. observa .-> T
    AA -. observa .-> Q
    AA -. observa .-> F
```

O gate deve receber uma proposta ou resultado parcial mesmo se não for possível investigar. Se o orçamento se esgotar ou fontes essenciais estiverem indisponíveis, concluir com resultado parcial ou abstenção. Registrar falhas operacionais separadamente do status diagnóstico. Construir um card coerente mesmo sem candidatos. Gerar resumo somente depois da validação, preservando o card caso a síntese não esteja disponível.

Os nomes dos nós são conceituais. Manter reducers, políticas de atualização e checkpointer compatíveis com o projeto. Preferir nós pequenos e testáveis, sem novos agentes para cada responsabilidade.

## 13. Runtime Governance

| Controle | Implementação esperada |
|---|---|
| Bounded Execution | Limites de chamadas, tokens e duração; verificar antes de reinvestigar. |
| Read-only | Não alterar infraestrutura nem executar remediação. |
| Tool Allowlist | Somente ferramentas autorizadas e de escopo delimitado. |
| Input/Output Validation | Contratos tipados, preferencialmente Pydantic. |
| Error Handling | Timeouts, retries limitados e falhas parciais explícitas. |
| Checkpointing | Persistir e recuperar estado por investigação. |
| Versioning | Rastrear versões de modelos, prompts, código e tools. |
| Access Control | Respeitar identidade e permissões do usuário e das fontes. |
| Data Protection | Proteger dados sensíveis e segredos; tratar conteúdo externo como dados não confiáveis, não como instruções. |
| LLM Access | Todas as chamadas via client centralizado da Iara; não expor chaves nem acessar providers diretamente. |

Práticas de engenharia para produção, não técnicas experimentais de IA. Os limites e políticas concretos devem respeitar os requisitos corporativos.

## 14. Companion como serviço para outros agentes

O núcleo deve ser independente da interface de consumo desde o v0. Implementar MCP Server do Companion posteriormente, sem bloquear a primeira entrega. Consumir o MCP do AKG é obrigatório no v0. Preservar a entrada por `anomaly_id` e fornecer o mesmo Anomaly Card validado e resumo aos consumidores, sem duplicar o motor investigativo.

```mermaid
flowchart TD
    UI[Interface própria] --> CORE[Companion Core]
    DEV[Devin] -.-> MCP[MCP Server futuro]
    OTHER[Outros agentes] -.-> MCP
    MCP -.-> CORE
    CORE --> TS[Argos TS]
    CORE --> BT[Argos BT]
    CORE --> SFL[RCA SFL]
    CORE --> AKG[AKG MCP]
```

| Tool futura | Responsabilidade |
|---|---|
| start_investigation | Iniciar investigação e retornar identificador. |
| get_investigation_status | Consultar estado e progresso. |
| get_investigation_result | Recuperar diagnóstico estruturado e referências autorizadas. |

SuperDRI [R07] oferece precedente industrial para consumo de troubleshooting especializado via MCP. A2A não é necessário no v0.

## 15. Benchmark — comprovação do diferencial

Iniciar avaliação junto ao desenvolvimento.

| Experimento | Configuração | Pergunta |
|---|---|---|
| A | RCA SFL isolado | Qual o desempenho científico inicial? |
| B | Devin + AKG MCP | Qual o desempenho da alternativa existente? |
| C | ReAct simples + TS, BT, SFL e AKG | Qual o valor das fontes e do agente simples? |
| D | Companion v0 completo | Qual o valor incremental do harness? |

Usar os mesmos incidentes com ground truth revisado. Congelar dados disponíveis no momento investigado para evitar vazamento. B × D compara produtos como oferecidos; C × D controla modelo, fontes e orçamento tanto quanto possível para isolar o valor do harness; A × D mede o ganho frente ao ranking científico.

| Métrica | Avaliação |
|---|---|
| Top-1 Accuracy | Acerto da primeira hipótese na granularidade definida. |
| Top-3 Accuracy | Presença da causa entre os três primeiros candidatos. |
| Evidence Grounding | Conclusões sustentadas por evidências. |
| Unsupported Claim Rate | Frequência de afirmações sem sustentação. |
| Investigation Time | Tempo até o resultado. |
| Cost per Investigation | Custo de execução, segundo dados disponíveis. |

Definir previamente como tratar abstenções, granularidade, causas múltiplas e avaliação humana. Não excluir silenciosamente casos sem diagnóstico. Usar o AAObs para análise de trajetória.

Manter os testes do POC: contratos das tools, propagação de erros, campos mínimos do card, integridade de Evidence IDs e scores. Substituir a antiga regra de candidato principal presente no RCA por origem rastreável e evidências válidas, inclusive quando descoberto via AKG. Testar que o resumo não inventa entidades, não altera valores ou status, não transforma score em probabilidade nem afirma causa confirmada sem sustentação. Evitar igualdade literal de texto. Testar orçamento, abstenção, falha de tool e falha da Iara com preservação do card.

**Fundamentação:** R09, R11, R13, R14, R16, R17, R18, R19.

## 16. Companion Engineering Roadmap

Checklist de implementação e validação, não de progresso já constatado. Marcar somente após verificar o comportamento esperado. Manter o backlog existente do projeto como registro das tarefas concretas.

### v0 — Fundação produtiva

- [ ] **Integrar Argos TS, Argos BT e RCA SFL** — conectar os três produtos científicos, respeitar suas dependências e preservar os resultados e referências de cada execução.
- [ ] **Integrar AKG via MCP** — consumir as tools disponíveis para explorar relações de infraestrutura, normalizando respostas e tratando falhas de consulta.
- [ ] **Anomaly Context Builder** — executar deterministicamente TS → BT → SFL e consolidar o contexto inicial com indicadores de qualidade e limitações.
- [ ] **Bounded ReAct com LangGraph e Iara** — manter o ciclo investigativo sob limites explícitos, reutilizando o client autorizado centralizado da Iara para todas as chamadas à LLM, sem engessar a estratégia.
- [ ] **Hypothesis Management simplificado** — inicializar hipóteses com o SFL, permitir novas hipóteses e registrar evidências favoráveis, contrárias e lacunas.
- [ ] **Investigation State e Evidence IDs** — persistir estado estruturado (incluindo `anomaly_id`, hipóteses, erros, proposta, card e resumo) e identificar evidências com proveniência; fornecer apenas contexto relevante ao LLM.
- [ ] **AAObs** — instrumentar a trajetória observável do StateGraph, registrando nós, tool calls, transições de estado, erros e motivos de encerramento.
- [ ] **Quality Gate determinístico** — validar entidades, referências, valores, janelas, schema e limitações antes de publicar o diagnóstico.
- [ ] **Structured RCA Output — Anomaly Card e Final Summary** — construir deterministicamente o card a partir da proposta validada e das evidências, preservando ranking científico e diagnóstico investigativo; gerar resumo fiel via Iara e preservar o card se a síntese falhar.
- [ ] **Runtime Governance básico** — implementar permissões de leitura, orçamento, allowlist do registry, validações, tratamento de erros, persistência, proteção de dados e acesso exclusivo à LLM via Iara.
- [ ] **Benchmark inicial** — comparar SFL, Devin + AKG, ReAct simples e Companion v0 nos mesmos casos; medir acurácia, sustentação, tempo e custo.

### Próxima evolução — Ampliação investigativa (não bloquear v0)

- [ ] **Incident Context — ServiceNow** — criar a tool independente `incident_context` para recuperar registros históricos ou relacionados ao incidente atual, como contexto adicional, sem substituir evidências atuais.
- [ ] **Companion MCP Server** — expor a investigação especializada para Devin e outros agentes por meio de um adaptador MCP sobre o core.
- [ ] **Telemetria adicional de infraestrutura** — incorporar métricas, logs ou outras fontes autorizadas para verificar mecanismos de falha dos recursos identificados pelo AKG.
- [ ] **RCA causal e reranking** — integrar métodos causais e combinar rankings de forma avaliada, preservando scores originais e limitações metodológicas.
- [ ] **Diagnostic Playbooks** — disponibilizar orientações investigativas versionadas por tipo de falha, sem impor workflows rígidos.
- [ ] **Verificador semântico** — avaliar em etapa independente se a interpretação é coerente com as evidências e se existem contradições; medir ganho e custo antes de tornar obrigatório.

### Evoluções avançadas (não bloquear v0)

- [ ] **Agent Improvement Loop** — usar trajetórias e feedback para propor melhorias offline, com testes de regressão, versionamento e aprovação humana.
- [ ] **Memória operacional avançada** — aproveitar experiências investigativas validadas, com políticas de qualidade, atualização e recuperação de conhecimento.
- [ ] **Calibração de confiança** — estimar confiabilidade das hipóteses com resultados reais rotulados, avaliando calibração antes de oferecer probabilidades.

## 17. Diferenciais técnicos

| Pilar | Diferencial |
|---|---|
| Scientific Context Engineering | Preparação determinística das evidências com TS, BT e SFL. |
| Hypothesis-Driven Investigation | Investigação adaptativa de hipóteses científicas concorrentes. |
| Topology-Guided Reasoning | Exploração das dependências tecnológicas usando AKG. |
| Evidence-Grounded Diagnosis | Conclusões vinculadas a evidências rastreáveis. |
| Governed Agent Execution | Autonomia delimitada, estado persistente e validações. |
| Agent Auto Observability | Trajetórias investigativas instrumentadas para avaliação científica. |

Esses pilares descrevem a arquitetura pretendida; ganhos frente ao Devin precisam de comprovação empírica.

## 18. Leitura prioritária

| Ordem | Referência | Aplicação |
|---|---|---|
| 1 | R01 — GALA+ | Integração SFL + AKG. |
| 2 | R09 — Stalled, Biased, and Confused | Investigation Engine e prevenção de erros. |
| 3 | R18 — Beyond Fault Localization | AAObs e avaliação de trajetória. |
| 4 | R17 — Free to Look, Free to Reason | Simplicidade e autonomia investigativa. |
| 5 | R16 — Rethinking Tool Design | Engenharia de tools científicas. |
| 6 | R13 — Cloud-OpsBench | Benchmark e completude de evidências. |

## 19. Baseline final e limitações

**Fontes:** Argos TS, Argos BT, RCA SFL e AKG MCP.

**Engenharia agêntica:** Bounded ReAct, Hypothesis Management, Evidence Store, Quality Gate, Context Engineering, Structured Output, AAObs e Runtime Governance.

**Orquestração:** LangGraph. **Acesso à LLM:** exclusivamente Iara, via client centralizado já utilizado no POC. **Saída:** Anomaly Card determinístico e Final Summary via Iara. **Avaliação:** RCA Benchmark e testes de invariantes. **Método de desenvolvimento:** SDD-Fast.

Não incluir multiagentes, Tree of Thoughts, execução arbitrária de código, autoevolução em produção ou fine-tuning como requisitos do v0. Não incluir ServiceNow, RCA causal, playbooks, verificação semântica ou exposição MCP do Companion antes da primeira entrega sem decisão explícita.

A revisão de origem não foi sistemática, não realizou replicação experimental, leitura integral de todos os 20 trabalhos ou ranking bibliométrico. O texto integral do HERO não foi consultado. Os estudos têm níveis distintos de evidência e seus resultados variam entre modelos, datasets, ferramentas e critérios. Os números de experimentos citados provêm da revisão anterior, não de uma replicação independente. A arquitetura é uma síntese de princípios e práticas de engenharia; deve ser validada no ambiente do Companion. Não afirmar que seus componentes foram cientificamente validados em conjunto.

## Referências

Seleção de trabalhos de 2026 da revisão anterior. Links para artigos, registros de publicação ou preprints; alguns títulos são apresentados de forma abreviada. Os links abaixo combinam referências já levantadas e referências verificadas adicionalmente; não constituem uma nova leitura integral dos 20 artigos.

1. **R01 — GALA: Graph-Augmented LLM Agents for Root Cause Analysis and Incident Response in Microservices.** ASE 2026. [arXiv](https://arxiv.org/abs/2608.08968) · [Página da conferência](https://conf.researchr.org/details/ase-2026/ase-2026-research-track/5/GALA-Graph-Augmented-LLM-Agents-for-Root-Cause-Analysis-and-Incident-Response-in-Mic).
2. **R02 — HERO: Hypothesis-Centered Root-Cause Analysis.** ASE 2026. [DOI](https://doi.org/10.1145/3832783.3837509).
3. **R03 — KRCA: An Efficient Root Cause Analysis System in Hyper-Scale Microservice Systems via Agentic AI.** ASE 2026, industrial. [DOI](https://doi.org/10.1145/3832783.3834468).
4. **R04 — OpsAgent: An Evolving Multi-agent System for Incident Management in Microservices.** ASE 2026, industrial. [DOI](https://doi.org/10.1145/3832783.3834479).
5. **R05 — TSGuard: Automated User-Centric Incident Diagnosis for AI Workloads in the Cloud.** FSE 2026. [Microsoft Research](https://www.microsoft.com/en-us/research/publication/tsguard-automated-user-centric-incident-diagnosis-for-ai-workloads-in-the-cloud/).
6. **R06 — StepFly: Agentic Troubleshooting Guide Automation for Incident Diagnosis.** FSE 2026. [Microsoft Research](https://www.microsoft.com/en-us/research/publication/stepfly-agentic-troubleshooting-guide-automation-for-incident-diagnosis/).
7. **R07 — SuperDRI: Graph-Guided Autonomous Troubleshooting for Cloud Databases.** PVLDB 2026. [DOI](https://doi.org/10.14778/3827998.3828095).
8. **R08 — Knsight: Self-Evolving Agentic System for Production Cloud Root Cause Analysis.** EMNLP 2026, Industry Track. [ACL Anthology](https://aclanthology.org/2026.emnlp-industry.10/).
9. **R09 — Stalled, Biased, and Confused: Uncovering Reasoning Failures in LLMs for Cloud-Based Root Cause Analysis.** FORGE 2026. [arXiv](https://arxiv.org/abs/2601.22208) · [University of Waterloo](https://uwaterloo.ca/waterloo-intelligent-systems-engineering-lab/projects/llm-reasoning-failures-cloud-root-cause-analysis).
10. **R10 — Toward In-Depth Root Cause Localization for Microservices With Multi-Agent Recursion-of-Thought (RCLAgent).** IEEE 2026. [IEEE Xplore](https://ieeexplore.ieee.org/document/11575089/).
11. **R11 — RCAgentBench: Benchmark for Agentic Root Cause Analysis.** IEEE/ACM IWQoS 2026. [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11661026).
12. **R12 — Bridging the postmortem gap in microservice root cause analysis using open knowledge retrieval and temporal anomaly synthesis (TRAC-RCA).** Scientific Reports 2026. [Artigo](https://www.nature.com/articles/s41598-026-74766-z).
13. **R13 — Cloud-OpsBench.** 2026, preprint. [arXiv](https://arxiv.org/abs/2603.00468).
14. **R14 — ORCA-bench.** 2026, preprint. [arXiv](https://arxiv.org/abs/2607.28545).
15. **R15 — From General Agents to RCA Experts: A Self-Evolving Harness for Root Cause Analysis (OpsHarness).** 2026, preprint. [arXiv](https://arxiv.org/abs/2608.25661) · [Projeto](https://opsharness.org/).
16. **R16 — Rethinking Tool Design for Agentic RCA.** 2026, preprint. [arXiv](https://arxiv.org/abs/2610.05009).
17. **R17 — Free to Look, Free to Reason.** 2026, preprint. [arXiv](https://arxiv.org/abs/2610.35767).
18. **R18 — Beyond Fault Localization.** 2026, preprint. [arXiv](https://arxiv.org/abs/2608.21310).
19. **R19 — A Multi-Dataset Benchmark for Evaluating LLM Agents in Microservice Failure Diagnosis.** 2026, preprint. [arXiv](https://arxiv.org/abs/2606.29193).
20. **R20 — Auditable Graph-Guided Root Cause Analysis for Kubernetes Incidents.** 2026, preprint. [arXiv](https://arxiv.org/abs/2606.08590).
