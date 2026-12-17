# pydantic-ast-generator

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/pydantic-ast-generator/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/pydantic-ast-generator/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

AST-backed Python schema compiler (`ast.Module` / `ClassDef` / `ast.unparse`) generating Pydantic v2 `BaseModel` source code from column maps, SQL `CREATE TABLE` DDL, and JSON Schema via **FastAPI**.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `4` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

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

## Quick start

```bash
pip install -r requirements.txt
uvicorn ast_gen.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `POST /api/v1/compile`
- `POST /api/v1/compile/sql`
- `POST /api/v1/compile/json-schema`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
