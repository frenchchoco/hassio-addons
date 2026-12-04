# Changelog

## [0.1.4] - 2026-12-04

- Bump the add-on to the public image `ghcr.io/frenchchoco/axeos-mcp:0.1.4`. That release adds the read-only `get_miner_settings` tool (live frequency, voltage, fan, and related AxeOS settings).

## [0.1.3] - 2026-12-04

- Only `MINERS` is required in the add-on schema. `AXEOS_MCP_HTTP_TOKEN`, `CKPOOL_URL`, and `CKPOOL_USER` are optional (`password?` / `str?`). Write and overclock flags stay a `0`/`1` list with default `0`, marked optional so the UI does not show a required asterisk.
- Documented every option (required vs optional, what it does, how to set it, and why) in DOCS.md.
- Documented the end-to-end Assist setup in DOCS.md: install the add-on, connect an LLM via Model Context Protocol Client or Extended OpenAI Conversation (including the AxeOS REST function), Marketplace notes for Home Assistant 2026.11+, and a short note for self-hosted single-GPU stacks.

## [0.1.2] - 2026-12-04

- Initial experimental add-on. Runs `ghcr.io/frenchchoco/axeos-mcp:0.1.2` over Streamable HTTP with optional bearer auth.
