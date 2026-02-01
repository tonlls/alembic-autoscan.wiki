# Configuration

`alembic-autoscan` can be configured via multiple sources, with the following priority (highest to lowest):

1.  Programmatic arguments (passed to `import_models`)
2.  `pyproject.toml` (`[tool.alembic-autoscan]` section)
3.  `.alembic-autoscan.yaml`
4.  Environment variables (coming soon)
5.  Default values

## Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `base_path` | `str` | `"."` | Root directory to start scanning. |
| `include_patterns` | `List[str]` | `["**/*.py"]` | Glob patterns for files to include. |
| `exclude_patterns` | `List[str]` | `[]` | Glob patterns for files to exclude. |
| `cache_enabled` | `bool` | `True` | Whether to use caching for faster scans. |
| `parallel_enabled` | `bool` | `None`<sup>*</sup> | Whether to use parallel scanning. |
| `parallel_threshold`| `int` | `100` | Min files to trigger parallel scanning. |
| `log_level` | `str` | `"WARNING"` | DEBUG, INFO, WARNING, ERROR. |

<sup>*</sup> *`None` means auto-detect based on file count and CPU availability.*

## `pyproject.toml` Example

```toml
[tool.alembic-autoscan]
base_path = "src"
include_patterns = ["**/models/*.py"]
exclude_patterns = ["**/tests/**"]
cache_enabled = true
```

## `.alembic-autoscan.yaml` Example

```yaml
base_path: "."
include_patterns:
  - "**/models.py"
  - "**/models/**/*.py"
exclude_patterns:
  - "**/migrations/**"
parallel_enabled: true
```

## Programmatic Example

```python
from alembic_autoscan import import_models

import_models(
    base_path="./app",
    include_patterns=["**/models/**"],
    exclude_patterns=["**/experimental/**"],
    verbose=True
)
```
