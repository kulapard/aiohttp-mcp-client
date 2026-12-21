---
status: accepted
---

# Runtime depends on aiohttp and the standard library only

This library exists for its weight: an MCP client for aiohttp applications that adds nothing but aiohttp. The official `mcp` client and `aiohttp-tiny-mcp` both bring pydantic, and `mcp` also brings starlette, uvicorn and httpx2. Measured on 21 Dec 2026 with Python 3.13 on macOS, one fresh virtual environment per package; import time is the median wall time of a new process and includes about 17 ms of interpreter start:

| Package | Installed packages | site-packages | Client import |
|---|---|---|---|
| aiohttp-mcp-client 0.0.3 | 10 | 4.2 MB | ~124 ms (`import aiohttp` alone: ~117 ms) |
| aiohttp-tiny-mcp 0.12.6 | 15 | 12.6 MB | ~230 ms |
| mcp 2.4.0 | 28 | 27.6 MB | ~443 ms |

Runtime dependencies are aiohttp and the standard library, for good. A feature that needs another package ships as an optional extra or is not built. If a feature cannot be built without pydantic at runtime, the project is archived with a pointer to aiohttp-tiny-mcp rather than adding it, since pydantic would remove its only difference from that library.

## Considered Options

- **Protocol types from `mcp-types`**, the official package: it requires pydantic. Rejected. Generate the types at development time from the specification's `schema/<revision>/schema.json` instead.
- **Validating `structuredContent` against `outputSchema`**, which clients SHOULD do: pydantic does not validate arbitrary JSON Schema, so it would not help. If built, it goes behind an extra with `jsonschema`.
- **Typed tool results**: callers who want pydantic models bring pydantic themselves; the library does not need it.

## Consequences

- The README may call the library light, on the table above. It calls it fast only next to a published benchmark against `mcp` and aiohttp-tiny-mcp.
