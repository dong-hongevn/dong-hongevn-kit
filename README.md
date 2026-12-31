# dong-hongevn-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m dong_hongevn_kit.cli --help
```

```python
from dong_hongevn_kit.core import DongHongevnTool

tool = DongHongevnTool()
print(tool)
```

## Layout

```
dong_hongevn_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 dong-hongevn
