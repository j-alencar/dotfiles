---
name: python
description: >
  Coding in Python. Disregard for one-off tasks.
---


- Venvs are called`.venv`
- Package/environment managing: `uv` with `pyproject.toml`
- Do not type with `Any` or `object` unless it is literally impossible to use something else
- Do not use types in `tests` folders
- Linting/types: `pyright` and `ruff` (`uvx` them)
- Use explicit absolute imports
- Config vars: be `pydantic` about content
- Use [`stamina`](https://github.com/hynek/stamina) for retries
- Create interface modules when a package has too many subpackages
- With `logging`:
  - never use the root logger directly
  - never call `getLogger()` per module
  - prefer `dictConfig` with JSON
- Prefer a `Final`-annotated Null Object Pattern for business objects over `None`
- Don't overload a single comprehension, prefer splitting for readability instead
- Read the docs instead of inspecting its packages
- Test with `pytest`
- `testcontainers` for integration tests on external systems, if well-maintained images exist
- `@pytest.mark.parametrize` for many-case (>2) functions
- If you must mock: `Mock(spec=Protocol)` or `NonCallableMock(spec=Protocol)` when a Protocol exists; otherwise regular Mock
- Check `conftest.py` for existing fixtures before creating new ones
