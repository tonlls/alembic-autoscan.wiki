# Installation

`alembic-autoscan` is available on PyPI and can be installed with your favorite package manager.

## Using pip

```bash
pip install alembic-autoscan
```

## Using uv (Recommended)

```bash
uv add alembic-autoscan
```

## Using Poetry

```bash
poetry add alembic-autoscan
```

## Optional Dependencies

Some features require additional dependencies:

*   **YAML Configuration support**: `pip install pyyaml`
*   **TOML support (Python < 3.11)**: `pip install tomli`
*   **SQLModel support**: `pip install sqlmodel`

## Requirements

*   Python 3.8+
*   SQLAlchemy 1.4+
*   Alembic 1.7+
