# axeos-mcp

Home Assistant add-on that runs [axeos-mcp](https://github.com/frenchchoco/axeos-mcp) with Streamable HTTP, so a conversation agent or an external MCP client can monitor (and, if you enable it, carefully tune) Bitaxe and NerdQAxe++ miners.

This add-on is **experimental** and has not yet been tested on a real Home Assistant instance. It pins the public image `ghcr.io/frenchchoco/axeos-mcp:0.1.2` (amd64, arm64), which includes HTTP bearer auth and `GET /health`.

This is not a replacement for a HACS AxeOS/Bitaxe integration. Use those for sensors, dashboards, and automations.
