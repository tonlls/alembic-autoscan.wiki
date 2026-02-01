# Advanced Usage

Optimize `alembic-autoscan` for large projects and complex architectures.

## Caching

Scanning hundreds of files can be slow on large codebases. `alembic-autoscan` automatically caches discovered module paths in a `.alembic-autoscan.cache` file.

*   **Invalidation**: The cache is automatically updated if file modification times change. (Planned)
*   **Disable**: You can disable caching via configuration:
    ```toml
    [tool.alembic-autoscan]
    cache_enabled = false
    ```

## Parallel Scanning

For massive mono-repos, you can enable parallel scanning. This uses Python's `multiprocessing` to parse ASTs across multiple CPU cores.

```python
import_models(parallel_enabled=True)
```

The `parallel_threshold` (default: 100) ensures that parallelization overhead only occurs when it's actually beneficial.

## Project Root Detection

If your `env.py` is deep inside a folder structure, use `import_models_from_project_root()` to automatically find your project root (looking for `.git`, `pyproject.toml`, etc.) and start scanning from there.

```python
from alembic_autoscan import import_models_from_project_root

import_models_from_project_root()
```

## Custom Search Patterns

If you follow a specific pattern for models (e.g. `*.models.py`), restricting the search patterns can significantly speed up the scan and reduce the risk of accidental imports.

```yaml
include_patterns:
  - "**/models.py"
  - "**/models/**/*.py"
```
