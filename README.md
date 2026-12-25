# angelina-richardsonnesj-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m angelina_richardsonnesj_kit.cli --help
```

```python
from angelina_richardsonnesj_kit.core import AngelinaRichardsonnesjTool

tool = AngelinaRichardsonnesjTool()
print(tool)
```

## Layout

```
angelina_richardsonnesj_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 angelina-richardsonnesj
