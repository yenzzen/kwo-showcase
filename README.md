# Kwo - Governança de Código via Intenção Natural

> **Projeto de Pesquisa & Desenvolvimento (R&D)**  
> Da mente do Tech Lead direto para o editor do desenvolvedor, sem atrito.

## 🎯 O Problema

Equipes de engenharia frequentemente estabelecem padrões de código através de "conhecimento tribal", wikis ou documentos dispersos (ex: "Sempre use `context.WithTimeout` em handlers HTTP", "Funções públicas devem ter JSDoc completo"). Essas regras raramente são aplicadas automaticamente porque criar linters customizados baseados em AST (ESLint, golangci-lint, rust-clippy) demanda tempo significativo e expertise em análise estática.

**O Kwo resolve esse gap.** Permite que Tech Leads e CTOs definam regras de governança em **linguagem natural** (português ou inglês), e utiliza uma arquitetura de backend inteligente para aplicá-las em tempo real no IDE do desenvolvedor.

---

## 🏗️ Arquitetura do Sistema

```mermaid
graph TB
    subgraph "Cliente - Interface Web"
        FE[Frontend React 19<br/>TailwindCSS v4 + GSAP]
        LP[Landing Page<br/>Demo Interativa]
        DASH[Dashboard<br/>Gestão de Regras]
    end
    
    subgraph "Servidor - API Go"
        API[API REST - Gin<br/>:8080]
        DB[(SQLite<br/>Rules & Audits)]
        BG1[Worker: enrichRuleTask<br/>Goroutine]
        BG2[Worker: processAuditTask<br/>Goroutine + Semaphore]
    end
    
    subgraph "Motor de IA"
        LLM1[Processamento de<br/>Linguagem Natural]
        LLM2[Análise de Código<br/>Contextual]
    end
    
    subgraph "IDE - VS Code"
        EXT[Extension TypeScript<br/>Diagnostics API]
        EDITOR[Editor de Código<br/>onDidSave Listener]
    end
    
    FE --> LP
    FE --> DASH
    DASH -->|POST /rules| API
    API -->|INSERT draft| DB
    API -.->|async trigger| BG1
    BG1 -->|processa via IA| LLM1
    BG1 -->|UPDATE active| DB
    
    EDITOR -->|save event| EXT
    EXT -->|POST /audit| API
    API -->|INSERT pending| DB
    API -.->|async trigger| BG2
    BG2 -->|SELECT rules| DB
    BG2 -->|Pipeline de análise| BG2
    BG2 -->|Verificação| LLM2
    BG2 -->|UPDATE completed| DB
    EXT -->|GET /audit/:id<br/>polling| API
    API -->|violations| EXT
    EXT -->|DiagnosticCollection| EDITOR
    
    style FE fill:#61dafb,stroke:#333,stroke-width:2px,color:#000
    style API fill:#00add8,stroke:#333,stroke-width:2px,color:#fff
    style LLM1 fill:#ff6b6b,stroke:#333,stroke-width:2px,color:#fff
    style LLM2 fill:#ffa07a,stroke:#333,stroke-width:2px,color:#fff
    style EXT fill:#007acc,stroke:#333,stroke-width:2px,color:#fff
```

O projeto é composto por três serviços distintos trabalhando de forma orquestrada:

### 1. O Gestor - Interface de Governança (`@kwo-frontend/`)

**Stack Tecnológica:**
- React 19 (Bleeding Edge)
- Vite 7.x (Build Tooling)
- TailwindCSS v4 (Design System)
- Framer Motion + GSAP (Animações Complexas)
- React Router 7 (Client-side Routing)

**Características Técnicas:**

A interface foi projetada para demonstrar a **capacidade de comunicação da governança** através de animações sofisticadas que simulam o comportamento real da ferramenta:

- **Landing Page Interativa:** Implementa um mockup funcional do VS Code usando GSAP para simular typing em tempo real, scroll sincronizado e exibição de violações de regras (ver `LandingPage.tsx:318-633`).
- **Dashboard de Regras:** Interface declarativa para criação e gerenciamento de regras, com componentes reativos para controle de estado (toggle ativo/inativo, criação via modal).
- **Design System Modular:** Uso de Radix UI primitives para componentes acessíveis (Switch, Modal) com tema customizado via CSS Variables (Dark/Light mode nativo).

**Destaque de Engenharia:**
O componente `VSCodeMockup` renderiza syntax highlighting em tempo real com 200+ linhas de lógica de parsing, demonstrando viabilidade técnica de criar experiências ricas no browser.

![Interface do Dashboard](./assets/dashboard.gif)

---

### 2. O Cérebro - Motor de Inferência Híbrido (`@kwo-backend-archived/`)

**Stack Tecnológica:**
- Go 1.25.5 (High-Performance Runtime)
- Gin (Web Framework - Request handling)
- GORM v1.31 (ORM com suporte SQLite)
- LangChainGo v0.1.14 (LLM Integration)
- SQLite (Persistência Portátil)

**Arquitetura de Processamento:**

O backend implementa um **motor de inferência híbrido proprietário** que combina análise estática de alta velocidade com verificação semântica contextual:

#### Ciclo de Vida de uma Regra:
1. **Criação (`POST /rules`):** Regra é criada com `status: draft` e metadata mínimo.
2. **Enriquecimento Assíncrono (`enrichRuleTask`):** 
   - Dispara Goroutine que interpreta a descrição em linguagem natural.
   - Gera artefatos necessários para análise estática via processamento de IA.
   - Atualiza status para `active`.
3. **Persistência:** Utiliza tipos genéricos (`JSONList[T]`) para serialização eficiente em SQLite.

#### Motor de Auditoria (`processAuditTask`):
Quando código é submetido (`POST /audit`), o sistema executa um pipeline de análise proprietário:

- **Fase 1 - Análise Estática Preliminar:** Identifica candidatos a violação usando heurísticas de pré-seleção.
- **Fase 2 - Verificação Contextual:** Análise semântica profunda para confirmar violações e eliminar falsos positivos.
- **Paralelização:** Usa `sync.WaitGroup` e semáforos para processar múltiplas checagens simultaneamente, reduzindo latência total.
- **Métricas de Performance:** Captura latência de cada fase para observabilidade.

**Endpoints Principais:**
```
GET    /rules              # Lista regras ativas
POST   /rules              # Cria regra (trigger enriquecimento)
PUT    /rules/:id          # Atualiza regra
DELETE /rules/:id          # Soft delete (GORM)
POST   /audit              # Inicia auditoria assíncrona
GET    /audit/:id          # Polling de resultado
GET    /archived/*         # Gestão de regras arquivadas
```

**Destaque de Engenharia:**
- Sistema de background tasks desacoplado (Goroutines sem framework adicional).
- Uso de tipos genéricos Go para reduzir boilerplate em serialização JSON.
- Arquitetura stateless permite escalabilidade horizontal futura.

#### Fluxo de Processamento

```mermaid
sequenceDiagram
    participant Client as Cliente (Frontend/Extension)
    participant API as API REST (Gin)
    participant DB as SQLite
    participant BG as Background Worker
    participant LLM as Motor de IA

    Note over Client,LLM: Fluxo de Criação de Regra
    Client->>API: POST /rules {title, description, language}
    API->>DB: INSERT Rule (status: draft)
    API-->>Client: 202 Accepted {id, status: draft}
    API->>BG: Trigger enrichRuleTask(ruleID)
    
    BG->>DB: SELECT Rule WHERE id=?
    BG->>LLM: Processa regra com IA
    LLM-->>BG: Artefatos de análise
    BG->>DB: UPDATE Rule (status: active)
    
    Note over Client,LLM: Fluxo de Auditoria de Código
    Client->>API: POST /audit {code_snippet, language}
    API->>DB: INSERT Audit (status: pending)
    API-->>Client: 202 Accepted {id}
    API->>BG: Trigger processAuditTask(auditID)
    
    BG->>DB: SELECT Rules WHERE language=? AND status=active
    Note over BG: Fase 1: Análise Estática Preliminar
    BG->>BG: Identifica candidatos
    
    Note over BG,LLM: Fase 2: Verificação Contextual
    par Para cada candidato
        BG->>LLM: Verifica violação
        LLM-->>BG: Resultado da análise
    end
    
    BG->>DB: UPDATE Audit (violations, latency, status: completed)
    Client->>API: GET /audit/:id (polling)
    API->>DB: SELECT Audit WHERE id=?
    API-->>Client: {status: completed, violations: [...]}
```

---

### 3. O Executor - Extensão VS Code (`@kwo-extension/`)

**Stack Tecnológica:**
- VS Code Extension API v1.96
- TypeScript 5.7
- Webpack 5 (Bundling)

**Integração com Editor:**

A extensão funciona como um **cliente de análise contínua**, integrando-se nativamente ao ciclo de desenvolvimento:

```typescript
// Ciclo de Feedback
onDidSaveTextDocument → POST /audit → Poll Results → DiagnosticCollection
```

**Características:**
- **Ativação Universal:** Configurada para ativar em qualquer workspace (`activationEvents: ["*"]`).
- **Diagnósticos Nativos:** Renderiza violações usando a API `vscode.languages.createDiagnosticCollection`, fazendo com que erros de governança apareçam exatamente como erros de compilador.
- **Gestão de Estado:** Polling inteligente com timeout (30s) e tratamento de falhas silenciosas.

**Destaque de Engenharia:**
A extensão não requer configuração local - todas as regras são gerenciadas centralmente no backend, permitindo que múltiplos desenvolvedores compartilhem automaticamente o mesmo conjunto de políticas.

![Extensão VS Code em ação](./assets/vscode.gif)

---

## 🚀 Características Principais

### ✅ Zero-Config Governance
Sem arquivos `.eslintrc`, `.golangci.yml` ou scripts de CI customizados. As regras são definidas uma vez no dashboard e aplicadas automaticamente a todos os desenvolvedores com a extensão instalada.

### ✅ Linguagem Natural como Interface
Tech Leads escrevem regras como pensam:
- "Contextos devem ter timeout configurado"
- "Funções exportadas devem ter JSDoc completo"
- "Evite unwrap() sem comentário justificando"

### ✅ Agnóstico a Linguagem de Programação
A arquitetura semântica permite verificar lógica em múltiplas linguagens (Go, TypeScript, Rust, Python, Java) sem necessidade de parsers específicos por linguagem.

### ✅ Feedback em Tempo Real
Desenvolvedores recebem feedback instantâneo ao salvar arquivos, permitindo correção imediata antes do commit.

### ✅ Observabilidade Integrada
Cada auditoria captura métricas de latência por fase, permitindo otimização contínua do pipeline de análise.

---

## 📊 Especificações Técnicas

### Frontend
- **Runtime:** Node.js 20.x
- **Build:** Vite 7.2.4 (ESM-first)
- **Bundle Size:** Otimizado com tree-shaking automático
- **UI Components:** Radix UI (primitives acessíveis)

### Backend
- **Runtime:** Go 1.25.5
- **Concurrency:** Goroutines + Channels (modelo CSP)
- **Database:** SQLite (desenvolvimento) | Postgres-ready (produção)
- **API Style:** REST (JSON)

### Extension
- **Engine:** VS Code 1.96+
- **Activation:** Universal (`*`)
- **Distribution:** VSIX (empacotado via webpack)

---

## 💡 Destaques de Implementação

### Frontend: Animações Síncronas com GSAP Timeline

```typescript
// LandingPage.tsx - Coordenação de múltiplas animações
const tl = gsap.timeline({ repeat: -1, repeatDelay: 1 });

tl.to({ value: 0 }, {
  value: titleFull.length,
  duration: 2,
  ease: "none",
  onUpdate: function() {
    const progress = Math.floor(this.targets()[0].value);
    setTitleText(titleFull.substring(0, progress));
  }
});
```
**Destaque:** Sistema de typing animation sincronizado com scroll automático, demonstrando controle fino sobre 8 segundos de animação contínua sem uso de `setInterval`.

---

### Backend: Tipos Genéricos para Serialização JSON em SQLite

```go
// Custom GORM type para listas tipadas
type JSONList[T any] []T

func (j JSONList[T]) Value() (driver.Value, error) {
    if len(j) == 0 { return "[]", nil }
    return json.Marshal(j)
}

func (j *JSONList[T]) Scan(value any) error {
    // Suporte para []byte e string
    bytes, ok := value.([]byte)
    if !ok {
        str, ok := value.(string)
        if !ok { return errors.New("type assertion failed") }
        bytes = []byte(str)
    }
    return json.Unmarshal(bytes, j)
}
```
**Destaque:** Implementação de `driver.Valuer` e `sql.Scanner` com generics Go 1.25, permitindo armazenar `JSONList[Trigger]` e `JSONList[Violation]` sem repetição de código.

---

### Backend: Processamento Paralelo com Rate Limiting

```go
sem := make(chan struct{}, 5) // Semáforo para limitar concorrência
var wg sync.WaitGroup
var mu sync.Mutex

for _, candidate := range candidates {
    wg.Add(1)
    go func(cand CandidateBlock) {
        defer wg.Done()
        sem <- struct{}{}        // Adquire token
        defer func() { <-sem }() // Libera token
        
        // Verificação via LLM
        resp, err := llmClient.GenerateContent(ctx, prompt)
        
        mu.Lock()
        if !isDuplicate(resp) {
            violations = append(violations, parseViolation(resp))
        }
        mu.Unlock()
    }(candidate)
}
wg.Wait()
```
**Destaque:** Combina goroutines com semáforo baseado em channel para limitar uso de API externa (máximo 5 chamadas simultâneas), evitando rate limits sem biblioteca externa.

---

### Extension: Polling Inteligente com Cleanup Automático

```typescript
const pollInterval = setInterval(async () => {
    attempts++;
    if (attempts > maxAttempts) {
        clearInterval(pollInterval);
        console.error('Audit timed out');
        return;
    }
    
    const result = await checkRes.json() as AuditResponse;
    
    if (result.status === 'completed' || result.status === 'failed') {
        clearInterval(pollInterval); // Cleanup automático
        updateDiagnostics(document, collection, result.violations);
    }
}, 1000);
```
**Destaque:** Implementação de long-polling com timeout configurável (30s) e cleanup garantido em todos os caminhos de execução, evitando memory leaks.

---

## 🔬 Status de Desenvolvimento

Este projeto foi desenvolvido como **prova de conceito (R&D)** para validar a tese de que governança de código pode ser definida semanticamente e aplicada sem a necessidade de expertise em análise estática por parte dos gestores técnicos.

---

## 🧪 Stack Tecnológica Completa & Decisões Técnicas

### Frontend (`@kwo-frontend/`)

| Tecnologia | Versão | Justificativa da Escolha |
|------------|--------|--------------------------|
| **React** | 19.2.0 | Uso de Concurrent Features para animações complexas sem bloquear UI thread |
| **Vite** | 7.2.4 | HMR instantâneo e build ESM nativo para desenvolvimento ágil |
| **TailwindCSS** | 4.1.18 | Nova arquitetura com `@theme` e Vite plugin nativo reduz overhead de configuração |
| **GSAP** | 3.14.2 | Engine de animação com controle frame-by-frame para simular typing (60fps) |
| **Framer Motion** | 12.31.0 | Declarative animations e AnimatePresence para transições de estado |
| **Radix UI** | 1.2.6 | Primitives WAI-ARIA compliant (Switch, Modal) com headless pattern |
| **React Router** | 7.13.0 | Client-side routing para Landing (`/`) e Dashboard (`/app`) |

**Decisão-chave:** Optou-se por manter GSAP e Framer Motion juntos porque GSAP oferece controle imperativo fino (necessário para typing sync), enquanto Motion facilita animações declarativas em componentes React.

---

### Backend (`@kwo-backend-archived/`)

| Tecnologia | Versão | Justificativa da Escolha |
|------------|--------|--------------------------|
| **Go** | 1.25.5 | Goroutines nativas permitem processamento paralelo eficiente sem runtime overhead |
| **Gin** | 1.11.0 | Web framework minimalista com performance superior (vs Chi/Echo) para REST API simples |
| **GORM** | 1.31.1 | ORM com hooks lifecycle e soft deletes nativos (crucial para `/archived` routes) |
| **SQLite** | 1.14.22 | Zero-config para desenvolvimento; schema portável via migrations GORM |
| **LangChainGo** | 0.1.14 | Abstração unificada para trocar provedores LLM sem refatoração de código |
| **godotenv** | 1.5.1 | Gestão de secrets (LLM_PROVIDER_KEY) sem hardcoding |

**Decisão-chave:** SQLite foi escolhido para portabilidade do protótipo, mas a arquitetura GORM permite migração para Postgres em produção apenas trocando o driver (`gorm.io/driver/postgres`).

**Decisão-chave 2:** Go Generics (`JSONList[T]`) eliminaram necessidade de reflection em runtime para serialização, reduzindo latência de I/O com banco.

---

### Extension (`@kwo-extension/`)

| Tecnologia | Versão | Justificativa da Escolha |
|------------|--------|--------------------------|
| **VS Code API** | 1.96.0 | DiagnosticCollection permite renderizar erros indistinguíveis de compilador |
| **TypeScript** | 5.7.2 | Type safety essencial para contratos com backend (AuditResponse, Violation) |
| **Webpack** | 5.97.1 | Bundling obrigatório para extensões VS Code (vs Vite que não suporta target `node`) |

**Decisão-chave:** Uso de `activationEvents: ["*"]` garante que a extensão esteja sempre ativa, mas polling condicional (`languageId !== 'log'`) evita overhead desnecessário.

---

### Integrações Externas

| Serviço | Uso |
|---------|-----|
| **Enterprise LLM API** | Processamento de linguagem natural para interpretação de regras e análise de código |

**Decisão-chave:** Uso de API externa para processamento de IA permite prototipagem rápida sem necessidade de infraestrutura de ML própria.

---

### Infraestrutura de Desenvolvimento

| Ferramenta | Justificativa |
|------------|---------------|
| **pnpm** (Frontend) | Disk space efficiency e strict mode para evitar phantom dependencies |
| **Go Modules** | Dependency pinning com `go.sum` garante builds reproduzíveis |
| **ESLint 9** | Flat config (vs legacy `.eslintrc`) alinhado com futuro do ecossistema |

---

*Este showcase documenta a arquitetura e capacidades técnicas do projeto Kwo, desenvolvido como prova de conceito para governança de código automatizada via IA.*
