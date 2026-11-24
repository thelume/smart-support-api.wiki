# Guia de Desenvolvimento e Testes

Este guia cobre o fluxo padrão para evoluir a API e manter a cobertura de testes íntegra.

---

## Como Adicionar um Novo Recurso

Para manter a consistência arquitetural ao criar uma nova entidade (ex.: `Comments` ou `Users`), siga sempre esta ordem de baixo para cima:

1. **Model (`app/models/`):** Crie a tabela herdando de `Base` e registre-a para criação automática no startup.
2. **Schemas (`app/schemas/`):** Defina os contratos `Base`, `Create`, `Update` e `Response` (com `from_attributes=True`).
3. **Repository (`app/repositories/`):** Encapsule as operações de banco recebendo `db: Session` como primeiro argumento.
4. **Service (`app/services/`):** Implemente as regras de negócio e validações de existência (`404`).
5. **Router (`app/api/v1/`):** Exponha os endpoints HTTP delegando tudo para a camada de serviço e registre o router em `app/api/v1/router.py`.

---

## Estratégia de Testes (`Pytest`)

A suíte em `tests/test_api.py` testa a aplicação de ponta a ponta (HTTP -> Service -> ORM -> Banco) sem tocar no banco SQLite de desenvolvimento (`smart_support.db`).

### Como o Isolamento Funciona
* Os testes utilizam `app.dependency_overrides[get_db]` do FastAPI para redirecionar todas as requisições do `TestClient` para um banco SQLite de teste separado (`test.db`), criado antes da suíte e destruído ao final.
* **O que é validado:**
  * Disponibilidade do `/health`.
  * Cadastro de procedimentos na Base de Conhecimento (`POST /api/v1/articles/`).
  * Abertura de ticket com verificação real de que o motor RAG encontrou o artigo correspondente e preencheu `suggested_solution`.
  * Fluxo completo de atualização (`PATCH`), remoção (`DELETE`) e retorno `404` após exclusão.

### Comandos Úteis

    # Rodar suíte completa com logs verbosos
    pytest -v

    # Rodar parando no primeiro erro
    pytest -x