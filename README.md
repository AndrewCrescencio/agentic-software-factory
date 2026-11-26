# Agentic Software Factory

Arquitetura de referência e plano de implementação

Arquitetura de referência para desenvolvimento acelerado por IA, independente de modelos, provedores e runtimes, com especificações estruturadas, orquestração determinística e validação independente.

Versão 2.1 · 26 de novembro de 2026 · Proposta técnica · PT-BR · Escopo: múltiplos projetos

## Sumário

1. [Fundamentos e alternativas ao Ralph Loop](#1-fundamentos-e-alternativas-ao-ralph-loop)
2. [Arquitetura da software factory](#2-arquitetura-da-software-factory)
3. [Referências e metodologias](#3-referências-e-metodologias)
4. [Stack tecnológica e critérios de seleção](#4-stack-tecnológica-e-critérios-de-seleção)
5. [Estrutura dos repositórios](#5-estrutura-dos-repositórios)
6. [Agentes especializados](#6-agentes-especializados)
7. [Fluxo de desenvolvimento](#7-fluxo-de-desenvolvimento)
8. [Integração de agentes e provedores](#8-integração-de-agentes-e-provedores)
9. [State machine e Evaluator-Optimizer](#9-state-machine-e-evaluator-optimizer)
10. [Quality Gates](#10-quality-gates)
11. [Holdout Scenarios](#11-holdout-scenarios)
12. [Configuração declarativa](#12-configuração-declarativa)
13. [Continuous Harness Improvement](#13-continuous-harness-improvement)
14. [CLI proposta](#14-cli-proposta)
15. [Roadmap de implementação](#15-roadmap-de-implementação)
16. [Custos, capacidade e consumo de IA](#16-custos-capacidade-e-consumo-de-ia)
17. [Métricas de eficácia](#17-métricas-de-eficácia)
18. [Estratégia de adoção e validação](#18-estratégia-de-adoção-e-validação)
19. [Referências](#19-referências)

## 1. Fundamentos e alternativas ao Ralph Loop

A proposta é uma **Agentic Software Factory** baseada em Harness Engineering, Spec-Driven Development (SDD), orquestração determinística e ciclos de feedback automatizados. O objetivo é transformar requisitos de negócio em funcionalidades testadas, revisadas e prontas para entrega, com supervisão humana.

| Abordagem | Objetivo | Prioridade |
| --- | --- | --- |
| Ralph Wiggum Loop | Iterar até concluir uma tarefa | Média |
| Spec-Driven Development (SDD) | Desenvolver a partir de especificações | Muito alta |
| Harness Engineering | Melhorar o ambiente de trabalho dos agentes | Muito alta |
| Context Engineering | Fornecer contexto relevante a cada execução | Alta |
| Test-Driven Development (TDD) | Validar comportamento por testes | Alta |
| Evaluator-Optimizer | Separar implementação e avaliação | Muito alta |
| Orchestrator-Workers | Distribuir tarefas entre agentes | Alta |
| DAG Workflows | Executar tarefas conforme dependências | Alta |
| Human-on-the-Loop | Autonomia com supervisão humana | Alta |
| Continuous Improvement | Melhorar a fábrica a partir dos próprios erros | Muito alta |
| Best-of-N | Gerar soluções alternativas e selecionar a melhor | Baixa inicialmente |

> **Decisão central:** manter o Ralph Loop como mecanismo interno e limitado de correção, não como o controlador da fábrica.

## 2. Arquitetura da software factory

A fábrica deve ser desacoplada dos produtos que desenvolve. A mesma infraestrutura pode atender a aplicações web, APIs, sistemas corporativos, plataformas SaaS e serviços de diferentes stacks por meio de adaptadores e configurações específicas.

```text
Product Owner / Gestão de tarefas
                │
                ▼
Factory Orchestrator · avaliação de risco
                │
                ▼
Specification → Planning → Specification Gate
                │
                ▼
Task Scheduler · DAG
                │
      ┌─────────┼─────────┐
      ▼         ▼         ▼
   Worker A  Worker B  Worker C
 Worktree A Worktree B Worktree C
      └─────────┼─────────┘
                ▼
      Integração → Quality Gates
                │
      ┌─────────┼──────────────┐
      ▼         ▼              ▼
 Code Review Security Review Acceptance Tests
      └─────────┼──────────────┘
                ▼
            Aprovado?
            /       \
          Não       Sim
           │         │
      Repair Loop  Pull Request
           │         │
 Revalidar com     CI → aprovação humana → merge
     limite          │
           └─────────┘
                ▼
      Continuous Harness Improvement
```

> O orquestrador controla o fluxo. Os agentes executam trabalhos que exigem raciocínio. Os testes verificam os resultados. Um LLM não deve ser o único responsável por declarar a entrega concluída.

### Separação de responsabilidades e fronteiras de confiança

```text
Control plane · orquestração, políticas e estado
                         │
                         ▼
Contrato de execução · seleção e roteamento
                         │
            ┌────────────┼───────────────┐
            ▼            ▼               ▼
      Adaptador CLI  Adaptador SDK/API  Adaptador serviço remoto
            └────────────┼───────────────┘
                         ▼
Execution plane · ambientes isolados e runtimes autorizados
                         │
                         ▼
Validação independente · evidências e gates protegidos
```

O núcleo não importa SDKs de agentes nem APIs de fornecedores. Adaptadores traduzem contratos, eventos e erros; políticas de segurança, aprovação, orçamento e qualidade pertencem ao plano de controle. A validação não depende da declaração de sucesso do implementador.

## 3. Referências e metodologias

| Projeto | O que aproveitar |
| --- | --- |
| OpenAI Symphony | Orquestração, filas, workspaces, recuperação e concorrência |
| Agentes de desenvolvimento (ex.: Codex, OpenCode, Claude Code, Aider) | Opções de execução de agentes, sujeitas à validação de capacidades |
| GitHub Spec Kit | Especificações, planejamento e decomposição |
| StrongDM Software Factory | Cenários independentes e validação comportamental |
| Building Effective Agents | Padrões de arquitetura para agentes |
| Harness Engineering | Preparação do repositório para desenvolvimento autônomo |

### Symphony

Referência para acompanhar um gerenciador de tarefas, criar workspaces por tarefa e administrar agentes. O workflow é configurado via WORKFLOW.md; há uma especificação aberta e uma implementação de referência em Elixir, que pode inspirar implementações em diferentes linguagens.

### StrongDM e Holdout Scenarios

Separar cenários de aceitação do ambiente de implementação ajuda a evitar que o agente ajuste o código apenas para passar nos testes que conhece. É especialmente útil em funcionalidades críticas.

As referências originais estão reunidas no [final deste documento](#19-referências).

## 4. Stack tecnológica e critérios de seleção

A arquitetura não prescreve uma linguagem, framework, plataforma de hospedagem ou fornecedor de IA. A stack de referência serve para acelerar um protótipo, não como requisito de adoção. A organização deve selecionar componentes compatíveis com sua infraestrutura, governança e orçamento.

| Responsabilidade | Opções ilustrativas |
| --- | --- |
| Linguagem e runtime do orquestrador | TypeScript/Node.js, Python, Go, Java ou .NET |
| Agentes de desenvolvimento | Runtimes locais ou remotos, CLI, SDK ou serviços de agentes |
| Modelos de IA | Modelos comerciais, de pesos abertos ou hospedados internamente, quando compatíveis |
| CLI e contratos | Bibliotecas nativas da stack; JSON Schema para fronteiras |
| Persistência | SQLite no MVP; PostgreSQL ou equivalente conforme escala |
| Isolamento | Git Worktree ou clone; containers, VMs ou sandboxes |
| Gestão de tarefas e código | GitHub, GitLab, Azure DevOps, Linear, Jira ou adaptadores equivalentes |
| Especificações | Markdown, JSON Schema, OpenAPI, Spec Kit ou processos existentes |
| CI/CD | GitHub Actions, GitLab CI, Jenkins, Azure Pipelines ou equivalente |
| Qualidade | Ferramentas de lint, análise estática, testes e segurança próprias de cada produto |
| Observabilidade | Logs estruturados e OpenTelemetry, quando necessário |

### Critérios de decisão

Avaliar maturidade, licenciamento, autenticação, execução não interativa, capacidade de isolamento, compatibilidade com ferramentas, auditabilidade, tratamento de dados, limites de uso e custo por entrega aprovada. A facilidade de substituição deve ser demonstrada por testes de contrato.

### Fora do MVP

Evitar infraestrutura distribuída, frameworks de agentes, filas externas e bancos vetoriais sem demanda comprovada. Começar com um orquestrador simples e persistente; introduzir componentes adicionais somente quando métricas justificarem.

## 5. Estrutura dos repositórios

A fábrica possui sua própria CLI, orquestração e adaptadores. Cada produto possui suas regras arquiteturais e de qualidade.

### Repositório da fábrica

```text
software-factory/
├── src/
│   ├── cli/
│   ├── orchestrator/
│   │   ├── orchestrator.ts
│   │   ├── scheduler.ts
│   │   ├── state-machine.ts
│   │   └── retry-policy.ts
│   ├── agents/
│   │   ├── adapters/
│   │   │   ├── cli.adapter.ts
│   │   │   ├── sdk.adapter.ts
│   │   │   └── remote.adapter.ts
│   │   ├── agent.interface.ts
│   │   └── agent-runner.ts
│   ├── workflows/
│   │   ├── feature.workflow.ts
│   │   ├── bugfix.workflow.ts
│   │   └── refactor.workflow.ts
│   ├── gates/
│   │   ├── quality.gate.ts
│   │   ├── security.gate.ts
│   │   └── acceptance.gate.ts
│   ├── workspace/
│   │   ├── worktree.manager.ts
│   │   └── workspace.manager.ts
│   ├── integrations/
│   │   ├── issue-tracker/
│   │   └── source-control/
│   ├── persistence/
│   ├── telemetry/
│   └── contracts/
├── prompts/
│   ├── specification.md
│   ├── planner.md
│   ├── developer.md
│   ├── reviewer.md
│   ├── security.md
│   └── repair.md
├── schemas/
├── templates/
├── tests/
├── AGENTS.md
├── WORKFLOW.md
└── package.json
```

### Repositório de produto (exemplo genérico)

```text
example-project/
├── .factory/
│   ├── config.yaml
│   └── WORKFLOW.md
├── .factory/skills/
├── .factory/roles/
├── docs/
├── specs/
├── src/
├── tests/
└── AGENTS.md
```

> A árvore da fábrica usa TypeScript apenas para ilustrar a organização de módulos. Os nomes de arquivos, diretórios de instruções e ferramentas de build podem ser adaptados à linguagem e ao runtime escolhidos. Configurações específicas de cada agente devem permanecer nos adaptadores.

## 6. Agentes especializados

Os papéis podem utilizar o mesmo runtime e modelo ou combinações distintas, com instruções, contextos e permissões específicas. Subagentes nativos podem ser aproveitados quando disponíveis, sem tornar o workflow dependente dessa capacidade. A separação de papéis não garante independência: revisões devem ocorrer em contextos separados e os gates objetivos precisam ser protegidos.

| Agente | Responsabilidade | Permissão proposta |
| --- | --- | --- |
| Specification Agent | Transformar requisitos em especificações | Leitura do produto; escrita de artefatos |
| Architect / Planner | Planejar implementação | Leitura do produto; escrita do plano |
| Specification Reviewer | Identificar inconsistências | Leitura |
| Developer Agent | Implementar funcionalidades | Escrita no workspace |
| Test Agent | Implementar testes a partir dos requisitos | Escrita isolada |
| Code Reviewer | Detectar regressões e problemas de qualidade | Leitura |
| Security Reviewer | Identificar vulnerabilidades | Leitura |
| Repair Agent | Corrigir problemas encontrados | Escrita no workspace |
| Documentation Agent | Atualizar documentação relevante | Escrita restrita |
| Harness Improvement Agent | Propor melhorias na fábrica | Leitura; propostas |

> Começar com quatro papéis: **Planner, Developer, Reviewer e Repair**. Os demais entram conforme a necessidade. A escrita de relatórios deve ocorrer fora do código quando o papel for somente leitura.

## 7. Fluxo de desenvolvimento

### 7.1 · Intake e especificação

Exemplo de issue: “Como administrador de uma empresa, quero convidar usuários para participar da organização, definindo suas permissões de acesso.” O agente deve identificar regras de negócio, requisitos funcionais e não funcionais, dependências, erros e critérios de aceitação.

```text
specs/042-company-invitations/
├── spec.md
├── plan.md
├── tasks.md
└── acceptance.md
```

### 7.2 · Risk-Based Routing

| Risco | Exemplo | Pipeline |
| --- | --- | --- |
| Baixo | Alteração de texto | Implement → Verify |
| Médio | Novo CRUD | Plan → Implement → Review |
| Alto | Autenticação e permissões | Spec → Plan → Test → Implement → Security → Review |
| Crítico | Pagamentos e migrações destrutivas | Pipeline completo + aprovação humana |

Classificar usando regras determinísticas, caminhos afetados e análise do agente. Se o escopo mudar, reclassificar antes de prosseguir.

### 7.3 · DAG de tarefas

Um Directed Acyclic Graph permite paralelizar tarefas independentes, respeitando contratos e dependências reais.

```text
T01: Definir contrato da API
             │
     ┌───────┼────────┐
     ▼       ▼        ▼
    T02     T03      T04
 Database  Backend  Frontend
     │       │        │
     └───────┼────────┘
             ▼
    T05: Integração
             │
             ▼
    T06: Testes E2E
```

```json
{
  "tasks": [
    { "id": "T01", "title": "Definir contrato", "dependsOn": [] },
    { "id": "T02", "title": "Schema do banco", "dependsOn": ["T01"] },
    { "id": "T03", "title": "API", "dependsOn": ["T01"] },
    { "id": "T04", "title": "Frontend", "dependsOn": ["T01"] },
    { "id": "T05", "title": "Integração", "dependsOn": ["T02", "T03", "T04"] },
    { "id": "T06", "title": "Testes E2E", "dependsOn": ["T05"] }
  ]
}
```

O orquestrador valida o grafo, rejeita ciclos, controla concorrência e inicia tarefas somente quando suas dependências estiverem concluídas. Se a API depender diretamente do schema, T03 também deve depender de T02, ou usar um contrato/mock previamente definido.

### 7.4 · Git Worktrees

```bash
git worktree add ../example-project-task-02 -b factory/task-02
git worktree add ../example-project-task-03 -b factory/task-03
git worktree add ../example-project-task-04 -b factory/task-04
```

Cada tarefa recebe uma branch e diretório próprios. Ao integrar, o orquestrador deve controlar a base dos commits e resolver conflitos. Worktrees separam alterações, mas não são fronteiras de segurança. Usar containers, permissões restritas, portas, bancos e volumes de teste independentes.

### 7.5 · Context Engineering

Fornecer ao Developer Agent apenas requisitos aprovados, contrato da API, tarefa específica, regras arquiteturais, arquivos relevantes e critérios de aceitação. Não enviar todo o histórico do produto em cada execução.

## 8. Integração de agentes e provedores

O princípio central é separar o **runtime do agente** (execução de ferramentas, edição de arquivos e sessões), o **provedor de modelos** (inferência, autenticação, faturamento) e o **orquestrador** (estado, políticas, agendamento e evidências). Uma integração de API de modelos, por si só, não é um agente de desenvolvimento: é necessário um runtime que gerencie as ferramentas e a execução.

| Estratégia de integração | Uso recomendado |
| --- | --- |
| CLI não interativa | Executar um agente como subprocesso controlado, capturando saída, código de retorno e timeout. |
| SDK de agente | Integração programática com sessões e eventos, quando suportados. |
| Serviço remoto / API de agente | Executores externos com isolamento, autorização e acompanhamento de jobs. |
| Runtime próprio + API de modelos | Quando houver necessidade de controlar ferramentas e sessões; exige implementar o harness de execução. |

### 8.1 · Contrato canônico de execução

O contrato abaixo é um exemplo em TypeScript, independente de fornecedor. O mesmo desenho pode ser implementado em outra linguagem. Os adaptadores devem normalizar erros, eventos, artefatos e uso de recursos, sem expor detalhes de SDK ao núcleo.

```typescript
type Capability =
  | 'workspace-read' | 'workspace-write'
  | 'structured-output' | 'cancel' | 'resume'

type AgentInput = {
  runId: string
  taskId: string
  role: string
  prompt: string
  workingDirectory: string
  permissions: 'read-only' | 'workspace-write'
  timeoutMs: number
  outputSchema?: Record<string, unknown>
}

type AgentResult = {
  status: 'succeeded' | 'failed' | 'cancelled' | 'timed-out'
  artifacts: string[]
  output: unknown
  usage?: { inputTokens?: number; outputTokens?: number;
            cost?: number; currency?: string }
  error?: { code: string; retryable: boolean }
}

interface AgentRuntime {
  id: string
  capabilities(): Promise<ReadonlySet<Capability>>
  execute(input: AgentInput, signal: AbortSignal): Promise<AgentResult>
}
```

O estado de sucesso do runtime indica apenas que a execução terminou; a aprovação da tarefa depende dos quality gates. Validar o schema no orquestrador mesmo quando a saída estruturada for oferecida nativamente. O suporte a cancelamento, retomada ou outras capacidades deve ser comprovado por adaptador; não presumir equivalência entre ferramentas.

### 8.2 · Roteamento e fallback

```typescript
// Pseudocódigo: o registro contém apenas adaptadores autorizados.
const candidates = registry.find({ role: task.role })
const eligible = await policy.filter(candidates, {
  requiredCapabilities: task.capabilities,
  dataClassification: task.dataClassification,
  remainingBudget: run.remainingBudget,
})

const runtime = router.select(eligible)
if (!runtime) return block('NO_ELIGIBLE_RUNTIME')

const result = await runtime.execute(input, abortSignal)
// Persistir evidências e validar a saída antes de avançar.
```

Fallback somente para falhas transitórias autorizadas, como indisponibilidade ou limite de uso, respeitando orçamento, privacidade e permissões. Não contornar bloqueios de segurança ou aprovações. Antes de repetir uma operação com efeitos externos, reconciliar seu estado; evitar execuções duplicadas. Sessões específicas de um runtime não são necessariamente portáveis: reconstruir contexto a partir de artefatos persistidos e checkpoints.

### 8.3 · Homologação de adaptadores

| Critério | Evidência mínima |
| --- | --- |
| Execução e resultados | Teste de tarefa controlada, saída válida e código de erro normalizado |
| Isolamento e permissões | Testes negativos de acesso fora do workspace e tentativa de escalonamento |
| Timeout e cancelamento | Interrupção comprovada, inclusive processos filhos quando aplicável |
| Privacidade e credenciais | Política de dados, segredos fora dos prompts e autenticação segregada |
| Recuperação e portabilidade | Checkpoint persistido; nova execução com outro runtime autorizado |
| Custo e rastreabilidade | Identificação de runtime, modelo, versão, duração e uso quando disponível |

> Implementar um adaptador real e um adaptador falso para testes desde o início. Antes de ampliar a adoção, homologar pelo menos dois runtimes reais com os mesmos cenários de avaliação. A portabilidade é um requisito verificável, não apenas uma interface.

## 9. State machine e Evaluator-Optimizer

Persistir cada estado e controlar transições em código. Isso possibilita recuperar interrupções, limitar tentativas e identificar precisamente onde a execução falhou.

```typescript
type TaskStatus =
  | 'pending'
  | 'specifying'
  | 'planning'
  | 'implementing'
  | 'validating'
  | 'reviewing'
  | 'repairing'
  | 'awaiting_approval'
  | 'completed'
  | 'blocked'
  | 'failed'
```

```text
PENDING → PLANNING → IMPLEMENTING → VALIDATING
                                         │
                         falha ──────────┤
                           ↓             ▼
                       REPAIRING ←── REVIEWING
                           │             │
                           └→ VALIDATING │ aprovado
                                         ▼
                                  AWAITING_APPROVAL
                                         │
                                         ▼
                                     COMPLETED
```

### Loop de avaliação independente

```typescript
async function implementWithFeedback(task: Task) {
  await developer.execute(task)

  const maxRepairs = 3
  for (let repairs = 0; repairs <= maxRepairs; repairs++) {
    const validation = await qualityGate.run(task)
    const review = validation.passed
      ? await reviewer.execute(task)
      : null

    if (validation.passed && review?.approved) {
      return { status: 'awaiting_approval' }
    }

    if (repairs === maxRepairs) break

    await repairAgent.execute({
      task,
      feedback: validation.passed
        ? review?.findings
        : validation.errors,
    })
  }

  return { status: 'blocked' }
}
```

> Pseudocódigo ilustrativo. O limite acima permite três correções e valida a última delas antes de bloquear. Em produção, persistir estados, tentativas, resultados, timeouts e detectar falta de progresso.

## 10. Quality Gates

A capacidade de validar software é mais importante do que a quantidade de agentes.

| Gate | Validação | Tipo |
| --- | --- | --- |
| Specification | Requisitos completos e consistentes | IA + regras |
| Lint | Padrões de código | Determinístico |
| Type | Tipagem ou análise estática compatível com a linguagem | Determinístico |
| Unit Test | Comportamentos isolados | Determinístico |
| Integration | Banco de dados e serviços | Determinístico |
| E2E | Comportamento completo | Determinístico |
| Architecture | Limites e dependências | Determinístico |
| Security | Vulnerabilidades e permissões | Ferramentas + IA |
| Regression | Funcionalidades existentes | Determinístico |
| Acceptance | Atendimento aos requisitos | Testes + IA |
| Review | Qualidade e manutenibilidade | IA + humano |

### Exemplo de comandos para um produto Node.js (ilustrativo)

```bash
pnpm lint
pnpm typecheck
pnpm test:unit
pnpm test:integration
pnpm test:e2e
pnpm build
```

Os comandos devem corresponder aos scripts e ferramentas de cada produto. Transformar regras arquiteturais em verificações executáveis: por exemplo, impedir dependências diretas de módulos de domínio em bibliotecas de persistência, autenticação ou infraestrutura quando essa separação fizer parte da arquitetura aprovada. Utilizar ferramentas de análise estática e testes arquiteturais compatíveis com a stack.

> **Regra:** sempre que possível, transformar instruções em verificações executáveis.

## 11. Holdout Scenarios

Manter cenários independentes fora do workspace acessível ao implementador. O agente não deve conseguir modificar os critérios pelos quais sua implementação será aprovada.

| Cenário independente | Resultado esperado |
| --- | --- |
| Empresa A consulta registros de B | Acesso negado |
| Usuário altera tenant ID para acessar outro tenant | Acesso negado |
| Usuário sem permissão envia convite | Acesso negado |
| Dois convites idênticos simultâneos | Apenas um convite ativo, conforme regra de negócio |
| Convite expirado utilizado | Operação rejeitada |
| Operação falha durante transação | Estado consistente |

```text
software-factory/
├── Workspace de desenvolvimento
│   ├── Código
│   └── Testes públicos
└── Ambiente de avaliação protegido
    ├── Testes independentes
    ├── Cenários de segurança
    └── Testes de regressão
```

A proteção deve ser real: repositório ou executor separado, credenciais distintas, configuração de CI protegida e relatórios que forneçam feedback suficiente sem expor os testes integralmente. Priorizar autenticação, autorização, transações e multi-tenancy.

## 12. Configuração declarativa

Exemplo de .factory/config.yaml: contrato proposto para a fábrica, independente das configurações nativas de qualquer runtime. Identificadores e comandos são ilustrativos e precisam ser homologados no ambiente de destino.

```yaml
version: 1
project:
  name: example-project
  baseBranch: main
runtime:
  defaultRuntime: runtime-a
  allowedRuntimes: [runtime-a, runtime-b]
  fallbackOn: [unavailable, rate-limit]
  maxRunCost: 10 # exemplo, moeda definida abaixo
  currency: USD
  roles:
    planner: [runtime-a, runtime-b]
    developer: [runtime-a, runtime-b]
    reviewer: [runtime-b, runtime-a]
    repair: [runtime-a, runtime-b]
  maxConcurrentAgents: 2
  maxRepairAttempts: 3
  taskTimeoutMinutes: 30
workspace:
  strategy: git-worktree
  cleanupOnSuccess: true
  retainOnFailure: true
workflow:
  specification: true
  planning: true
  implementation: true
  codeReview: true
  securityReview: risk-based
qualityGates:
  lint:
    command: pnpm lint
    required: true
  typecheck:
    command: pnpm typecheck
    required: true
  tests:
    command: pnpm test
    required: true
  build:
    command: pnpm build
    required: true
permissions:
  productionAccess: false
  autoMerge: false
  modifyQualityGates: false
  modifyAcceptanceTests: false
approval:
  beforeHighRiskImplementation: true
  beforeMerge: true
  beforeProductionDeploy: true
```

> As permissões precisam ser aplicadas pelo runtime, sandbox e CI. Não basta declará-las no YAML.

Os IDs dos runtimes apontam para entradas de um registro administrado pelo operador. Modelo, endpoint, método de autenticação e capacidades são configurados por adaptador, sem armazenar segredos no YAML. Caso o custo não possa ser medido com precisão, aplicar limites conservadores de uso e encaminhar incertezas para supervisão. Os comandos acima ilustram um produto Node.js; cada integração fornece seus próprios gates.

## 13. Continuous Harness Improvement

Quando um agente cometer um erro recorrente, a fábrica deve produzir uma proposta de melhoria estrutural.

| Erro observado | Melhoria da fábrica |
| --- | --- |
| Esqueceu de validar entrada | Regra arquitetural ou teste |
| Quebrou isolamento multi-tenant | Cenário de regressão |
| Criou abstração desnecessária | Regra de revisão arquitetural |
| Usou API descontinuada | Atualização de skill ou documentação |
| Alterou arquivos fora do escopo | Restrição de workspace |
| Criou testes que sempre passam | Testes independentes e mutation testing |
| Repetiu a mesma correção | Detecção de falta de progresso |

```text
Falha → Análise de causa raiz → Identificação de padrão
      → Proposta de melhoria → Revisão humana
      → Novo teste, skill, regra ou ferramenta
      → Menor probabilidade de reincidência
```

O agente de melhoria não deve poder alterar e aprovar sozinho as regras que controlam os demais agentes.

## 14. CLI proposta

Os comandos abaixo representam a interface desejada da futura fábrica, não comandos de um runtime de IA existente.

```bash
factory init
factory project add ./example-project
factory plan --project example-project --issue 42
factory run --project example-project --issue 42
factory status
factory logs task-42
factory resume task-42
factory retry task-42 --stage validation
factory start --project example-project --concurrency 2
```

O fluxo ideal é adicionar issues aprovadas ao backlog e permitir que a fábrica as processe conforme prioridades, dependências e limites de execução.

## 15. Roadmap de implementação

Estimativa indicativa de quatro semanas para uma primeira versão, não garantia de prazo. A duração depende da disponibilidade e da maturidade dos testes existentes.

**Fase 1 · Semana 1**

### MVP: execução controlada

| Tarefa | Prioridade |
| --- | --- |
| CLI do orquestrador | P0 |
| Implementar contrato canônico, adaptador inicial e adaptador de teste | P0 |
| Git Worktree Manager | P0 |
| Contratos de entrada e saída | P0 |
| Executar quality gates | P0 |
| Repair Loop limitado | P0 |
| Persistir logs | P0 |

**Resultado:** Desenvolver uma tarefa automaticamente em branch isolada.

**Fase 2 · Semana 2**

### Orquestração

| Tarefa | Prioridade |
| --- | --- |
| State machine persistida (ex.: SQLite) | P0 |
| Planner Agent | P0 |
| Reviewer Agent | P0 |
| DAG Scheduler | P1 |
| Controle de concorrência | P1 |
| Recuperação de tarefas interrompidas | P1 |
| Limites e detecção de falta de progresso | P0 |

**Resultado:** Executar múltiplas tarefas respeitando dependências.

**Fase 3 · Semana 3**

### Integração com gestão de tarefas e código

| Tarefa | Prioridade |
| --- | --- |
| Buscar tarefas aprovadas no tracker | P0 |
| Atualizar status | P1 |
| Criar commits | P0 |
| Criar pull requests | P0 |
| Consultar CI | P0 |
| Processar feedback de revisão | P1 |

**Resultado:** Transformar issues aprovadas em pull requests.

**Fase 4 · Semana 4**

### Engenharia de qualidade

| Tarefa | Prioridade |
| --- | --- |
| Risk-Based Routing | P0 |
| Security Reviewer | P0 |
| Holdout Scenarios | P1 |
| Testes arquiteturais | P1 |
| Registro de métricas | P1 |
| Harness Improvement Agent | P1 |
| Homologar segundo runtime real e executar teste de troca | P0 |

**Resultado:** Evoluir a fábrica com base nas falhas observadas.

**Fase 5 · Futuro**

### Evolução após validação

| Tarefa | Prioridade |
| --- | --- |
| Dashboard operacional | Futuro |
| Execução distribuída e ambientes efêmeros | Futuro |
| Escalar runtimes, provedores e produtos já homologados | Futuro |

**Resultado:** Escalar somente após comprovar valor e confiabilidade.

## 16. Custos, capacidade e consumo de IA

Evitar gastar mais tokens coordenando agentes do que desenvolvendo funcionalidades. Começar com uma configuração conservadora.

| Parâmetro | Configuração inicial |
| --- | --- |
| Agentes concorrentes | 2 |
| Tentativas de correção | 3 |
| Revisores por tarefa normal | 1 |
| Revisores por tarefa crítica | 2 |
| Agentes por tarefa simples | 1 |
| Aprovação humana de merge | Sim |
| Deploy autônomo em produção | Não |

Usar modelos mais capazes para arquitetura e tarefas complexas e modelos econômicos para atividades mecânicas, quando disponíveis. Os mecanismos de autenticação, cotas e faturamento variam por runtime e provedor. Considerar assinaturas, APIs tarifadas, infraestrutura própria e custos de revisão. Validar termos de uso e limites de automação antes de dimensionar.

Dimensionar a concorrência conforme CPU, memória, armazenamento, capacidade dos ambientes de execução, limites do provedor e carga dos builds e testes. Dois workers constituem um parâmetro inicial de referência, não uma capacidade garantida. Ajustar a concorrência com base na telemetria e no orçamento.

Comparar runtimes em um conjunto fixo de tarefas usando taxa de aprovação, tempo de execução, custo por entrega e intervenções humanas. Registrar custo desconhecido como desconhecido, não como zero. Definir limites por tarefa e por projeto, e interromper novas execuções quando a política de orçamento for atingida.

## 17. Métricas de eficácia

Não medir produtividade por linhas de código geradas. O objetivo é entregar software confiável com menor custo e tempo.

| Métrica | O que mede |
| --- | --- |
| Lead Time | Tempo entre issue e entrega |
| First Pass Rate | Tarefas aprovadas na primeira validação |
| Autonomous Completion Rate | Tarefas concluídas sem intervenção durante a implementação |
| Repair Rate | Frequência de correções |
| Human Intervention Rate | Necessidade de intervenção humana |
| Cost per Feature | Custo de IA por funcionalidade |
| Escaped Defects | Defeitos não identificados antes da entrega |
| Regression Rate | Regressões introduzidas |
| Review Acceptance Rate | Alterações aceitas na revisão |
| Human Review Time | Tempo humano gasto revisando |

Comparar com um baseline de desenvolvimento manual e acompanhar tanto a velocidade quanto os defeitos.

## 18. Estratégia de adoção e validação

Selecionar um projeto piloto representativo, com controle de versão, testes automatizados, documentação arquitetural e processo de revisão estabelecido. A adoção deve começar com tarefas de baixo risco e escopo delimitado, expandindo para funcionalidades mais complexas somente após a validação dos controles operacionais.

### Pré-requisitos de integração

| Dimensão | Requisito mínimo |
| --- | --- |
| Repositório | Controle de versão, branch de integração definida e instruções de contribuição |
| Ambiente | Bootstrap reproduzível, dependências versionadas e credenciais de teste segregadas |
| Qualidade | Comandos automatizados de validação e critérios de aceitação verificáveis |
| Governança | Políticas de acesso, revisão, aprovação, auditoria e escalonamento de falhas |
| Operação | Limites de concorrência, orçamento, timeout e retenção de evidências |

### Critérios para expansão da autonomia

Estabelecer uma linha de base de tempo de entrega, custo, qualidade e esforço de revisão. Executar um conjunto representativo de tarefas e comparar os resultados. Expandir a autonomia somente quando os controles de segurança, recuperação e qualidade forem demonstrados, sem regressões inaceitáveis nem aumento desproporcional de custos. Definir metas quantitativas conforme o contexto operacional de cada organização.

### Ordem recomendada

```text
01. Harness Engineering
02. Contrato de agentes e adaptador inicial
03. Evaluator-Optimizer
04. Quality Gates
05. Git Worktrees
06. State Machine
07. Spec-Driven Development
08. DAG Scheduler
09. Integração com gestão de tarefas e código
10. Holdout Scenarios
11. Continuous Harness Improvement
12. Homologação de múltiplos runtimes
13. Multi-Project Orchestration
```

> Antes de integrar qualquer produto, validar os comandos de build e teste, as dependências, os requisitos de segurança e as políticas de acesso. Esta documentação é uma arquitetura de referência, não uma implementação operacional já validada.

Começar com uma fábrica supervisionada, medir a confiabilidade das entregas e aumentar progressivamente a autonomia. Não iniciar com uma Dark Software Factory completamente autônoma, sem revisão humana.

**O critério de sucesso é a capacidade de delegar trabalho de engenharia com segurança, previsibilidade, qualidade e eficiência econômica.**

### Critério adicional: independência tecnológica

Executar o mesmo conjunto de tarefas com dois runtimes homologados, sem alterar o núcleo do orquestrador nem os gates de aceitação. Verificar retomada por checkpoint, diferenças de capacidades, restrições de dados e ausência de dependência de formatos proprietários no estado canônico. A equivalência funcional deve ser medida, não presumida.

## 19. Referências

Fontes técnicas e exemplos de ferramentas para aprofundamento. A presença de um projeto nesta lista não constitui recomendação exclusiva nem comprovação de compatibilidade. Confirmar APIs, versões, licenças, termos e opções de execução na documentação oficial antes da integração.

- [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/)
- [OpenAI — Symphony (artigo)](https://openai.com/index/open-source-codex-orchestration-symphony/)
- [OpenAI — Symphony (repositório)](https://github.com/openai/symphony)
- [OpenAI — Codex (repositório)](https://github.com/openai/codex)
- [GitHub — Spec Kit](https://github.com/github/spec-kit)
- [StrongDM — Software Factory](https://factory.strongdm.ai/)
- [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- [OpenCode — agente de desenvolvimento](https://opencode.ai/)
- [Claude Code — agente de desenvolvimento](https://github.com/anthropics/claude-code)
- [Aider — agente de desenvolvimento](https://aider.chat/)

---

*Agentic Software Factory · Planejamento técnico, não implementação validada.*
