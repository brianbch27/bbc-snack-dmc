# bbc-snack-dmc

SnackDMC: sistema de pedidos para una tienda de snacks. API FastAPI, pantalla Streamlit y SQLite, gestionado con Poetry.

## Inicio rápido
```bash
poetry install
poetry run python scripts/crear_db.py        # crea data/snack.db con datos de prueba
poetry run uvicorn app.main:app --reload     # API en http://127.0.0.1:8000
poetry run streamlit run ui/streamlit_app.py # pantalla
poetry run pytest -q
```

Más detalles para agentes y desarrolladores en `AGENTS.md`.
