# axeos-mcp

Home Assistant add-on that runs [axeos-mcp](https://github.com/frenchchoco/axeos-mcp) with Streamable HTTP, so a conversation agent or an external MCP client can monitor (and, if you enable it, carefully tune) Bitaxe and NerdQAxe++ miners.

This add-on is **experimental**. Version `0.1.3` expects `ghcr.io/frenchchoco/axeos-mcp:0.1.3` (amd64, arm64). That image is not published yet.

Only the Miners (`MINERS`) option is required. The HTTP token, write flags, and ckpool fields are optional; see [DOCS.md](DOCS.md) for what each option does, how to set it, and why you might want it.

To install the add-on and talk to your miners from Assist — either through Home Assistant's **Model Context Protocol Client**, or through **Extended OpenAI Conversation** and a direct AxeOS REST function — follow the guide in [DOCS.md](DOCS.md#talk-to-your-miners-with-an-llm).

This is not a replacement for an AxeOS/Bitaxe sensor integration. Use those for sensors, dashboards, and automations.
