# pydantic-ast-generator

[English](README.md) · [Українська](README.uk.md)

Компілятор схем на базі Python AST (`ast.Module` / `ClassDef` / `ast.unparse`), що генерує код моделей Pydantic v2 `BaseModel` із мапи колонок, SQL `CREATE TABLE` DDL та JSON Schema через **FastAPI**.

---

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn ast_gen.api:app --reload --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
