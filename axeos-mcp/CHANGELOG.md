# Changelog

## [0.1.3] - 2026-12-04

- Only `MINERS` is required in the add-on schema. `AXEOS_MCP_HTTP_TOKEN`, `CKPOOL_URL`, and `CKPOOL_USER` are optional (`password?` / `str?`). Write and overclock flags stay a `0`/`1` list with default `0`, marked optional so the UI does not show a required asterisk.
- Documented every option (required vs optional, what it does, how to set it, and why) in DOCS.md.

## [0.1.2] - 2026-12-04

- Initial experimental add-on. Runs `ghcr.io/frenchchoco/axeos-mcp:0.1.2` over Streamable HTTP with optional bearer auth.
