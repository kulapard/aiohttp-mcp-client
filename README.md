# aiohttp-mcp-client

[![CI](https://github.com/kulapard/aiohttp-mcp-client/actions/workflows/ci.yml/badge.svg)](https://github.com/kulapard/aiohttp-mcp-client/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/kulapard/aiohttp-mcp-client/graph/badge.svg)](https://codecov.io/gh/kulapard/aiohttp-mcp-client)
[![PyPI](https://img.shields.io/pypi/v/aiohttp-mcp-client.svg)](https://pypi.org/project/aiohttp-mcp-client/)
[![Python](https://img.shields.io/pypi/pyversions/aiohttp-mcp-client.svg)](https://pypi.org/project/aiohttp-mcp-client/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An async client for [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) servers that use the [Streamable HTTP](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports#streamable-http) transport, built on top of [aiohttp](https://github.com/aio-libs/aiohttp). It speaks the MCP wire protocol directly, without the `mcp` SDK or pydantic, returns results as typed frozen dataclasses, and has one runtime dependency: `aiohttp`.

## Features

- Async context manager that runs the `initialize` handshake on entry and ends the session on exit
- Tools, resources, resource templates, prompts and `ping`
- JSON and SSE (`text/event-stream`) responses to requests, chosen by the server
- Log and progress notification callbacks, set for the whole client or for one call
- Cursor pagination on every list method
- Background GET SSE stream for server-initiated notifications when the server keeps a session, with reconnect and `Last-Event-ID` resume
- Cancellation: cancelling a call sends `notifications/cancelled` to the server
- Works with your own `aiohttp.ClientSession` (shared connection pool, headers, timeouts)
- Typed results (frozen dataclasses) and inline type hints (`py.typed`)

## Installation

```bash
pip install aiohttp-mcp-client
```

Or with [uv](https://docs.astral.sh/uv/):

```bash
uv add aiohttp-mcp-client
```

Requires Python 3.11 or newer. The only dependency, `aiohttp>=3.9.0,<4.0.0`, is installed with it.

## Quick start

```python
import asyncio

from aiohttp_mcp_client import MCPClient, TextContent


async def main() -> None:
    async with MCPClient("http://localhost:8080/mcp") as client:
        tools = await client.list_tools()
        for tool in tools:
            print(f"{tool.name}: {tool.description}")

        result = await client.call_tool("greet", {"name": "World"})
        for block in result.content:
            if isinstance(block, TextContent):
                print(block.text)


asyncio.run(main())
```

Every Python snippet in this README runs as written against the [example server](https://github.com/kulapard/aiohttp-mcp-client/blob/master/examples/server.py), which serves one tool, `greet`, at `http://localhost:8080/mcp`. To start it, clone the repository and run:

```bash
uv sync --all-extras
uv run examples/server.py
```

## Usage

### Notification callbacks

While a request runs, the server can send log messages and progress updates. Pass async callbacks to the client to receive them; a callback passed to a single call replaces the client-level one of the same kind for that call:

```python
import asyncio

from aiohttp_mcp_client import LogMessage, MCPClient, Progress, TextContent


async def on_log(msg: LogMessage) -> None:
    print(f"[{msg.level}] {msg.data}")


async def on_progress(msg: Progress) -> None:
    total = f"/{msg.total}" if msg.total is not None else ""
    print(f"progress: {msg.progress}{total}")


async def ignore_log(msg: LogMessage) -> None:
    pass


async def main() -> None:
    async with MCPClient("http://localhost:8080/mcp", on_log=on_log, on_progress=on_progress) as client:
        # Uses the client-level callbacks
        result = await client.call_tool("greet", {"name": "World"})

        # Drops log messages for this call; progress still goes to on_progress
        result = await client.call_tool("greet", {"name": "again"}, on_log=ignore_log)

        for block in result.content:
            if isinstance(block, TextContent):
                print(block.text)


asyncio.run(main())
```

- The example server's `greet` sends no notifications. Callbacks fire for tools that log or report progress.
- Callbacks are awaited in the order notifications arrive, before the call returns, so a slow callback delays the call.
- Notifications during a request arrive only when the server answers it with an SSE stream. A JSON response carries none.
- Only `notifications/message` (as `LogMessage`) and `notifications/progress` (as `Progress`) reach callbacks. Other notifications are dropped.
- Notifications on the background GET stream (see *Server-initiated notifications* below) go to the client-level callbacks.
- The client does not attach a `progressToken` to requests. A server that reports progress only for requests that carry one sends no progress updates.

### Pagination

`list_tools`, `list_resources`, `list_resource_templates` and `list_prompts` return a `PaginatedResult`: a `list` with a `next_cursor` attribute. Pass `next_cursor` back as `cursor` to get the next page; it is `None` on the last page. There is no helper that fetches every page:

```python
import asyncio

from aiohttp_mcp_client import MCPClient, Tool


async def main() -> None:
    async with MCPClient("http://localhost:8080/mcp") as client:
        tools: list[Tool] = []
        cursor: str | None = None
        while True:
            page = await client.list_tools(cursor=cursor)
            tools.extend(page)
            cursor = page.next_cursor
            if cursor is None:
                break
        print([tool.name for tool in tools])


asyncio.run(main())
```

### Using an existing aiohttp session

By default the client creates its own `aiohttp.ClientSession` and closes it on exit. Pass `session=` to send requests through a session you configure, for example with an `Authorization` header or a timeout. The client never closes a session you pass in:

```python
import asyncio

import aiohttp

from aiohttp_mcp_client import MCPClient


async def main() -> None:
    headers = {"Authorization": "Bearer my-token"}
    async with aiohttp.ClientSession(headers=headers) as session:
        async with MCPClient("http://localhost:8080/mcp", session=session) as client:
            tools = await client.list_tools()
            print([tool.name for tool in tools])


asyncio.run(main())
```

### Explicit `open()` and `close()`

When a context manager does not fit, for example when the client lives as long as your application, call `open()` and `close()` yourself. `server_info` holds what the server reported in the `initialize` handshake, and is `None` until then:

```python
import asyncio

from aiohttp_mcp_client import MCPClient


async def main() -> None:
    client = MCPClient("http://localhost:8080/mcp")
    await client.open()
    try:
        info = client.server_info
        if info is not None:
            print(info.name, info.version, info.protocol_version)
            print(info.capabilities)
        await client.ping()
    finally:
        await client.close()


asyncio.run(main())
```

- `open()` creates the HTTP session (unless you passed one), sends `initialize` and `notifications/initialized`, and starts the background GET stream if the server returned a session ID.
- `close()` stops the GET stream, sends `DELETE` to end the server session if there is one, and closes the HTTP session if the client created it.
- Calling a method before `open()` raises `MCPError`.

### Server-initiated notifications

If the server returns an `Mcp-Session-Id` header from `initialize` (a stateful server), `open()` also starts a background task that keeps a GET SSE stream open for notifications the server sends outside a request. These go to the client-level `on_log` and `on_progress` callbacks. When the server closes the stream, the client reconnects after one second and sends the last event ID it saw in `Last-Event-ID`, so the server can replay missed events. After a connection error it retries after one second. Two connection errors in a row, or an HTTP error status on the GET (for example `405` from a server that does not offer the stream), stop the task. A stateless server, such as the example server, returns no session ID, and no stream is opened.

### Cancellation and timeouts

Cancelling the task that awaits a call sends `notifications/cancelled` with that request's ID to the server, so it can stop the work, and then re-raises `asyncio.CancelledError`:

```python
import asyncio

from aiohttp_mcp_client import MCPClient


async def main() -> None:
    async with MCPClient("http://localhost:8080/mcp") as client:
        task = asyncio.create_task(client.call_tool("greet", {"name": "World"}))
        await asyncio.sleep(0)  # let the request start
        task.cancel()
        try:
            await task
        except asyncio.CancelledError:
            print("cancelled; the server was notified")


asyncio.run(main())
```

`asyncio.timeout()` cancels the call the same way, so `async with asyncio.timeout(10):` around `await client.call_tool(...)` notifies the server and then raises `TimeoutError`. A timeout set on the aiohttp session (`aiohttp.ClientTimeout`) also raises `TimeoutError`, but it does not cancel the task, so the server is not notified.

### Error handling

```python
import asyncio

import aiohttp

from aiohttp_mcp_client import MCPClient, MCPServerError, MCPTransportError


async def main() -> None:
    try:
        async with MCPClient("http://localhost:8080/mcp") as client:
            # A failed tool call is a result, not an exception
            result = await client.call_tool("no_such_tool")
            if result.is_error:
                print("tool error:", result.content)

            # A JSON-RPC error response raises MCPServerError
            try:
                await client.read_resource("file:///missing.txt")
            except MCPServerError as exc:
                print("server error:", exc.code, exc.message, exc.data)
    except MCPTransportError as exc:
        print("HTTP error:", exc)
    except aiohttp.ClientError as exc:
        print("connection error:", exc)


asyncio.run(main())
```

- A tool that fails returns a `ToolResult` with `is_error=True`. Whether an unknown tool name is reported this way or as a JSON-RPC error depends on the server.
- `MCPServerError` carries the JSON-RPC `code`, `message` and `data`.
- `MCPTransportError` covers HTTP error statuses and the malformed responses listed under *Exceptions* below.
- Network failures are not wrapped: a refused connection raises a subclass of `aiohttp.ClientError`, and an aiohttp session timeout raises `TimeoutError`.
- `MCPError` is the base class of both library exceptions.

## API reference

Everything below is importable from `aiohttp_mcp_client`.

### `MCPClient`

```text
MCPClient(url, *, session=None, client_info=None, on_log=None, on_progress=None)
```

- `url: str`: the MCP endpoint, for example `http://localhost:8080/mcp`.
- `session: aiohttp.ClientSession | None = None`: the session to send requests through. If `None`, the client creates one in `open()` and closes it in `close()`.
- `client_info: dict[str, str] | None = None`: `{"name": ..., "version": ...}`, sent as `clientInfo` in `initialize`. If `None`, the client identifies itself as `aiohttp-mcp-client`.
- `on_log: LogHandler | None = None`: default callback for log messages.
- `on_progress: ProgressHandler | None = None`: default callback for progress updates.

Lifecycle:

- `async with MCPClient(...) as client`: calls `open()` on entry and `close()` on exit.
- `await open() -> None`: create the HTTP session if needed, run the `initialize` handshake, start the GET stream if the server returned a session ID.
- `await close() -> None`: stop the GET stream, end the server session, close the HTTP session if the client created it.
- `server_info: ServerInfo | None`: read-only property, set by `open()`.

Methods. All are coroutines. Every method except `ping()` also takes the keyword-only arguments `on_log: LogHandler | None = None` and `on_progress: ProgressHandler | None = None`, which replace the client-level callbacks for that call.

| Method | Returns | MCP request |
|--------|---------|-------------|
| `ping()` | `None` | `ping` |
| `list_tools(*, cursor=None)` | `PaginatedResult[Tool]` | `tools/list` |
| `call_tool(name, arguments=None)` | `ToolResult` | `tools/call` |
| `list_resources(*, cursor=None)` | `PaginatedResult[Resource]` | `resources/list` |
| `read_resource(uri)` | `list[ResourceContents]` | `resources/read` |
| `list_resource_templates(*, cursor=None)` | `PaginatedResult[ResourceTemplate]` | `resources/templates/list` |
| `list_prompts(*, cursor=None)` | `PaginatedResult[Prompt]` | `prompts/list` |
| `get_prompt(name, arguments=None)` | `GetPromptResult` | `prompts/get` |

Argument types:

- `cursor: str | None`: `next_cursor` from the previous page.
- `name: str`: tool or prompt name.
- `uri: str`: resource URI.
- `arguments`: `dict[str, Any] | None` for `call_tool` (`None` sends `{}`), `dict[str, str] | None` for `get_prompt`.

### Result types

All are frozen dataclasses except `PaginatedResult`.

| Type | Fields |
|------|--------|
| `PaginatedResult[T]` | a `list[T]` subclass with `next_cursor` |
| `Tool` | `name`, `description`, `input_schema` |
| `ToolResult` | `content` (list of content blocks), `is_error` |
| `Resource` | `name`, `uri`, `description`, `mime_type` |
| `ResourceTemplate` | `name`, `uri_template`, `description`, `mime_type` |
| `ResourceContents` | `uri`, `mime_type`, `text`, `blob` (base64) |
| `Prompt` | `name`, `description`, `arguments` (list of `PromptArgument`) |
| `PromptArgument` | `name`, `description`, `required` |
| `GetPromptResult` | `messages` (list of `PromptMessage`), `description` |
| `PromptMessage` | `role`, `content` (a content block) |
| `ServerInfo` | `name`, `version`, `protocol_version`, `capabilities`, `instructions` |
| `ServerCapabilities` | `tools`, `resources`, `prompts` (each `bool`) |

Content blocks, typed together as `ContentBlock`:

| Type | Fields |
|------|--------|
| `TextContent` | `text`, `type="text"` |
| `ImageContent` | `data` (base64), `mime_type`, `type="image"` |
| `AudioContent` | `data` (base64), `mime_type`, `type="audio"` |

A content block of any other type arrives as a `TextContent` whose `text` is the block's JSON.

### Notification types

| Type | Fields |
|------|--------|
| `LogMessage` | `level`, `data`, `logger_name` |
| `Progress` | `progress`, `total`, `message` |

- `LogHandler = Callable[[LogMessage], Awaitable[None]]`
- `ProgressHandler = Callable[[Progress], Awaitable[None]]`

### Exceptions

```text
MCPError
├── MCPTransportError
└── MCPServerError
```

- `MCPError`: base class. Raised as is when a method is called on a client that is not open.
- `MCPTransportError`: HTTP status 400 or higher, a JSON-RPC response with neither `result` nor `error`, invalid JSON in an SSE event, or an SSE response that ends before the result.
- `MCPServerError(code, message, data=None)`: a JSON-RPC error response. Attributes: `code: int`, `message: str`, `data: Any`.

## Examples

The [`examples/`](https://github.com/kulapard/aiohttp-mcp-client/tree/master/examples) directory has a runnable pair:

- [`examples/server.py`](https://github.com/kulapard/aiohttp-mcp-client/blob/master/examples/server.py): a minimal MCP server with one tool, `greet`, built with [aiohttp-mcp](https://github.com/kulapard/aiohttp-mcp).
- [`examples/client.py`](https://github.com/kulapard/aiohttp-mcp-client/blob/master/examples/client.py): lists its tools and calls `greet`.

From a clone of the repository:

```bash
uv sync --all-extras
uv run examples/server.py   # in one terminal
uv run examples/client.py   # in another
```

## Development and contributing

```bash
git clone https://github.com/kulapard/aiohttp-mcp-client.git
cd aiohttp-mcp-client
uv sync --all-extras
make test   # uv run pytest, with coverage
make lint   # pre-commit hooks (ruff, codespell), mypy, ty
```

CI runs the tests and the type checks on Python 3.11 to 3.15.

Integration tests start a real MCP server with [aiohttp-mcp](https://github.com/kulapard/aiohttp-mcp), a dev dependency.

Bug reports and feature requests go to [GitHub Issues](https://github.com/kulapard/aiohttp-mcp-client/issues). A pull request should pass `make lint` and `make test`, and add an entry under `[Unreleased]` in [`CHANGELOG.md`](https://github.com/kulapard/aiohttp-mcp-client/blob/master/CHANGELOG.md).

## Changelog

See [`CHANGELOG.md`](https://github.com/kulapard/aiohttp-mcp-client/blob/master/CHANGELOG.md).

## License

[MIT](https://github.com/kulapard/aiohttp-mcp-client/blob/master/LICENSE)
