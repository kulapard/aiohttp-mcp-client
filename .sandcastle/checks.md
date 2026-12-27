# Checks

## Before every commit

Run both, and fix what they report until they pass:

- `make lint` — pre-commit with ruff, then mypy and ty. The hooks of pre-commit fix some files in place and then fail: run it again
- `make test` — the full test suite with coverage. While you work, run single files with `uv run pytest tests/test_<module>.py`

## One test, for the verifier

Never the whole suite or `make`:

```
.venv/bin/python -m pytest -q -p no:cacheprovider -o addopts= tests/test_<module>.py
```
