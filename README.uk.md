# pydantic-ast-generator

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/pydantic-ast-generator/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/pydantic-ast-generator/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Компілятор схем на базі Python AST (`ast.Module` / `ClassDef` / `ast.unparse`), що генерує код моделей Pydantic v2 `BaseModel` із мапи колонок, SQL `CREATE TABLE` DDL та JSON Schema через **FastAPI**.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `4` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
CONTRIBUTING.md
Dockerfile
Makefile
SECURITY.md
ast_gen/ (__init__.py, api.py, compiler.py)
docker-compose.yml
pyproject.toml
requirements.txt
tests/ (test_ast.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn ast_gen.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `POST /api/v1/compile`
- `POST /api/v1/compile/sql`
- `POST /api/v1/compile/json-schema`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
