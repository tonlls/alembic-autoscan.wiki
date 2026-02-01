# Alembic Integration

Integrating `alembic-autoscan` into your `env.py` is straightforward. Here is a complete example of a modern SQLAlchemy 2.0+ setup.

## Full `env.py` Example

```python
import sys
from os.path import dirname, abspath
from logging.config import fileConfig

from sqlalchemy import engine_from_config
from sqlalchemy import pool
from alembic import context

# 1. Import the library
from alembic_autoscan import import_models

# 2. Your project's base metadata
from myapp.database import Base 

# this is the Alembic Config object, which provides
# access to the values within the .ini file in use.
config = context.config

# Interpret the config file for Python logging.
# This line sets up loggers basically.
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

# 3. ✨ DISCOVER MODELS
# This will find and import all your models safely
import_models()

# 4. Set target_metadata
# Now Base.metadata includes all classes imported by import_models()
target_metadata = Base.metadata

# ... rest of the standard env.py content ...
```

## Troubleshooting Integration

### `ModuleNotFoundError`
Ensure your project root is in `sys.path`. You might need to add:
```python
sys.path.insert(0, dirname(dirname(abspath(__file__))))
```
at the top of your `env.py`.

### Models still missing
If Alembic doesn't see your tables:
1.  Run `alembic-autoscan scan` to see if the library finds them.
2.  Pass `verbose=True` to `import_models()` to see debug output.
3.  Double check that you are using the same `Base` (or `DeclarativeBase`) in your models as you are importing in `env.py`.
