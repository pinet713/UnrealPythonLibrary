# CLAUDE.md — UnrealPythonLibrary

## Project Overview

**UnrealPythonLibrary** is a Python utility library for Unreal Engine development. It provides reusable Python scripts and tools that leverage Unreal Engine's Python API (`unreal` module) to automate editor workflows, asset management, level design tasks, and content pipelines.

**Repository:** `pinet713/UnrealPythonLibrary`
**Language:** Python
**Default branch:** `main`
**Status:** Early development (greenfield project)

## Project Structure

```
UnrealPythonLibrary/
├── CLAUDE.md              # This file — AI assistant guidance
├── README.md              # Project overview and usage instructions
├── setup.py               # Package configuration (if distributable)
├── requirements.txt       # Python dependencies (non-Unreal)
├── .gitignore             # Git ignore rules
├── src/                   # Main library source code
│   └── unreal_python_lib/ # Python package root
│       ├── __init__.py
│       ├── assets/        # Asset management utilities
│       ├── editor/        # Editor automation tools
│       ├── level/         # Level/world manipulation
│       └── utils/         # Shared helper functions
├── scripts/               # Standalone runnable scripts
├── tests/                 # Unit and integration tests
│   ├── __init__.py
│   └── test_*.py
├── examples/              # Example scripts and usage demos
└── docs/                  # Additional documentation
```

## Development Conventions

### Python Style

- **Python version:** 3.9+ (matches Unreal Engine 5.x embedded Python)
- **Style guide:** PEP 8
- **Line length:** 120 characters max
- **Naming:**
  - `snake_case` for functions, methods, variables, and modules
  - `PascalCase` for classes
  - `UPPER_SNAKE_CASE` for constants
  - Prefix private members with `_`
- **Type hints:** Use type annotations on all public function signatures
- **Docstrings:** Use Google-style docstrings for public APIs only

### Unreal Engine Python Specifics

- Always import the `unreal` module at function scope or behind `try/except ImportError` so scripts can be tested outside the Unreal Editor
- Use `unreal.log()`, `unreal.log_warning()`, and `unreal.log_error()` instead of `print()` when running inside the editor
- Wrap long-running operations with `unreal.ScopedSlowTask` for progress feedback
- Use `unreal.EditorAssetLibrary` and `unreal.EditorLevelLibrary` for editor-only operations
- Prefer Unreal's subsystem pattern (`unreal.get_editor_subsystem()`) over global state

### Code Organization

- One class per file when the class is substantial
- Group related utilities into subpackages (`assets/`, `editor/`, `level/`, `utils/`)
- Keep scripts in `scripts/` self-contained with `if __name__ == "__main__":` guards
- Separate pure-Python logic (testable without Unreal) from Unreal-dependent logic

### Error Handling

- Validate inputs at public API boundaries
- Raise descriptive exceptions with context (e.g., asset path, expected type)
- Never silently swallow exceptions — log them at minimum

## Testing

### Running Tests

```bash
# Run all tests
python -m pytest tests/ -v

# Run a specific test file
python -m pytest tests/test_assets.py -v

# Run with coverage
python -m pytest tests/ --cov=src/unreal_python_lib --cov-report=term-missing
```

### Testing Guidelines

- Mock the `unreal` module in tests since it's only available inside Unreal Editor
- Use `unittest.mock.MagicMock` to stub `unreal` API calls
- Test pure-Python logic directly without mocks where possible
- Name test files `test_<module_name>.py`
- Name test functions `test_<behavior_being_tested>`

## Git Workflow

- **Branch naming:** `feature/<description>`, `fix/<description>`, `refactor/<description>`
- **Commit messages:** Imperative mood, concise first line (50 chars), body if needed
  - `Add batch asset renaming utility`
  - `Fix material instance parameter lookup`
- **Default branch:** `main` — keep it stable and passing
- Do not commit `.pyc` files, `__pycache__/` directories, or IDE-specific configs

## Dependencies

- **Required (runtime inside Unreal):** `unreal` (provided by Unreal Engine, not pip-installable)
- **Development/testing:** `pytest`, `pytest-cov`, `mypy`, `ruff`
- External pip dependencies should be minimal since Unreal Engine's embedded Python has a limited package environment

## AI Assistant Guidelines

When working on this codebase:

1. **Unreal import safety:** Always guard `import unreal` so code can be loaded outside the editor for testing and linting
2. **Keep scripts portable:** Avoid hardcoded asset paths — use parameters or configuration
3. **Test without Unreal:** Design functions so core logic can be unit-tested with mocked Unreal APIs
4. **Match Unreal API style:** When wrapping Unreal APIs, follow the naming patterns of `unreal` module (e.g., `EditorAssetLibrary.list_assets()`)
5. **No large binary files:** Never commit `.uasset`, `.umap`, or other Unreal binary formats to this repo
6. **Respect the structure:** Place new modules in the appropriate subpackage; create new subpackages only when the scope clearly warrants it
