# Welcome to the Alembic Autoscan Wiki

🚀 **Automatically discover and import SQLAlchemy models for Alembic migrations**

Stop manually maintaining model imports in your Alembic `env.py` file! `alembic-autoscan` automatically scans your codebase for SQLAlchemy models and imports them for you.

## 📖 Table of Contents

1.  **[[Quickstart]]** - Get started in 2 minutes.
2.  **[[Installation]]** - How to install the library.
3.  **[[Configuration]]** - Detailed options for customizing the scan.
4.  **[[Alembic Integration]]** - How to set up with your existing migrations.
5.  **[[How it Works]]** - Deep dive into AST scanning and discovery.
6.  **[[CLI Reference]]** - Using the command-line tool.
7.  **[[Advanced Usage]]** - Caching, parallel scanning, and complex patterns.
8.  **[[Troubleshooting]]** - Common issues and solutions.

## ✨ Key Features

*   🔍 **Automatic Discovery**: Scans your project for SQLAlchemy model classes.
*   🛡️ **Safe AST Parsing**: Uses Abstract Syntax Tree parsing - no code execution required.
*   ⚙️ **Highly Configurable**: Supports multiple configuration formats (YAML, TOML, Python).
*   🔌 **Zero-Effort Integration**: Drop-in replacement for manual imports.
*   🚀 **Performance Optimized**: Features caching and parallel scanning for large projects.
*   🎯 **SQLModel Support**: Built-in support for SQLModel discovery.
