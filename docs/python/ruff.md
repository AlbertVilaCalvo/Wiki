---
title: ruff
---

https://docs.astral.sh/ruff/

Formats code, catches style issues, sorts imports and identifies unused imports and variables (linting).

Add `ignore = ["F401"]` to the `ruff.toml` to silence unused imports.

```toml title="ruff.toml"
line-length = 80
extend-exclude = ["alembic/versions", "_exercise"]

[lint]
select = ["E", "F", "I"]
```

## Setup

https://docs.astral.sh/ruff/installation/

Add dependency to `[dependency-groups]` (dev) in `pyproject.toml` (updates `uv.lock` too):

```shell
uv add --dev ruff
```

## Usage

Format - https://docs.astral.sh/ruff/formatter/

```shell
uv run ruff format
uv run ruff format --check
```

Lint - https://docs.astral.sh/ruff/linter/

```shell
uv run ruff check
uv run ruff check --fix
uv run ruff check --watch

# Sort imports
uv run ruff check --select I --fix # run `ruff format` afterwards
```

## Configuration

- https://docs.astral.sh/ruff/settings/
- https://docs.astral.sh/ruff/settings/#format
- https://docs.astral.sh/ruff/settings/#lint

Prefixes (see [Rule selection](https://docs.astral.sh/ruff/linter/#rule-selection)):

- "E": [pycodestyle](https://github.com/PyCQA/pycodestyle): check your Python code against some of the style conventions in [PEP 8](https://peps.python.org/pep-0008/).
- "F": [Pyflakes](https://github.com/PyCQA/pyflakes): analyzes programs and detects various errors.
- "B": [flake8-bugbear](https://github.com/pycqa/flake8-bugbear): catches likely bugs and anti-patterns. Contains warnings that don't belong in pyflakes and pycodestyle.
- "UP": [pyupgrade](https://github.com/asottile/pyupgrade): upgrade to modern Python syntax.
- "SIM": [flake8-simplify](https://github.com/MartinThoma/flake8-simplify): simplify your code.
- "I": isort

You can add configuration in the section `[tool.ruff]` of `pyproject.toml`, or you can create a `ruff.toml` file.

```toml title="pyproject.toml"
[tool.ruff]
line-length = 80

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
docstring-code-format = true

[tool.ruff.lint]
select = ["E", "F", "I"]
```

```toml title="ruff.toml"
line-length = 80
extend-exclude = ["alembic/versions"]

[format]
quote-style = "single"
indent-style = "tab"
docstring-code-format = true

[lint]
select = ["E", "F", "I"]
```

## VSCode setup

https://docs.astral.sh/ruff/editors/setup/#vs-code

https://github.com/astral-sh/ruff-vscode

Install the extension: https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff

From https://python-pros.netlify.app/chapters/00-intro/05-setting-up-vscode/#ruff, add this to user settings (Cmd+Shift+P and select 'Preferences: Open User Settings (JSON)'):

```json
{
  "[python]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.codeActionsOnSave": {
      "source.fixAll.ruff": "explicit",
      "source.organizeImports.ruff": "explicit"
    }
  }
}
```

For Jupyter Notebooks:

```json
{
  "notebook.formatOnSave.enabled": true,
  "notebook.codeActionsOnSave": {
    "notebook.source.fixAll": "explicit",
    "notebook.source.organizeImports": "explicit"
  }
}
```
