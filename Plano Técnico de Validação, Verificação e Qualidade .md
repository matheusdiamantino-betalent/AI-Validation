# Plano Técnico de Validação, Verificação e Qualidade  
## Microserviço IA — Geração de Questões DLS

<p>
  <img src="https://img.shields.io/badge/microservice-DLS%20AI-2563eb?style=for-the-badge" />
  <img src="https://img.shields.io/badge/domain-PDF%20Questions-7c3aed?style=for-the-badge" />
  <img src="https://img.shields.io/badge/focus-validation%20%26%20quality-22d3ee?style=for-the-badge" />
</p>

---

# 1. Objetivo

> [!IMPORTANT]
> Este documento organiza a estratégia técnica de validação, verificação, qualidade e evolução do microserviço IA de geração de questões da DLS.

Estabelecer uma base objetiva para validar contratos, funções, ingestão PDF, associação questão/gabarito, geração IA, persistência, snapshots, pipeline de testes e produção.

O plano cobre:

- contratos;
- ingestão PDF;
- parsing;
- associação questão/gabarito;
- geração IA;
- validação jurídica;
- persistência;
- observabilidade;
- pipeline CI/CD;
- produção.

---

# 2. Objetivos Técnicos

## Garantir

- determinismo operacional;
- estabilidade estrutural;
- alinhamento entre questão e resposta;
- integridade jurídica;
- rastreabilidade;
- previsibilidade do pipeline;
- prevenção de regressões.

## Evitar

- quebra silenciosa de contratos;
- desalinhamento PDF/gabarito;
- geração inconsistente;
- referências jurídicas inválidas;
- regressões de parsing;
- outputs instáveis;
- falhas sem rastreabilidade.

---

# 3. Arquitetura de Validação

```txt
PDF Questões
    ↓
Extração PDF
    ↓
Normalização
    ↓
Parsing de Questões
    ↓
Parsing de Gabarito
    ↓
Associação Questão ↔ Resposta
    ↓
Classificação Jurídica
    ↓
Composição de Contexto
    ↓
Geração IA
    ↓
Validação Jurídica
    ↓
Review Final
    ↓
Persistência
    ↓
Renderização / Snapshot
    ↓
Output Final DLS
```

---

# 4. Camadas de Validação

# 4.1 Contratos

## Objetivo

Garantir compatibilidade estrutural entre serviços, banco, Redis, OpenAI e DLS.

## Contratos Críticos

```txt
AuthUser
CreateIngestionInput
IngestionRecord
ProcessQuestionDto
GeneratedQuestion
AnswerKey
LegalEvidence
QuestionClassification
RenderedOutput
```

## Validações

- campos obrigatórios;
- enums;
- nullable/optional;
- compatibilidade DB;
- compatibilidade payload DLS;
- serialização;
- versionamento.

## Melhorias

- eliminar `unknown` fora da borda;
- centralizar schemas;
- snapshots estruturais;
- fixtures versionadas.

---

# 4.2 Testes Unitários

## Objetivo

Garantir determinismo isolado de cada componente.

## Escopos

### Parsing PDF

```txt
pdf-fixture-reader
pdf-fixture-text-normalizer
question-text-metadata
true-false-commented-question-parser
```

### Gabarito

```txt
answer-key-processing
answer-key-candidates
question-answer-associations
```

### Estrutura de Questão

```txt
generated-question-structure
classification-structure-validation
generated-question-rendered-output
```

## Casos Obrigatórios

- PDF vazio;
- OCR degradado;
- quebra de página;
- questão anulada;
- questão sem alternativa;
- alternativa duplicada;
- gabarito inconsistente;
- classificação inválida.

---

# 4.3 Testes de Integração

## Objetivo

Validar ciclos completos reais do pipeline.

## Fluxos

```txt
PDF + Gabarito
→ Extração
→ Parsing
→ Associação
→ Classificação
→ Contexto Jurídico
→ OpenAI
→ Validação
→ Persistência
→ Snapshot
```

## Integrações Críticas

```txt
paired-pdf-processing.integration.spec.ts
paired-pdf-batch-processing.integration.spec.ts
openai-question-generation.integration.spec.ts
legal-agent-context.integration.spec.ts
```

## Critérios

- toda questão possui resposta;
- snapshots estáveis;
- nenhuma questão órfã;
- estrutura válida;
- classificação consistente;
- renderização íntegra.

---

# 4.4 Ingestão Operacional

## Objetivo

Validar ciclo completo de ingestão e processamento.

## Fluxo

```txt
POST /ingestion
→ auth
→ persistência
→ Redis enqueue
→ processor
→ IA
→ completed | failed
```

## Lifecycle

```ts
type IngestionStatus =
  | 'created'
  | 'queued'
  | 'processing'
  | 'completed'
  | 'failed';
```

## Metadados Operacionais

```txt
id
status
userId
payload
errorCode
errorMessage
startedAt
completedAt
createdAt
updatedAt
```

## Validações

- transições válidas;
- idempotência;
- reprocessamento;
- falha parcial;
- retry seguro;
- duplicidade Redis.

---

# 4.5 Qualidade IA

## Objetivo

Garantir consistência técnica e jurídica das questões geradas.

## Gates Obrigatórios

```txt
Gate 1 → Estrutura
Gate 2 → Associação com gabarito
Gate 3 → Preservação textual
Gate 4 → Classificação jurídica
Gate 5 → Referência legal
Gate 6 → Resposta correta
Gate 7 → Justificativa
Gate 8 → Renderização
Gate 9 → Segurança output
Gate 10 → Aprovação final
```

## Critérios

- questão válida;
- resposta compatível;
- ausência de hallucination jurídica;
- ausência de vazamento interno;
- estrutura JSON íntegra;
- renderização estável.

---

# 4.6 Observabilidade

## Objetivo

Garantir rastreabilidade operacional e diagnóstico rápido.

## Métricas

```txt
tempo por PDF
taxa de falha
tokens utilizados
latência OpenAI
custo estimado
questões geradas
questões rejeitadas
tempo médio de pipeline
```

## Logs Estruturados

```txt
ingestionId
userId
questionNumber
agentName
step
status
durationMs
tokens
errorCode
```

## Alertas

- OpenAI indisponível;
- Redis indisponível;
- DB indisponível;
- lote travado;
- divergência questão/gabarito;
- alta taxa de falha.

---



---

# 4.7 Matriz Técnica de Validações e Verificações

## Objetivo

Definir, de forma objetiva, o que será validado em cada escopo do microserviço, quais evidências serão produzidas e quais falhas devem bloquear evolução, merge ou deploy.

A validação deve cobrir três níveis:

```txt
Validação de Contrato     → o formato é compatível?
Validação de Comportamento → a função executa corretamente?
Validação Operacional      → o fluxo funciona em ambiente real?
```

---

## 4.7.1 Modelo de Contrato Externo

### Objetivo

Garantir compatibilidade entre aplicação DLS e microserviço IA.

### Escopo

```txt
requisição HTTP
autenticação
payload de entrada
resposta síncrona
status assíncrono
output final
erros padronizados
```

### Deve ser validado

| Item | Validação |
|---|---|
| Headers | autenticação, content-type, correlation id |
| Body | campos obrigatórios, tipos, limites e payload aceito |
| Status HTTP | sucesso, erro de validação, erro operacional e erro interno |
| Response | shape estável e versionado |
| Error Response | código, mensagem segura e rastreável |
| Versionamento | compatibilidade com `v1` |
| Idempotência | reenvio seguro quando aplicável |

### Contrato mínimo recomendado

```ts
type ExternalIngestionRequest = {
  source: 'dls';
  userId: number;
  fileId?: string;
  fileName?: string;
  payload: unknown;
  correlationId?: string;
};

type ExternalIngestionResponse = {
  ingestionId: string;
  status: 'created' | 'queued';
  receivedAt: string;
};
```

### Critérios de bloqueio

```txt
campo obrigatório ausente
tipo incompatível
resposta sem ingestionId
erro sem código rastreável
mudança breaking sem versionamento
```

---

## 4.7.2 Validação de Funções Puras

### Objetivo

Garantir previsibilidade em funções utilitárias e transformações determinísticas.

### Escopo

```txt
text.utils
number.utils
legal-reference.utils
pdf normalizer
question metadata
classification validators
rendered output validators
```

### Deve ser validado

| Categoria | Validação |
|---|---|
| Entrada válida | retorno esperado |
| Entrada vazia | fallback controlado |
| Entrada inválida | erro conhecido ou resultado seguro |
| Normalização | preserva semântica |
| Ordenação | resultado determinístico |
| Regex/parsing | casos positivos e negativos |
| Formatação | output estável |

### Critérios

```txt
sem dependência externa
sem acesso a DB/Redis/OpenAI
sem efeito colateral
mesma entrada gera mesma saída
```

---

## 4.7.3 Validação de DTOs e Schemas

### Objetivo

Impedir que payload inválido avance para o pipeline.

### Escopo

```txt
process-question.dto
ingestion.contracts
agent.contracts
langchain.model
application-question-pending
```

### Deve ser validado

| Item | Validação |
|---|---|
| Required fields | presença obrigatória |
| Optional fields | ausência aceita sem quebrar fluxo |
| Enums | valores permitidos |
| Arrays | tamanho mínimo e máximo |
| Strings | vazias, longas e inválidas |
| Payload | limite de tamanho e estrutura |
| Datas | formato ISO quando externo |
| Unknown | validação na borda antes do uso interno |

### Critérios de bloqueio

```txt
DTO aceita payload inválido
campo externo não versionado
tipo interno diverge do contrato HTTP
schema não cobre caso real de fixture
```

---

## 4.7.4 Validação de DAOs

### Objetivo

Garantir persistência correta, mapeamento estável e ausência de regra de negócio em acesso a dados.

### Escopo

```txt
ingestion.dao
application-question-pending.dao
document-embeddings.dao
id-resolution.dao
llm-operational-snapshot.dao
```

### Deve ser validado

| Operação | Validação |
|---|---|
| insert | campos persistidos corretamente |
| update | atualização parcial segura |
| find | retorno mapeado para contrato interno |
| list | paginação e ordenação |
| not found | retorno controlado |
| transaction | consistência em erro |
| mapping | snake_case DB → camelCase TS |

### Critérios de bloqueio

```txt
DAO chama serviço externo
DAO contém regra de IA
DAO retorna shape diferente do contrato
DAO permite status inválido
persistência sem teste de erro
```

---

## 4.7.5 Validação de Services

### Objetivo

Garantir que os services orquestrem fluxo sem acumular responsabilidades indevidas.

### Escopo

```txt
ingestion.service
ai.service
ai-pdf.service
application-question-pending.service
agents-flow-orchestrator.service
legal-context-composer.service
legal-knowledge-ingestion.service
answer-key-legal-validation.service
legal-reference-validation.service
```

### Deve ser validado

| Comportamento | Validação |
|---|---|
| orquestração | ordem correta das chamadas |
| erro de dependência | falha tratada e rastreável |
| retorno | contrato interno consistente |
| estado | transições válidas |
| fallback | comportamento seguro |
| observabilidade | correlation id preservado |
| idempotência | reexecução segura quando aplicável |

### Critérios de bloqueio

```txt
service mistura parsing, persistência e chamada externa sem fronteira
service retorna estrutura não validada
erro externo vira erro genérico sem contexto
transição operacional inválida
```

---

## 4.7.6 Validação de Agents IA

### Objetivo

Garantir que cada agente tenha entrada, saída e responsabilidade verificáveis.

### Escopo

```txt
pdf-extraction.agent
classification.agent
answer-key.agent
legal-search.agent
statement-adaptation.agent
id-resolution.agent
final-question-review.agent
```

### Deve ser validado

| Agent | Validação principal |
|---|---|
| PDF Extraction | texto extraído, páginas, limites e falhas |
| Classification | área jurídica, norma, artigo e confiança |
| Answer Key | alternativa correta, anulada ou inconsistente |
| Legal Search | fonte oficial, referência e evidência |
| Statement Adaptation | preservação do sentido original |
| ID Resolution | associação correta entre entidades |
| Final Review | aprovação, rejeição e motivo |

### Critérios comuns

```txt
input explícito
output tipado
erro conhecido
sem output parcial inválido
sem hallucination não marcada
sem vazamento de prompt
```

---

## 4.7.7 Validação do Ciclo PDF

### Objetivo

Garantir que a leitura do PDF gere uma base confiável para geração de questões.

### Etapas

```txt
arquivo
→ extração
→ normalização
→ segmentação
→ identificação de questão
→ identificação de alternativas
→ metadados textuais
```

### Deve ser validado

| Etapa | Validação |
|---|---|
| Arquivo | existência, extensão, tamanho |
| Extração | texto recuperado e páginas processadas |
| Normalização | remoção de ruído sem perda semântica |
| Segmentação | início/fim de questão |
| Alternativas | A-E ou certo/errado |
| Numeração | sequência e duplicidade |
| Metadados | banca, prova, ano e origem quando possível |

### Casos obrigatórios

```txt
PDF com múltiplas colunas
PDF com quebra de página
PDF com questão comentada
PDF com OCR degradado
PDF com imagem/tabela
PDF com questão anulada
PDF com numeração inconsistente
```

---

## 4.7.8 Validação Questão ↔ Gabarito

### Objetivo

Garantir alinhamento entre questão extraída e resposta oficial.

### Deve ser validado

| Item | Validação |
|---|---|
| Quantidade | questões detectadas vs respostas detectadas |
| Sequência | numeração compatível |
| Associação | cada questão tem uma resposta |
| Duplicidade | resposta duplicada sinalizada |
| Ausência | questão sem gabarito bloqueia geração |
| Anulação | questão anulada tratada explicitamente |
| Reaplicação | gabarito correto para prova correta |

### Critérios de bloqueio

```txt
questão sem resposta
resposta sem questão
gabarito de prova incompatível
duplicidade não resolvida
associação inferida sem evidência
```

---

## 4.7.9 Validação da Questão Gerada

### Objetivo

Garantir que a questão gerada seja válida, aplicável e compatível com a DLS.

### Deve ser validado

| Dimensão | Validação |
|---|---|
| Estrutura | enunciado, alternativas, resposta, justificativa |
| Resposta | compatível com gabarito |
| Semântica | preserva núcleo da questão original |
| Jurídica | referência consistente |
| Classificação | área/norma/artigo coerentes |
| Segurança | sem prompt, logs ou metadados internos |
| Renderização | output legível e estável |
| Persistência | pronta para pendência/aplicação |

### Critérios de bloqueio

```txt
sem resposta correta
alternativas duplicadas
justificativa incompatível
referência jurídica inventada
classificação inválida
texto final com instruções internas
JSON inválido
```

---

## 4.7.10 Validação de Output e Snapshot

### Objetivo

Tratar output final como contrato externo estável.

### Deve ser validado

| Artefato | Validação |
|---|---|
| JSON | schema, campos e ordenação |
| TXT/DOCX quando aplicável | leitura, agrupamento e renderização |
| Manifest | arquivos gerados e rastreabilidade |
| Snapshot | estabilidade estrutural |
| Batch summary | contagem, falhas e métricas |
| Diretórios | organização por classificação jurídica |

### Critérios

```txt
snapshot deve falhar em mudança estrutural
manifest deve refletir todos os outputs
batch summary deve apontar sucesso/falha por item
output não pode depender de ordem não determinística
```

---

## 4.7.11 Validação de Observabilidade Operacional

### Objetivo

Garantir diagnóstico técnico sem depender de inspeção manual.

### Deve ser validado

| Escopo | Validação |
|---|---|
| Logs | correlation id, ingestionId e step |
| Métricas | duração, erro, tokens e custo |
| Health | DB, Redis e OpenAI |
| Readiness | dependências essenciais disponíveis |
| Dashboard | histórico, snapshot e resumo |
| Alertas | falhas críticas e degradação |

### Critérios de bloqueio

```txt
erro sem ingestionId
lote travado sem alerta
falha OpenAI sem métrica
processor sem log de etapa
ausência de status final
```

---

## 4.7.12 Validação de Produção

### Objetivo

Garantir que deploy seja seguro e observável.

### Smoke Tests

```txt
health endpoint
readiness endpoint
conectividade DB
conectividade Redis
conectividade OpenAI
criação mínima de ingestion
consulta de status
```

### Verificações pós-deploy

```txt
taxa de erro
latência
fila Redis
ingestions travadas
uso de tokens
respostas inválidas
logs de exceção
```

### Critérios de rollback

```txt
erro crítico em health/readiness
aumento relevante de falhas
fila crescendo sem consumo
falhas de contrato externo
perda de rastreabilidade
```

---

## 4.7.13 Matriz Consolidada de Escopos

| Escopo | Tipo | Evidência | Bloqueia PR? | Bloqueia Deploy? |
|---|---|---|---|---|
| Contrato externo | contrato | contract spec | sim | sim |
| DTO/schema | unidade | spec | sim | sim |
| Funções puras | unidade | spec/cases | sim | não necessariamente |
| DAO | unidade/integração | spec DB | sim | sim |
| Service | unidade | spec com mocks | sim | sim |
| Agents | unidade/integração | spec + fixture | sim | sim |
| PDF parsing | integração | fixture + snapshot | sim | sim |
| Gabarito | integração | fixture + cases | sim | sim |
| Associação | integração | manifest | sim | sim |
| Questão gerada | qualidade | snapshot + validator | sim | sim |
| OpenAI real | integração externa | execução controlada | não em todo PR | sim em release |
| Observabilidade | operacional | health/metrics/logs | sim | sim |
| Produção | smoke | relatório pós-deploy | não | sim |

---

## 4.7.14 Checklist Técnico por PR

```txt
[ ] contrato externo preservado
[ ] DTO/schema validado
[ ] função pura testada com casos positivos e negativos
[ ] service testado com fluxo feliz e falha
[ ] DAO sem regra de negócio
[ ] agent com input/output explícito
[ ] PDF fixture atualizado quando necessário
[ ] snapshot revisado conscientemente
[ ] batch summary consistente
[ ] logs preservam correlation id
[ ] erro tem código rastreável
[ ] pipeline local executado
```

---

## 4.7.15 Definição de Pronto

Uma alteração só deve ser considerada pronta quando:

```txt
o contrato está explícito
o comportamento está testado
a falha está tratada
o output está validado
a rastreabilidade está preservada
o snapshot representa a intenção
o pipeline bloqueia regressão
```



---

# 4.8 Diagramas de Validação

## 4.8.1 Fluxo Técnico de Validação do Microserviço

```mermaid
%%{init: {
  "theme": "dark",
  "themeVariables": {
    "background": "#050b16",
    "primaryColor": "#0f172a",
    "primaryTextColor": "#e0f2fe",
    "primaryBorderColor": "#22d3ee",
    "lineColor": "#38bdf8",
    "secondaryColor": "#111827",
    "tertiaryColor": "#1e1b4b",
    "fontFamily": "Inter, Arial"
  }
}}%%
flowchart TD
    A["Entrada DLS"] --> B["Contrato Externo"]
    B --> C["Ingestion"]
    C --> D["PDF Extraction"]
    D --> E["Text Normalization"]
    E --> F["Question Parsing"]
    F --> G["Answer Key Parsing"]
    G --> H["Question ↔ Answer Association"]
    H --> I["Legal Classification"]
    I --> J["Legal Context"]
    J --> K["AI Generation"]
    K --> L["Legal Validation"]
    L --> M["Final Review"]
    M --> N["Persistence"]
    N --> O["Snapshot / Rendered Output"]
    O --> P["Output Final DLS"]

    B -. valida .-> V1["Contract Specs"]
    F -. valida .-> V2["PDF Fixtures"]
    H -. valida .-> V3["Association Manifest"]
    K -. valida .-> V4["AI Output Validator"]
    L -. valida .-> V5["Legal Evidence"]
    O -. valida .-> V6["Snapshot Contract"]

    classDef flow fill:#0f172a,stroke:#22d3ee,color:#e0f2fe,stroke-width:2px;
    classDef validation fill:#1e1b4b,stroke:#a78bfa,color:#f5f3ff,stroke-width:2px;
    classDef final fill:#052e16,stroke:#84cc16,color:#dcfce7,stroke-width:2px;

    class A,B,C,D,E,F,G,H,I,J,K,L,M,N,O flow;
    class V1,V2,V3,V4,V5,V6 validation;
    class P final;
```

## 4.8.2 Mapa de Gates de Qualidade

```mermaid
%%{init: {
  "theme": "dark",
  "themeVariables": {
    "background": "#050b16",
    "primaryColor": "#111827",
    "primaryTextColor": "#f8fafc",
    "primaryBorderColor": "#a78bfa",
    "lineColor": "#22d3ee",
    "fontFamily": "Inter, Arial"
  }
}}%%
flowchart LR
    G1["Gate 1<br/>Estrutura"] --> G2["Gate 2<br/>Gabarito"]
    G2 --> G3["Gate 3<br/>Preservação Textual"]
    G3 --> G4["Gate 4<br/>Classificação Jurídica"]
    G4 --> G5["Gate 5<br/>Referência Legal"]
    G5 --> G6["Gate 6<br/>Resposta Correta"]
    G6 --> G7["Gate 7<br/>Justificativa"]
    G7 --> G8["Gate 8<br/>Renderização"]
    G8 --> G9["Gate 9<br/>Segurança Output"]
    G9 --> G10["Gate 10<br/>Aprovação Final"]

    classDef gate fill:#111827,stroke:#22d3ee,color:#e0f2fe,stroke-width:2px;
    classDef legal fill:#1e1b4b,stroke:#a78bfa,color:#f5f3ff,stroke-width:2px;
    classDef final fill:#052e16,stroke:#84cc16,color:#dcfce7,stroke-width:2px;

    class G1,G2,G3 gate;
    class G4,G5,G6,G7 legal;
    class G8,G9 gate;
    class G10 final;
```

## 4.8.3 Matriz Visual de Bloqueios

```mermaid
%%{init: {
  "theme": "dark",
  "themeVariables": {
    "background": "#050b16",
    "primaryColor": "#0f172a",
    "primaryTextColor": "#e0f2fe",
    "primaryBorderColor": "#22d3ee",
    "lineColor": "#38bdf8",
    "fontFamily": "Inter, Arial"
  }
}}%%
flowchart TD
    A["Validação"] --> B{"Falha crítica?"}
    B -- "Sim" --> C["Bloqueia PR"]
    B -- "Não" --> D{"Afeta deploy?"}
    D -- "Sim" --> E["Bloqueia Release"]
    D -- "Não" --> F["Registrar melhoria"]
    C --> G["Corrigir + Reexecutar"]
    E --> G
    F --> H["Backlog técnico controlado"]

    classDef root fill:#0f172a,stroke:#22d3ee,color:#e0f2fe,stroke-width:2px;
    classDef decision fill:#111827,stroke:#a78bfa,color:#f8fafc,stroke-width:2px;
    classDef block fill:#3f0b0b,stroke:#ef4444,color:#fee2e2,stroke-width:2px;
    classDef ok fill:#052e16,stroke:#84cc16,color:#dcfce7,stroke-width:2px;

    class A root;
    class B,D decision;
    class C,E,G block;
    class F,H ok;
```


---

# 5. Organização Semântica, Clean Code e Estrutura do Projeto

## Objetivo

> [!IMPORTANT]
> A organização semântica deve reduzir ambiguidade: pasta comunica fronteira, arquivo comunica responsabilidade e teste comunica comportamento protegido.

Projetar uma organização clara, previsível e sustentável para facilitar leitura, manutenção, testes e evolução do microserviço.

A estrutura deve comunicar intenção. O leitor deve conseguir entender o fluxo apenas pela árvore de pastas, nomes de arquivos e agrupamento semântico.

---

# 5.1 Princípios de Organização

## Regras Gerais

- nomes devem expressar responsabilidade;
- arquivos devem ter escopo pequeno;
- pastas devem representar domínio, camada ou capacidade técnica;
- contratos devem ficar próximos do domínio que representam;
- infraestrutura não deve vazar para regras de negócio;
- helpers de teste devem ficar fora do código produtivo;
- snapshots devem representar contrato externo estável.

## Evitar

```txt
utils genéricos demais
services com muitas responsabilidades
pastas sem critério semântico
duplicação entre src e test
helpers produtivos dentro de tests
contratos implícitos em payload unknown
arquivos com nomes vagos como handler.ts, helper.ts, manager.ts
```

---

# 5.2 Estrutura Semântica Recomendada

```txt
src
├── core
│   ├── infra
│   │   ├── database
│   │   ├── redis
│   │   └── observability
│   ├── lib
│   │   └── config
│   └── model
│       └── v1
│
├── modules
│   ├── auth
│   ├── content
│   └── health
│
├── shared
│   ├── ai
│   │   ├── infra
│   │   │   ├── agents
│   │   │   ├── controllers
│   │   │   ├── dao
│   │   │   ├── dto
│   │   │   ├── services
│   │   │   └── tools
│   │   ├── lib
│   │   └── model
│   │       └── v1
│   │
│   ├── ingestion
│   │   ├── infra
│   │   ├── model
│   │   └── processors
│   │
│   └── lib
│
└── __tests__
```

---

# 5.3 Responsabilidade por Camada

## `core`

Camada de fundação técnica da aplicação.

Deve conter:

```txt
database
redis
config
observability
express typings
infra compartilhada de baixo nível
```

Não deve conter:

```txt
regra de negócio
fluxo de geração de questão
lógica jurídica
prompt
parsing de PDF
```

---

## `modules`

Camada de módulos HTTP expostos pela aplicação.

Deve conter módulos com fronteira clara:

```txt
auth
content
health
```

Cada módulo deve seguir:

```txt
module
├── infra
│   ├── controllers
│   ├── services
│   └── clients
└── model
    └── v1
```

---

## `shared/ai`

Camada de capacidades de IA, agentes, composição jurídica, OpenAI, embeddings e validação.

Deve conter:

```txt
agents
agents-flow
legal-knowledge
legal-validation
openai
embeddings
application-question-pending
official-source tools
```

Regra central:

```txt
shared/ai não deve conhecer detalhes HTTP da DLS.
shared/ai deve operar por contratos internos claros.
```

---

## `shared/ingestion`

Camada operacional de ingestão e processamento assíncrono.

Deve conter:

```txt
controller
service
dao
processor
contracts
```

Responsabilidades:

```txt
receber solicitação
persistir ingestion
enfileirar
consumir fila
controlar status
acionar pipeline IA/PDF
registrar falhas
```

---

## `test`

Camada de validação externa, fixtures, snapshots e testes de PDF.

Deve conter:

```txt
fixtures
specs
snapshots
helpers de teste
outputs controlados
```

Não deve conter código produtivo.

---

# 5.4 Padrão de Nomenclatura

## Arquivos Produtivos

```txt
*.controller.ts       → entrada HTTP
*.service.ts          → caso de uso / orquestração
*.dao.ts              → persistência
*.agent.ts            → agente IA especializado
*.tool.ts             → ferramenta externa ou fonte oficial
*.dto.ts              → entrada validada
*.contracts.ts        → contrato estável
*.model.ts            → modelo interno
*.processor.ts        → consumo assíncrono
*.helper.ts           → apoio local e específico
*.utils.ts            → função pura e genérica
```

## Arquivos de Teste

```txt
*.spec.ts             → teste unitário
*.integration.spec.ts → teste de integração
*.cases.ts            → massa de casos
*.fixture.ts          → fixture reutilizável
*.snapshot            → contrato renderizado estável
```

---

# 5.5 Regras de Clean Code

## Serviços

Serviços devem ser pequenos e explícitos.

Um service pode:

```txt
orquestrar fluxo
chamar DAO
chamar agente
validar transição
montar output
```

Um service não deve:

```txt
parsear PDF diretamente
montar SQL complexo inline
conhecer formato interno de prompt
conter múltiplos fluxos independentes
misturar regra de negócio e observabilidade
```

---

## DAOs

DAOs devem isolar persistência.

Permitido:

```txt
insert
update
find
list
transaction
mapping DB → contrato
```

Não permitido:

```txt
chamar OpenAI
executar regra jurídica
controlar fila Redis
validar output de IA
```

---

## Agents

Agents devem ter responsabilidade única.

Exemplos:

```txt
pdf-extraction.agent.ts
classification.agent.ts
answer-key.agent.ts
legal-search.agent.ts
statement-adaptation.agent.ts
final-question-review.agent.ts
```

Cada agent deve declarar:

```txt
input
output
erro esperado
dependências externas
critérios de sucesso
```

---

## Builders

Builders devem montar estruturas finais.

Exemplo:

```txt
agents-flow-output.builder.ts
```

Responsabilidade:

```txt
normalizar saída
remover ruído
garantir shape final
preservar contrato externo
```

Não deve executar lógica pesada nem chamar serviços externos.

---

## Helpers

Helpers devem ser locais e específicos.

Bom:

```txt
question-answer-associations.ts
answer-key-candidate-validation.ts
pdf-fixture-text-normalizer.ts
```

Ruim:

```txt
common-helper.ts
ai-helper.ts
misc-utils.ts
general-utils.ts
```

---

# 5.6 Organização dos Testes

## Testes Unitários

Devem espelhar a estrutura produtiva.

```txt
src/shared/ai/infra/agents/classification.agent.ts
src/__tests__/shared/ai/infra/agents/classification.agent.spec.ts
```

## Testes de PDF

Devem ficar em `test/specs/pdf`.

```txt
test/specs/pdf
├── answer-key
├── paired-pdf
├── batch-summary
├── question-text
└── shared
```

## Fixtures

Devem ficar em `test/fixtures`.

```txt
test/fixtures/pdf
├── questions
├── answer-keys
├── helpers
└── output
```

## Snapshots

Devem representar output externo estável.

```txt
test/snapshots/pdf
└── paired-pdf
    └── application-question
```

Regra:

```txt
snapshot não é log.
snapshot é contrato.
```

---

# 5.7 Semântica do Fluxo de Geração

## Fluxo de Alto Nível

```txt
Ingestion
→ PDF Processing
→ Answer Key Processing
→ Question Association
→ Legal Classification
→ Legal Context
→ AI Generation
→ Legal Validation
→ Final Review
→ Pending Application Question
→ Rendered Output
```

## Mapeamento para Pastas

```txt
Ingestion                 → shared/ingestion
PDF Processing            → test/fixtures/pdf/helpers/paired-pdf
Answer Key Processing     → test/fixtures/pdf/helpers/answer-key
Question Association      → paired-pdf/question-answer-associations
Legal Classification      → shared/ai/infra/agents/classification.agent.ts
Legal Context             → shared/ai/infra/services/legal-knowledge
AI Generation             → shared/ai/infra/services/openai.service.ts
Legal Validation          → shared/ai/infra/services/legal-validation
Final Review              → shared/ai/infra/agents/final-question-review.agent.ts
Pending Question          → application-question-pending
Rendered Output           → generated-question-rendered-output
```

---

# 5.8 Critérios de Boa Leitura

O projeto estará semanticamente bem organizado quando:

```txt
um arquivo comunica sua função pelo nome
uma pasta comunica sua fronteira
um teste comunica o comportamento protegido
um snapshot comunica contrato externo
um service comunica fluxo
um DAO comunica persistência
um agent comunica especialidade
um builder comunica montagem
```

---

# 5.9 Melhorias Estruturais Recomendadas

## Curto Prazo

```txt
padronizar nomes de contracts
separar DTO de contrato interno
documentar status de ingestion
organizar cases por comportamento
evitar helpers genéricos
```

## Médio Prazo

```txt
criar mapa de contratos
criar matriz de ownership por pasta
padronizar outputs de agents
criar validadores explícitos
formalizar snapshots como contrato
```

## Longo Prazo

```txt
separar pipeline IA em etapas auditáveis
introduzir score de qualidade
criar runbook por fluxo
automatizar análise de regressão
publicar documentação interna da arquitetura
```


# 6. Pipeline de Testes — `test/pipeline-workflow-ai`

<p>
  <img src="https://img.shields.io/badge/escopo-test%2Fpipeline--workflow--ai-22d3ee?style=for-the-badge" />
  <img src="https://img.shields.io/badge/papel-workflow%20de%20valida%C3%A7%C3%A3o-7c3aed?style=for-the-badge" />
  <img src="https://img.shields.io/badge/status-proposto-eab308?style=for-the-badge" />
</p>

> [!IMPORTANT]
> A proposta não é criar uma pipeline avulsa nem um container separado.
>
> A melhoria semântica é renomear/organizar a atual pasta `test` como:
>
> ```txt
> test/pipeline-workflow-ai
> ```
>
> Esse nome deixa explícito que ali está o workflow técnico de validação do domínio IA/PDF.

---

# 6.1 Separação Semântica Correta

```txt
src/__tests__
→ espelho técnico dos arquivos produtivos

test/pipeline-workflow-ai
→ workflow de validação do domínio IA/PDF
```

> [!TIP]
> `src/__tests__` protege implementação produtiva.  
> `test/pipeline-workflow-ai` protege o fluxo especializado de PDF, gabarito, geração, snapshots e manifests.

---

# 6.2 Papel de `src/__tests__`

## Objetivo

Validar o comportamento do código produtivo seguindo a mesma semântica de organização de `src`.

```txt
src/core
src/modules
src/shared

↓ espelhado por

src/__tests__/core
src/__tests__/modules
src/__tests__/shared
```

## Deve validar

| Escopo | O que valida |
|---|---|
| `core` | infraestrutura, observabilidade, Redis, DB, health operacional |
| `modules` | controllers, services e contratos HTTP por módulo |
| `shared/ai` | agents, services IA, DAOs, DTOs, OpenAI, embeddings e validação jurídica |
| `shared/ingestion` | controller, service, DAO, processor e lifecycle de ingestão |

## Regra

```txt
Se o teste protege uma unidade produtiva específica, ele deve ficar em src/__tests__.
```

---

# 6.3 Papel de `test/pipeline-workflow-ai`

## Objetivo

Concentrar o workflow de validação do domínio IA/PDF.

Esse diretório deve organizar:

```txt
fixtures
specs
snapshots
outputs
manifests
helpers de validação do pipeline
```

## Estrutura Recomendada

```txt
test
└── pipeline-workflow-ai
    ├── fixtures
    │   └── pdf
    │       ├── answer-keys
    │       ├── questions
    │       ├── helpers
    │       └── output
    │
    ├── specs
    │   └── pdf
    │       ├── answer-key
    │       ├── paired-pdf
    │       ├── batch-summary
    │       ├── question-text
    │       └── shared
    │
    ├── snapshots
    │   └── pdf
    │       └── paired-pdf
    │           └── application-question
    │
    └── jest.setup.ts
```

> [!IMPORTANT]
> O conteúdo atual de `test/fixtures`, `test/specs` e `test/snapshots` passa a ficar semanticamente agrupado dentro de `test/pipeline-workflow-ai`.

---

# 6.4 Mapeamento Atual → Estrutura Proposta

| Atual | Proposto |
|---|---|
| `test/fixtures/pdf` | `test/pipeline-workflow-ai/fixtures/pdf` |
| `test/specs/pdf` | `test/pipeline-workflow-ai/specs/pdf` |
| `test/snapshots/pdf` | `test/pipeline-workflow-ai/snapshots/pdf` |
| `test/jest.setup.ts` | `test/pipeline-workflow-ai/jest.setup.ts` |

---

# 6.5 Responsabilidade de Cada Pasta

| Pasta | Responsabilidade |
|---|---|
| `fixtures/pdf/questions` | PDFs de questões reais/controlados |
| `fixtures/pdf/answer-keys` | PDFs de gabarito oficiais/controlados |
| `fixtures/pdf/helpers` | helpers específicos do pipeline PDF/IA |
| `fixtures/pdf/output` | outputs intermediários controlados |
| `specs/pdf/answer-key` | validação de parsing e interpretação de gabarito |
| `specs/pdf/paired-pdf` | validação de associação PDF + gabarito |
| `specs/pdf/batch-summary` | validação de resumo, manifests e lote |
| `specs/pdf/question-text` | validação de metadados textuais |
| `specs/pdf/shared` | validação de estrutura, renderização e preservação |
| `snapshots/pdf` | contratos renderizados e outputs esperados |

---

# 6.6 Diagrama — Organização Semântica dos Testes

```mermaid
%%{init: {
  "theme": "dark",
  "themeVariables": {
    "background": "#050b16",
    "primaryColor": "#0f172a",
    "primaryTextColor": "#e0f2fe",
    "primaryBorderColor": "#22d3ee",
    "lineColor": "#38bdf8",
    "secondaryColor": "#111827",
    "tertiaryColor": "#1e1b4b",
    "fontFamily": "Inter, Arial"
  }
}}%%
flowchart TD
    A["Projeto IA DLS"] --> B["src/__tests__"]
    A --> C["test/pipeline-workflow-ai"]

    B --> B1["Espelho da produção"]
    B1 --> B2["core"]
    B1 --> B3["modules"]
    B1 --> B4["shared"]

    C --> C1["fixtures"]
    C --> C2["specs"]
    C --> C3["snapshots"]
    C --> C4["outputs / manifests"]

    C1 --> D1["PDFs + Gabaritos"]
    C2 --> D2["Validações do Workflow"]
    C3 --> D3["Contratos Renderizados"]
    C4 --> D4["Evidências de Batch"]

    classDef root fill:#0f172a,stroke:#22d3ee,color:#e0f2fe,stroke-width:2px;
    classDef mirror fill:#172554,stroke:#38bdf8,color:#e0f2fe,stroke-width:2px;
    classDef workflow fill:#1e1b4b,stroke:#a78bfa,color:#f5f3ff,stroke-width:2px;
    classDef evidence fill:#052e2b,stroke:#2dd4bf,color:#ccfbf1,stroke-width:2px;

    class A root;
    class B,B1,B2,B3,B4 mirror;
    class C,C1,C2,C3,C4 workflow;
    class D1,D2,D3,D4 evidence;
```

---

# 6.7 Scripts Recomendados

```json
{
  "scripts": {
    "test:unit": "jest src/__tests__ --runInBand",
    "test:pipeline-workflow-ai": "jest test/pipeline-workflow-ai/specs --runInBand",
    "test:pipeline-workflow-ai:snapshots": "jest test/pipeline-workflow-ai/specs --updateSnapshot=false --runInBand",
    "test:pipeline-workflow-ai:openai": "jest src/__tests__/shared/ai/infra/integration --runInBand",
    "test:validation": "pnpm lint && pnpm typecheck && pnpm test:unit && pnpm test:pipeline-workflow-ai && pnpm test:pipeline-workflow-ai:snapshots && pnpm build"
  }
}
```

> [!TIP]
> `test:unit` executa o espelho da produção.  
> `test:pipeline-workflow-ai` executa o workflow especializado de validação IA/PDF.

---

# 6.8 Estágios do Workflow IA/PDF

## Stage 1 — Fixtures

**Valida**

```txt
PDFs de questões
PDFs de gabarito
massa controlada
arquivos esperados
estrutura de diretórios
```

---

## Stage 2 — Answer Key

**Valida**

```txt
extração de texto do gabarito
linhas candidatas
sumário de candidatos
validação de alternativa
questões anuladas
gabarito reaplicação
```

---

## Stage 3 — Paired PDF

**Valida**

```txt
PDF de questões
PDF de gabarito
associação questão ↔ resposta
seleção de questões
histórico de questão aplicada
prompt de questão aplicada
```

---

## Stage 4 — Batch Summary

**Valida**

```txt
manifest de lote
arquivo latest
persistência do resumo
resolução do último batch
consistência do output
```

---

## Stage 5 — Shared Quality Gates

**Valida**

```txt
estrutura da questão gerada
classificação jurídica
preservação da questão original
renderização final
parser certo/errado comentado
geração OpenAI controlada
```

---

## Stage 6 — Snapshots

**Valida**

```txt
output final estável
diretórios por classificação
manifest de aplicação
ausência de regressão estrutural
```

> [!IMPORTANT]
> Snapshot não é log.  
> Snapshot é contrato de saída.

---

# 6.9 Diagrama — Workflow de Validação IA/PDF

```mermaid
%%{init: {
  "theme": "dark",
  "themeVariables": {
    "background": "#050b16",
    "primaryColor": "#0f172a",
    "primaryTextColor": "#e0f2fe",
    "primaryBorderColor": "#22d3ee",
    "lineColor": "#a78bfa",
    "fontFamily": "Inter, Arial"
  }
}}%%
flowchart LR
    A["fixtures/pdf"] --> B["answer-key specs"]
    B --> C["paired-pdf specs"]
    C --> D["batch-summary specs"]
    D --> E["shared quality gates"]
    E --> F["snapshots/pdf"]
    F --> G["output manifest"]

    classDef input fill:#172554,stroke:#38bdf8,color:#e0f2fe,stroke-width:2px;
    classDef spec fill:#1e1b4b,stroke:#a78bfa,color:#f5f3ff,stroke-width:2px;
    classDef output fill:#052e2b,stroke:#2dd4bf,color:#ccfbf1,stroke-width:2px;

    class A input;
    class B,C,D,E spec;
    class F,G output;
```

---

# 6.10 Critérios de Aceite

A organização estará correta quando:

```txt
src/__tests__ continuar espelhando src
test/pipeline-workflow-ai concentrar o workflow IA/PDF
fixtures, specs e snapshots ficarem agrupados semanticamente
scripts refletirem a separação entre unidade produtiva e workflow de domínio
snapshots continuarem representando contrato externo
```

---

# 6.11 Resultado Esperado

```txt
leitura mais clara da pasta test
separação objetiva entre teste unitário e workflow IA/PDF
menor ambiguidade para reviewers
scripts mais expressivos
melhor rastreabilidade de regressões
documentação alinhada à estrutura real do projeto
```


# 7. Estratégia de Fixtures

## Objetivo

Garantir reprodutibilidade e cobertura realista.

## Base Obrigatória

```txt
ENAM
Magistratura
Reaplicação
Questões comentadas
Questões anuladas
OCR degradado
Múltiplas colunas
```

## Regras

- fixtures imutáveis;
- snapshots estáveis;
- datasets versionados;
- manifests persistidos.

---

# 8. Estratégia de Produção

## Ambientes

```txt
local
test
staging
production
```

## Requisitos

- health checks;
- readiness;
- Prometheus;
- dashboards;
- correlation id;
- retry seguro;
- circuit breaker OpenAI.

## Dashboards

```txt
ingestions
OpenAI
PDF processing
error tracking
latência
custos
```

---

# 9. Roadmap de Implementação

# Fase 1 — Diagnóstico

## Entregáveis

- mapa operacional;
- matriz de contratos;
- cobertura atual;
- riscos críticos.

---

# Fase 2 — Contratos e Fixtures

## Entregáveis

- contratos estabilizados;
- fixtures oficiais;
- snapshots estruturais.

---

# Fase 3 — Integração PDF

## Entregáveis

- batch validation;
- associação questão/resposta;
- validação estrutural.

---

# Fase 4 — Ingestão

## Entregáveis

- lifecycle completo;
- idempotência;
- retry seguro;
- tratamento de falha.

---

# Fase 5 — Qualidade IA

## Entregáveis

- gates de qualidade;
- validação jurídica;
- score de confiança.

---

# Fase 6 — Produção

## Entregáveis

- dashboards;
- alertas;
- smoke tests;
- runbooks.

---

# 10. Prioridade Recomendada

```txt
1. Contratos
2. Fixtures
3. Parsing PDF
4. Associação questão/gabarito
5. Estrutura da questão
6. Batch processing
7. Ingestão
8. Idempotência
9. Pipeline CI
10. Observabilidade
11. Qualidade IA
```

---

# 11. Resultado Esperado

## Estado Final Esperado

- pipeline previsível;
- geração rastreável;
- parsing confiável;
- alinhamento consistente entre questão e resposta;
- validação jurídica automatizada;
- observabilidade operacional completa;
- regressão bloqueada via CI;
- estabilidade para escala produtiva.

