# How it Works

`alembic-autoscan` works by statically analyzing your Python files rather than executing them. This makes it safe and robust.

## AST-Based Discovery

The core of the library uses the `ast` (Abstract Syntax Tree) module. It parses every `.py` file it finds (matching your patterns) and looks for specific class definitions.

### What it looks for:
1.  **Direct Inheritance**: Classes inheriting from `Base`, `DeclarativeBase`, `Model`, or any name ending in `Base`.
2.  **SQLAlchemy Decorators**: Classes decorated with `@as_declarative` or `@declarative_base`.
3.  **SQLModel Support**: Classes inheriting from `SQLModel` with `table=True`.
4.  **Imperative Mapping**: Use of `registry.map_imperatively()`.
5.  **Heuristics**: If a class has a `__tablename__` attribute, it is immediately flagged as a model.

## Safe Import Mechanism

Once a module is identified as "containing a model", `alembic-autoscan` performs a standard Python import (`importlib.import_module`). 

By importing the module, all classes defined within it are registered with the SQLAlchemy metadata associated with their base class.

## Why use AST?
*   **Security**: No code is executed until a model is positively identified.
*   **Speed**: AST parsing is fast, and the library filters out non-model files before importing anything.
*   **Avoids Side Effects**: You don't accidentally run script logic or connect to databases just by scanning.
