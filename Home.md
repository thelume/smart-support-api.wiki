
# Smart Support API — Docs

Documentação interna de arquitetura, decisões de design e operação da **Smart Support API**.

Enquanto o `README.md` cobre o setup rápido e os endpoints principais, esta Wiki detalha o *porquê* por trás da estrutura do código, como o pipeline de triagem (RAG) resolve incidentes na prática e como estender a base sem quebrar contratos existentes.

---

## Mapa da Documentação

* **[[Arquitetura-e-Padroes]]** — Como o código está organizado, o fluxo completo de uma requisição e os trade-offs de usar Repository Pattern + SQLAlchemy.
* **[[Motor-RAG-e-Regras-de-Negocio]]** — A mecânica por trás da sugestão automática de soluções, ciclo de vida dos tickets e validações de borda.
* **[[Guia-de-Desenvolvimento-e-Testes]]** — Como adicionar novas rotas/serviços seguindo o padrão do projeto e como funciona o isolamento de banco no `Pytest`.

---

## Visão Rápida da Stack

* **Core:** Python 3.12+ / FastAPI
* **Contratos & Config:** Pydantic v2 / Pydantic Settings
* **Persistência:** SQLAlchemy 2.0 ORM (SQLite local, pronto para PostgreSQL)
* **Qualidade:** Pytest + HTTPX (`TestClient`)