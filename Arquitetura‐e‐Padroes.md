
# Arquitetura e Padrões

A estrutura da **Smart Support API** foi pensada para resolver um problema clássico de projetos FastAPI que crescem rápido: rotas cheias de regras de negócio e queries SQL espalhadas pelos endpoints.

Para evitar isso, o projeto separa estritamente **transporte HTTP**, **regras de domínio** e **persistência**.

---

## Ciclo de Vida de uma Requisição (`POST /api/v1/tickets/`)

Quando um ticket é aberto, o fluxo passa por quatro fronteiras antes de devolver o JSON ao cliente:

```mermaid
sequenceDiagram
    autonumber
    actor Client as Cliente
    participant API as Router (tickets.py)
    participant Service as TicketService
    participant RAG as RAGService
    participant Repo as Repositories
    participant DB as SQLite

    Client->>API: POST /api/v1/tickets/
    Note over API: Pydantic valida payload (422 se inválido)
    API->>Service: create_ticket(db, payload)
    Service->>RAG: suggest_solution(db, title, description)
    RAG->>Repo: search_articles(db, keywords)
    Repo->>DB: SELECT ... FROM knowledge_articles
    DB-->>Repo: Artigos encontrados
    Repo-->>RAG: Lista de matches
    RAG-->>Service: String formatada com sugestões
    Service->>Repo: create(db, payload, suggested_solution)
    Repo->>DB: INSERT INTO tickets & COMMIT
    DB-->>Repo: Registro persistido
    Repo-->>Service: Ticket ORM
    Service-->>API: Ticket ORM
    API-->>Client: 201 Created (TicketResponse)
```

---

## Trade-offs e Decisões de Design

### 1. Repository Pattern (`app/repositories/`)
* **A decisão:** Nenhuma service ou rota importa `select`, `insert` ou manipula queries do SQLAlchemy diretamente.
* **O motivo:** Hoje o projeto roda com SQLite para zero fricção no setup local. Se amanhã precisarmos migrar para PostgreSQL com busca vetorial (`pgvector`), a alteração fica confinada aos repositórios e à string de conexão — as regras de negócio não mudam uma linha.

### 2. Contratos Separados (`app/schemas/` vs `app/models/`)
* **A decisão:** Modelos do banco (`SQLAlchemy`) nunca são retornados ou recebidos diretamente nas rotas.
* **O motivo:** Evita *over-posting* (ex.: um usuário enviar `id` ou `suggested_solution` forjados no JSON de criação) e garante que mudanças internas nas tabelas não quebrem o contrato público da API sem querer.

### 3. Sessão por Requisição (`Depends(get_db)`)
* **A decisão:** Uso de gerador Python (`yield`) injetado via FastAPI.
* **O motivo:** Garante que o `db.close()` rode no bloco `finally` mesmo se estourar uma exceção no meio do processamento, evitando conexões presas no pool.