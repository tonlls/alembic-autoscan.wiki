# Quickstart Guide

Get started with `alembic-autoscan` in just a few steps.

## Step 1: Install the package

```bash
pip install alembic-autoscan
```

## Step 2: Modify `alembic/env.py`

Locate your `env.py` file and add the `import_models` call before your metadata is accessed.

```python
from alembic_autoscan import import_models
from myapp.database import Base  # Your SQLAlchemy base class

# ✨ Automatically discover and import all models
import_models()

# Now target_metadata will include all discovered models
target_metadata = Base.metadata
```

## Step 3: Run your migrations

Now you can create migrations without worry!

```bash
alembic revision --autogenerate -m "Add new feature"
```

## Step 4: Verify discovery (Optional)

You can check if your models are being found correctly using the CLI:

```bash
alembic-autoscan scan
```

---

Next: Check out [[Alembic Integration]] for a more detailed example.
