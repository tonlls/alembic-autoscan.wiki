# Troubleshooting

Common issues and how to fix them.

## 1. Models are not discovered

### Symptom
Alembic creates a blank migration or deletes tables, even though your model files exist.

### Check List
1.  **Inheritance**: Are your models inheriting from the *correct* Base?
    ```python
    # Ensure this matches the Base you import in env.py
    class MyModel(Base):
        __tablename__ = "users"
    ```
2.  **Table Identifiers**: Does the class have a `__tablename__` or `__table__`? Mixins without these are ignored by default.
3.  **Include Patterns**: Run `alembic-autoscan scan` to see if your file is even being looked at.
4.  **Exclude Patterns**: Check if your folder (e.g. `apps/`) is accidentally caught in a broad exclude pattern.

## 2. `ImportError` or `ModuleNotFoundError`

### Symptom
When running Alembic, it crashes with `ModuleNotFoundError: No module named 'myapp'`.

### Solution
This usually means your project root is not in your Python PATH. Alembic normally runs from the directory where `alembic.ini` is located.
Add this to your `env.py`:
```python
import os
import sys
sys.path.insert(0, os.getcwd())
```

## 3. Duplicate Table Definitions

### Symptom
SQLAlchemy warns about "Duplicate table definition".

### Solution
This happens if you are manually importing some models *and* using `import_models()`.
**Recommendation**: Remove all manual model imports from your `env.py` and let `alembic-autoscan` handle all of them.

## 4. Getting more logs

Run the scan with debug logging:
```bash
alembic-autoscan scan --verbose
```
Or in Python:
```python
import_models(log_level="DEBUG")
```
