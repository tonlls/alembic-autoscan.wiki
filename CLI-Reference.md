# CLI Reference

`alembic-autoscan` provides a command-line tool to test your configuration and debug model discovery.

## Commands

### `scan`
The primary command to discover models in your project.

```bash
# Basic scan of the current directory
alembic-autoscan scan

# Scan a specific directory
alembic-autoscan scan ./src

# Filter results
alembic-autoscan scan --include "**/models/*.py" --exclude "**/tests/**"
```

**Options:**
*   `-p, --path`: Specify the path to scan (overrides config).
*   `-i, --include`: Add include patterns.
*   `-e, --exclude`: Add exclude patterns.
*   `-v, --verbose`: Show detailed logs.
*   `--json`: Output discovered modules in JSON format.

### `config` (Planned)
Show the active configuration after merging all sources.

## Deprecated Commands
*   `check`: Replaced by `scan`.
*   `discover`: Replaced by `scan`.
