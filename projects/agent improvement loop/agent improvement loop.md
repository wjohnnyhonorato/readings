# Agent Improvement Loop

Fonte: [OpenAI Cookbook — Build an Agent Improvement Loop with Traces, Evals, and Codex](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop).

## 1. Principais recomendações do artigo

A proposta é melhorar continuamente o harness do agente (prompts, ferramentas, fluxos e validações) a partir de evidências de execução, sem precisar retreinar a LLM.

| Etapa | Objetivo |
| --- | --- |
| Agent tracing | Registrar as etapas executadas, chamadas de ferramentas, entradas e saídas. |
| Feedback humano | Identificar erros e estabelecer o comportamento esperado. |
| Feedback por LLM | Analisar execuções e levantar possíveis falhas. |
| Evals | Converter feedback em testes reutilizáveis, com critérios explícitos de aprovação. |
| Eval gate (Promptfoo) | Executar os testes e registrar aprovações e falhas. |
| HALO | Analisar traces, feedback, configuração e evals para priorizar melhorias no harness. |
| Codex | Implementar as mudanças propostas no documento `codex_handoff.md`. |
| Validação e deploy | Testar a nova versão e reiniciar o ciclo, com aprovação humana quando necessário. |

O artigo também recomenda regras determinísticas de domínio, validação do conteúdo efetivamente produzido e persistência dos testes de regressão.

**Limitação:** o tutorial demonstra o processo com cinco execuções de um agente financeiro e dados sintéticos. Não comprova ganhos generalizáveis nem a segurança de deploy autônomo.

## 2. Aplicação ao Companion

### 2.1. Registrar a trajetória investigativa

Construir um trace próprio por investigação, usando os eventos do StateGraph do LangGraph e instrumentação complementar para chamadas de LLM e ferramentas.

- Identificação: run_id, incident_id, versão do agente e step_id.
- Execução: nó, ordem/dependências, entradas, saídas, alterações relevantes de estado e decisão de roteamento observável.
- Ferramentas: parâmetros, resultados, erros e duração.
- Resultado: hipóteses, evidências associadas e relatório final.

Persistir eventos durante a execução, inclusive em caso de falha. O streaming com `updates`, `tasks` e `custom` pode ser um ponto de partida, conforme a versão instalada do LangGraph. O Datadog é opcional para esse dataset e pode complementar a observabilidade operacional.

### 2.2. Identificar erros investigativos

| Erro | Exemplo | Avaliação |
| --- | --- | --- |
| Operacional | Consulta com janela temporal incorreta. | Python / regras determinísticas. |
| Omissão | Não consultar uma fonte necessária ao cenário. | Regras de domínio ou LLM avaliadora. |
| Interpretação | Confundir sintoma propagado com causa. | LLM avaliadora e especialista. |
| Fundamentação | Afirmar saturação sem dados que a sustentem. | Auditoria de afirmações versus evidências. |
| Conclusão | Indicar causa raiz incorreta. | Ground truth validado, quando disponível. |

Não é necessário conhecer a causa real para detectar todos os erros. Uma LLM avaliadora identifica possíveis falhas, mas não substitui o ground truth.

### 2.3. Transformar erros em evals

Exemplo: o agente aponta saturação de CPU como causa, embora nenhuma evidência disponível sustente essa hipótese.

Criar um caso de teste com os dados originais congelados e o comportamento esperado: não afirmar saturação como fato; indicar a ausência de evidência ou buscar dados adicionais.

Versionar os evals, combinando testes determinísticos e avaliações semânticas calibradas por especialistas.

### 2.4. Melhorar o harness

Periodicamente, analisar os erros recorrentes junto com a configuração do agente. Usar HALO ou um analisador próprio para propor mudanças em prompts, ferramentas, roteamento, validadores e estratégias investigativas.

Converter propostas priorizadas em tarefas SDD-Fast para implementação pelo agente de código, em ambiente separado da produção.

### 2.5. Validar e promover novas versões

Comparar a versão atual com a candidata utilizando os mesmos incidentes históricos e evidências congeladas.

| Métrica | Finalidade |
| --- | --- |
| Top-1 / Top-3 accuracy | Acerto da causa entre as hipóteses, em casos com ground truth. |
| Evidence grounding | Sustentação das afirmações pelas evidências. |
| Investigation coverage | Cobertura de etapas pertinentes ao cenário. |
| Latência e custo | Eficiência da investigação. |

Manter um conjunto independente de incidentes para avaliar generalização. Bloquear regressões relevantes e exigir revisão humana antes do deploy.

### 2.6. Ciclo proposto

```mermaid
flowchart TD
    A[Companion em produção] --> B[Traces próprios por investigação]
    B --> C[Avaliação: Python, LLM e especialistas]
    C --> D[Evals versionados]
    D --> E[Diagnóstico e propostas de melhoria]
    E --> F[Codex + SDD-Fast]
    F --> G[Benchmark e testes de regressão]
    G --> H{Aprovação}
    H -->|Sim| A
    H -->|Não| E
```

## 3. Prioridade de implementação

1. Persistir traces estruturados por execução.
2. Implementar avaliadores de RCA e coletar feedback humano.
3. Construir benchmark reproduzível e gate de regressão.
4. Automatizar o diagnóstico e a geração de tarefas de melhoria.
5. Automatizar a implementação em ambiente isolado, mantendo aprovação humana para produção.

**Princípio:** o Companion não precisa modificar a si próprio em produção. Um pipeline externo pode evoluir o agente de forma controlada e mensurável.

Nota: esta é uma proposta conceitual, não uma auditoria do código atual. Aplicar controle de acesso, retenção e mascaramento de informações sensíveis nos traces.
