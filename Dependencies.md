# Dependencies

**Date**: 2026-02-22 | **Version**: 3.4.0

---

## Runtime Dependency

yaspin has **one single external runtime dependency**:

| Library | Version | Import | Used in | Purpose |
|---------|---------|--------|---------|---------|
| [termcolor](https://pypi.org/project/termcolor/) | ^3.2 | `from termcolor import ATTRIBUTES, colored, COLORS, HIGHLIGHTS` | `yaspin/core.py` | ANSI color names, highlight names, text attribute names, and the `colored()` function for rendering styled spinner text |

Everything else in the `yaspin/` source directory uses only Python standard library modules.

---

## Standard Library Usage

Modules imported across the production source (`yaspin/`):

| Module | Used in | Purpose |
|--------|---------|---------|
| `collections.abc` | `core.py`, `api.py` | `Callable`, `Generator`, `Iterator`, `Sequence` type hints |
| `collections` | `spinners.py` | `namedtuple` for spinner data |
| `contextlib` | `core.py` | `@contextmanager` for `hidden()` |
| `dataclasses` | `core.py` | `@dataclass` for `Spinner` |
| `datetime` | `core.py` | `timedelta` for timer display |
| `functools` | `core.py`, `api.py` | `wraps`, `partial` for decorators and signal handler injection |
| `itertools` | `core.py` | `cycle` for frame iteration |
| `json` | `spinners.py` | Loading `spinners.json` data |
| `pkgutil` | `spinners.py` | Package-relative data file loading |
| `shutil` | `core.py` | `get_terminal_size()` for ellipsis truncation |
| `signal` | `core.py`, `api.py` | POSIX signal registration and constants |
| `sys` | `core.py` | `sys.stdout` default stream |
| `threading` | `core.py` | `Thread` and `Event` for background animation |
| `time` | `core.py` | `time.time()` for elapsed timer |
| `typing` | `core.py`, `api.py`, `spinners.py` | Type annotations (`Any`, `TypeVar`, `Protocol`, etc.) |
| `warnings` | `core.py` | `UserWarning` for closed-stream debugging |
| `__future__` | `core.py` | `annotations` for PEP 604 syntax on Python 3.10 |

---

## Dev Dependencies

Declared in `pyproject.toml` under `[tool.poetry.group.dev.dependencies]`:

| Library | Version | Purpose |
|---------|---------|---------|
| [pytest](https://pypi.org/project/pytest/) | ^8.4 | Test framework — used in all 12 test files |
| [pytest-xdist](https://pypi.org/project/pytest-xdist/) | ^3.8 | Parallel test execution (`-n auto`) |
| [pytest-cov](https://pypi.org/project/pytest-cov/) | ^6.2 | Coverage reporting (term, HTML, XML) |
| [pytest-mock](https://pypi.org/project/pytest-mock/) | ^3.14.0 | Mock/patch fixtures for pytest |
| [ruff](https://pypi.org/project/ruff/) | ^0.12 | Linting + formatting (replaces flake8, black, isort) |
| [mypy](https://pypi.org/project/mypy/) | ^1.17 | Static type checking (strict mode) |
| [semgrep](https://pypi.org/project/semgrep/) | ^1.132 | Security and code pattern scanning |

---

## Example-Only References

These libraries appear in `examples/` but are **not** declared as dependencies:

| Library | Used in | Note |
|---------|---------|------|
| [prompt_toolkit](https://pypi.org/project/prompt-toolkit/) | `examples/hide_show_prompt_toolkit.py` | Demonstrates integration with rich terminal input libraries. Not required at runtime. |

---

## Dependency Philosophy

yaspin follows a minimal-dependency approach:

- **1 runtime dependency** (`termcolor`) — provides the ANSI color/attribute vocabulary
- **0 transitive dependencies** beyond termcolor's own (termcolor itself is pure Python with no deps)
- All concurrency, I/O, and signal handling uses Python stdlib
- The spinner animation data (`spinners.json`) is bundled, not fetched at runtime

This makes yaspin lightweight to install and unlikely to cause version conflicts in downstream projects.

---

*🤖 Analysis by Claude*
