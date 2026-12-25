# guo-qianghjf-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m guo_qianghjf_kit.cli --help
```

```python
from guo_qianghjf_kit.core import GuoQianghjfTool

tool = GuoQianghjfTool()
print(tool)
```

## Layout

```
guo_qianghjf_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 guo-qianghjf
