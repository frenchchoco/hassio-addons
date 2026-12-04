# axeos-mcp

Home Assistant add-on that runs [axeos-mcp](https://github.com/frenchchoco/axeos-mcp) with Streamable HTTP, so a conversation agent or an external MCP client can monitor (and, if you enable it, carefully tune) Bitaxe and NerdQAxe++ miners.

This add-on is **experimental**. Version `0.1.4` pins the public image `ghcr.io/frenchchoco/axeos-mcp:0.1.4` (amd64, arm64).

Only the Miners (`MINERS`) option is required. The HTTP token, write flags, and ckpool fields are optional; see [DOCS.md](DOCS.md) for what each option does, how to set it, and why you might want it.

To install the add-on and talk to your miners from Assist, follow the guide in [DOCS.md](DOCS.md#talk-to-your-miners-with-an-llm). That guide covers two read paths: Home Assistant's **Model Context Protocol Client** (this add-on's MCP tools), and built-in **REST sensors** that a local LLM can read from exposed entity states — the simpler option when you only need to read stats, and it does not require this add-on.

This is not a replacement for an AxeOS/Bitaxe sensor integration. Use those for sensors, dashboards, and automations.
