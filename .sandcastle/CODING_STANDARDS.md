# Coding Standards

What to hold a change against in review. `CLAUDE.md` has the rules of the project (dependencies, design decisions, testing, which docs to update): they apply too and are not repeated here. ruff, mypy and ty check formatting, imports and types, so leave those to `make lint`.

## Specification

Protocol behaviour matches the text of the MCP specification for the version the client speaks, `LATEST_PROTOCOL_VERSION` in `aiohttp_mcp_client/_types.py`: https://modelcontextprotocol.io/specification/2025-11-25. That text is the source of truth, over issues, pull requests, the `mcp` SDK and what one server happens to do.

## Scope

- Every new parameter, field, option, timeout or abstraction answers a requirement of the issue or a failure that can happen. Remove one that does not.
- Use what the repo has, then the standard library, and only then new code.
- The change is complete: callers, tests, fixtures, configuration and docs follow it.
- Never simplify away validation of what a server sends, protection against data loss, or a security check.
- A decision in `CLAUDE.md` or a merged PR stands. Look for one (`git log -- <path>`) before changing behaviour that looks wrong.

## Style

- A comment or docstring says what the code cannot: the reason, the constraint, the section of the MCP specification or the RFC, the issue. Remove one that restates the code.
- Private names start with `_`.
- `Any` is for data that has no type yet, such as JSON from a server. `# type: ignore` and `# noqa` name their code, and give the reason where it is not obvious.
- An error message says what is wrong and names the method, parameter or header.

## Testing

- A bug fix has a test that fails without it. New branches, parsers and security checks have tests of their own.
- Test what an application or a server sees, not private methods, unless the function is a unit with rules of its own.
- The name of a test says the behaviour. Cases that differ in data only are `pytest.param(..., id="...")` rows of one test.
- An expected value comes from a source other than the code: the specification, a worked example, a known literal. One computed the way the code does it can never fail.
- A mock returns, raises and sends only what the real dependency does.
- Write one test, then the code that passes it, then the next test. Tests written all at once check imagined behaviour.
- Wait for an event, not for a fixed time. Poll only for a state that has no event.

## Architecture

- Nothing blocks the event loop, and no task outlives the client that started it.
- A broad `except` logs the traceback or raises again. `asyncio.CancelledError` goes on; code that stops it says in a comment whose cancellation it is.
- A change of the public API (what `aiohttp_mcp_client/__init__.py` exports, and the parameters of it) is one the issue asks for.
