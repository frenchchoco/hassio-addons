# axeos-mcp

Home Assistant add-on that runs [axeos-mcp](https://github.com/frenchchoco/axeos-mcp) with Streamable HTTP, so a conversation agent or an external MCP client can monitor (and, if you enable it, carefully tune) Bitaxe and NerdQAxe++ miners.

This add-on is **experimental** and has not yet been tested on a real Home Assistant instance. Version `0.1.3` expects `ghcr.io/frenchchoco/axeos-mcp:0.1.3` (amd64, arm64). That image is not published yet.

Only the Miners (`MINERS`) option is required. The HTTP token, write flags, and ckpool fields are optional; see [DOCS.md](DOCS.md) for what each option does, how to set it, and why you might want it.

This is not a replacement for a HACS AxeOS/Bitaxe integration. Use those for sensors, dashboards, and automations.
