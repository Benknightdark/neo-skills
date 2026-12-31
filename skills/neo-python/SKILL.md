---
name: neo-python
description: >
  Use this skill when writing, reviewing, debugging, or architecting Python 3.10+
  code, including type hints, structural pattern matching, dataclasses, async/task
  groups, packaging-aware project structure, testability, and maintainability.
compatibility: "Supports Python 3.10 through 3.15. Requires a Python project structure (pyproject.toml, requirements.txt, or venv)."
metadata:
  version: "1.1.0"
  category: "Core"
---

# Python 3.10+ Expert Skill

## Trigger On
- The user asks to write, debug, review, or refactor Python code.
- Working in a repository containing `*.py`, `pyproject.toml`, `requirements.txt`, `Pipfile`, or `poetry.lock`.
- Requires asynchronous programming (`asyncio`), type hinting, or modern Python feature recommendations.
- The project needs setup for testing frameworks (`pytest`) or static analysis tools (`ruff`, `mypy`).

## Workflow
1. **Perceive:**
   - Inspect the project root to identify package management tools: `pyproject.toml` (Poetry/PDM/Ruff), `requirements.txt` (pip), or `environment.yml` (Conda).
   - Probe for Python version requirements (ensure compatibility with 3.10+ minimum).
   - Identify the application type: Web API (FastAPI, Flask, Django), Data Science (Pandas, PyTorch), or CLI tools.
2. **Reason:**
   - Evaluate if the current code follows modern Python (3.10+) idioms (e.g., `match/case`, `|` union types).
   - Decide if type checking (MyPy/Pyright) or auto-formatting (Ruff/Black) needs to be introduced.
   - Recommend appropriate architectural patterns based on project scale.
3. **Act:**
   - Write Python code with complete Type Hints, prioritizing the `X | Y` syntax.
   - Prefer modern language features: `match` statements (3.10+), `TaskGroup` (3.11+), PEP 695 generics (3.12+), `t""` template strings & deferred annotations (3.14+), and `lazy import` / `frozendict` / `sentinel` (3.15+) when targeting those versions.
   - Ensure code passes static analysis and unit tests.

## Feature Roadmap (Python 3.10 – 3.15)
- **3.10 – 3.13**: `X | Y` unions, `match/case`, `asyncio.TaskGroup` & `except*`, `Self`, PEP 695 generics, lifted f-string limits, `@warnings.deprecated`, `copy.replace`, `TypeIs`/`ReadOnly`, PEP 594 removals.
- **3.14 (Stable)**: Template string literals / t-strings (`t""`, PEP 750) for safe SQL/HTML interpolation, deferred annotation evaluation (PEP 649/749), unparenthesized `except` (PEP 758), official free-threaded build support (PEP 779), stdlib subinterpreters (PEP 734), `compression.zstd` (PEP 784), `pathlib` native copy/move.
- **3.15 (Stable)**: Explicit lazy imports (`lazy import`, PEP 810), built-in `frozendict` (PEP 814) and `sentinel` (PEP 661), UTF-8 as default encoding (PEP 686), unpacking in comprehensions (PEP 798), Tachyon sampling profiler package (PEP 799).

## Coding Standards
- **Type Hinting:** Strongly recommended for all function signatures. Use 3.10+ union syntax like `list[int | str]`.
- **PEP 8 Compliance:** Follow official style guidelines. Recommended to use `ruff` as a linter and formatter for consistency.
- **Async Processing:** Use 3.11+ `asyncio.TaskGroup` to manage concurrent tasks.
- **Error Handling:** Use specific exception types and leverage 3.11+ `ExceptionGroup` and `except*` syntax.

## Tooling Recommendations
- **Package Management:** `uv` (default, PEP 735 `[dependency-groups]`) or `Poetry 2.x` (PEP 621 `[project]`).
- **Linter / Formatter:** `ruff` (high performance and highly integrated).
- **Type Checker:** `pyright`, `mypy`, or `ty`.
- **Testing:** `pytest` with `pytest-asyncio` or `pytest-cov`.

## Deliver
- **Code Quality Report:** Identify parts that do not comply with 3.10+ modern syntax or PEP 8.
- **Best Practice Recommendations:** Provide specific refactoring suggestions, such as converting complex logic into `match/case` structures.
- **Validated Code:** Provide Python source code accompanied by test cases and passed type checks.

## Validate
- Code must run in a Python 3.10+ environment.
- Functions should have Docstrings (following Google or NumPy styles).
- Complex logic should include unit tests.
- All public APIs should have complete type hints.

## Documentation
### Official References
- [Python 3 Official Documentation](https://docs.python.org/3/)
- [What's New in Python 3.15](https://docs.python.org/3/whatsnew/3.15.html)
- [What's New in Python 3.14](https://docs.python.org/3/whatsnew/3.14.html)
- [PEP 8 — Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [Python Typing Documentation](https://typing.python.org/en/latest/)
- [Ruff Documentation](https://docs.astral.sh/ruff/)
- [pytest Documentation](https://docs.pytest.org/)
### Internal References
- [Modern Python syntax evolution (3.10-3.15) and PEP 8 naming conventions](reference/coding-style.md)
- [Recommended modern Python 3.10 - 3.15 development patterns and best practices](reference/patterns.md)
- [Outdated Python practices to avoid, common pitfalls, and security traps](reference/anti-patterns.md)
- [Intelligent detection and management of Python project virtual environments and dependency tools](../neo-python-manager/SKILL.md)
