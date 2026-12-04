# axeos-mcp

Home Assistant add-on that runs [axeos-mcp](https://github.com/frenchchoco/axeos-mcp) with Streamable HTTP, so a conversation agent or an external MCP client can monitor (and, if you enable it, carefully tune) Bitaxe and NerdQAxe++ miners.

This add-on is **experimental**. The container image it pins (`ghcr.io/frenchchoco/axeos-mcp:0.1.2`) is **not published yet**. The version will follow the next axeos-mcp release that includes HTTP bearer auth and `GET /health`. Do not install this in production until that image exists.

This is not a replacement for a HACS AxeOS/Bitaxe integration. Use those for sensors, dashboards, and automations.
