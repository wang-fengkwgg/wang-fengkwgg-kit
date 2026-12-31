# wang-fengkwgg-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m wang_fengkwgg_kit.cli --help
```

```python
from wang_fengkwgg_kit.core import WangFengkwggTool

tool = WangFengkwggTool()
print(tool)
```

## Layout

```
wang_fengkwgg_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 wang-fengkwgg
