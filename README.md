# pydantic-ast-generator

[English](README.md) · [Українська](README.uk.md)

AST-backed Python schema compiler (`ast.Module` / `ClassDef` / `ast.unparse`) generating Pydantic v2 `BaseModel` source code from column maps, SQL `CREATE TABLE` DDL, and JSON Schema via **FastAPI**.

---

## Quick Start

```bash
pip install -r requirements.txt
uvicorn ast_gen.api:app --reload --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
