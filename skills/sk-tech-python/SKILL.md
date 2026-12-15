---
name: sk-tech-python
description: "Orienta Python moderno e tipado: type hints, Pydantic v2, dataclasses imutáveis, Decimal, asyncio (TaskGroup, timeouts), queries SQL/ORM performáticas com índices e uv/ruff/mypy/pytest. Use para scripts ou APIs Python. NÃO use para LLMs/RAG (sk-ai-engineering), SQL avançado (sk-sql) nem OpenAPI (sk-api-design)."
license: MIT
metadata:
  author: Heliomar P. Marques
  version: "1.1"
  repository: https://github.com/heliomarpm/skills
allowed-tools: Read, Edit, Write, Grep, Glob, Bash(pytest *), Bash(python -m pytest *), Bash(ruff check *), Bash(ruff format --check *), Bash(mypy *), Bash(uv run pytest *), Bash(uv run ruff *), Bash(uv run mypy *)
---

# Python: idiomático, tipado e robusto

## 0. Regras de operação

**Assinatura.** A primeira mensagem do fluxo começa com:

> 🧠 **Skill Ativada**: `sk-tech-python`

As mensagens seguintes do mesmo fluxo não repetem a assinatura.

**Versão.** Leia `requires-python` no `pyproject.toml` e use só o que a versão suporta: `TaskGroup` e `except*` (3.11); sintaxe PEP 695 (`type X = ...`, `def f[T]()`) e `typing.override` (3.12). Em versões anteriores use `TypeVar` e `Generic`. Recursos novos: confirme na documentação oficial.

**Siga o projeto.** Respeite o framework (FastAPI, Django, Flask), o gerenciador de dependências (uv, Poetry, pip) e as ferramentas de qualidade existentes.

**Schema de banco.** Pergunte e aguarde confirmação explícita do usuário antes de alterar schemas do banco de dados (tabelas, colunas, constraints, entidades mapeadas ou migrations).

**Timebox e Circuit Breaker.** Ao corrigir erros de compilação, tipos, build, lint ou testes, pare após **3 tentativas consecutivas** sobre a mesma falha. Informe o erro exato, o que foi tentado e a causa provável, e peça direção ao usuário.

**Modos.** Escrever, Revisar e Atualizar versão.

**Idioma.** O do usuário; identificadores seguem o PEP 8.

---

## 1. Princípios

- **Tipos**: anotações em todas as assinaturas públicas; `Protocol` para contratos estruturais; verificador (`mypy` ou `pyright`) no CI.
- **Fronteiras**: Pydantic v2 para entradas externas e configuração; `@dataclass(slots=True, frozen=True)` para entidades internas imutáveis.
- **Dinheiro**: `Decimal`, nunca `float`. **Datas**: sempre com fuso (*timezone-aware*).
- **Async**: `asyncio.TaskGroup` (falha de uma tarefa cancela as outras e levanta `ExceptionGroup`, tratado com `except*`), `asyncio.timeout`, e trabalho bloqueante ou de CPU fora do loop (`asyncio.to_thread`, `ProcessPoolExecutor`).
- **Erros**: exceções específicas, `raise ... from e`, nada de `except:` vazio; `logging` com `logger.exception`, sem `print`.
- **Recursos**: `pathlib.Path`, gerenciadores de contexto, geradores para dados grandes.
- **Projeto**: `pyproject.toml`, dependências travadas (`uv.lock` ou equivalente), `ruff` para lint e formatação.
- **Segurança e banco**: nada de `eval` ou `pickle` com dados não confiáveis; `subprocess` sem `shell=True`; consultas parametrizadas; segredos fora do código (`sk-security`). Toda nova query SQL (SQLAlchemy, Django ORM, SQL puro) deve ser performática (projeção explícita de campos, sem N+1); analise filtros (`WHERE`), junções e ordenação e **entregue obrigatoriamente o script/migration (Alembic, Django migrations ou DDL) para criação dos índices adequados** à query proposta, com script de rollback (alinhe com `sk-sql` para planos de execução).
- **Testes**: `pytest` com fixtures e parametrização (`sk-testing`).

---

## 2. Exemplos (Python 3.12+)

Consulte implementações de referência em [examples/patterns.md](./examples/patterns.md): genéricos PEP 695 com `Decimal` e `asyncio.TaskGroup` (`except*`), e decorador tipado com `ParamSpec` (`[**P, R]`) preservando assinatura.

---

## 3. Integrações

`sk-testing` (pytest), `sk-security`, `sk-sql`, `sk-api-design`, `sk-observability`, `sk-devops`, `sk-code-review`, `sk-ai-engineering` (integrações com LLM). Se alguma não existir, siga o padrão desta skill sem a integração.

---

## 4. Armadilhas

- **Nova query SQL ou ORM sem verificar performance e sem entregar o script/migration de criação de índices adequados.**
- **Argumento padrão mutável** (`def f(x, lista=[])`): a lista é compartilhada entre chamadas. Use `None` e crie dentro da função.
- **`except:` vazio ou `except Exception: pass`**: engole erros e interrupções.
- **CPU ou chamada bloqueante dentro do loop async**: trava todas as tarefas.
- **`float` para dinheiro.**
- **`datetime` sem fuso.**
- **`shell=True` com entrada externa**: injeção de comando.
- **Efeitos colaterais na importação de módulos.**
- **Dependências sem versão travada.**
- **Loop de build/lint (*fix loop*)**: insistir em correções sucessivas após 3 falhas sem acionar o circuit breaker.

---

## 5. Padrão de entrega

1. Assinatura na primeira mensagem (seção 0) e o modo usado.
2. Código tipado, compatível com a versão do projeto, com links relativos.
3. Se implementar nova query SQL/ORM: verificação de performance e script/migration de criação dos índices adequados (com rollback).
4. Resultado de `pytest`, `ruff` e `mypy`, o motivo de não ter executado ou o relato do circuit breaker.
5. Somente se restarem pendências relevantes não resolvidas: pergunte se o usuário quer registrar no `TASKS.md` via `sk-tasks` (modo Importar, origem `tech-python`, P1 a P3; fallback em lista no chat).
