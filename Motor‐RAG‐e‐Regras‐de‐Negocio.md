# Motor RAG e Regras de Negócio

O diferencial da **Smart Support API** é não tratar o ticket como um mero formulário passivo. Na abertura do chamado, o sistema já faz a primeira triagem técnica.

---

## Como o `RAGService` Funciona

O pipeline de recomendação (`app/services/rag_service.py`) opera de forma síncrona durante a criação do ticket:

1. **Extração de Contexto:** Combina `title` e `description` do novo chamado, normaliza o texto (lowercase) e filtra termos irrelevantes para isolar palavras-chave técnicas (ex.: `vpn`, `forticlient`, `mfa`, `dns`).
2. **Busca Multi-Campo:** O `ArticleRepository` consulta a tabela `knowledge_articles` cruzando os termos contra o **título**, as **tags** e o **conteúdo** dos procedimentos cadastrados.
3. **Montagem da Sugestão:**
   * **Com matches:** Formata os artigos encontrados de forma legível e preenche o campo `suggested_solution` do ticket.
   * **Sem matches:** Mantém `suggested_solution` como `null` (ou mensagem padrão), permitindo que o analista N1/N2 saiba imediatamente que não há procedimento catalogado para aquele incidente.

---

## Regras de Domínio e Estados

### Máquina de Estados do Ticket (`status`)
O schema `TicketUpdate` restringe os estados possíveis via `Literal` para evitar strings arbitrárias no banco:

* `open` — Estado inicial obrigatório na criação (`POST`).
* `in_progress` — Chamado assumido por um analista.
* `resolved` — Solução aplicada, aguardando confirmação.
* `closed` — Ciclo encerrado.

### Criticidade (`priority`)
* Valores aceitos: `low`, `medium` (padrão), `high`, `critical`.

### Tratamento de Erros de Domínio
* **Recurso inexistente (`GET`, `PATCH`, `DELETE`):** O `TicketService` valida a existência do ID antes de qualquer mutação. Caso não exista, dispara `HTTPException(status_code=404)` com mensagem padronizada, mantendo os routers limpos.