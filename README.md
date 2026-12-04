# frenchchoco Home Assistant add-ons

Home Assistant add-ons maintained by **frenchchoco**. Status: experimental.

## Add-ons

| Add-on | Purpose |
| --- | --- |
| [axeos-mcp](axeos-mcp/) | Runs [axeos-mcp](https://github.com/frenchchoco/axeos-mcp) over Streamable HTTP so Home Assistant's [MCP Client](https://www.home-assistant.io/integrations/mcp/) (or Claude / Cursor on the LAN) can talk to Bitaxe and NerdQAxe++ miners. |

This add-on is **not** a sensor or dashboard integration: it does not create entities. For a simple hashrate readout (dashboard cards and Assist), built-in [REST sensors](axeos-mcp/DOCS.md#talk-to-your-miners-with-an-llm) are enough — no custom integration required. For richer dashboards and automations, use an existing custom integration such as [AxeOS HA Integration](https://github.com/fgrfn/AxeOS-HA-Integration) (from the Marketplace on Home Assistant 2026.11+, or from HACS on earlier versions).

## Install

The add-on version `0.1.4` pulls the multi-arch image `ghcr.io/frenchchoco/axeos-mcp:0.1.4` (`linux/amd64`, `linux/arm64`). Treat the add-on as experimental. Only the Miners option is required; the others are documented in [axeos-mcp/DOCS.md](axeos-mcp/DOCS.md).

1. In Home Assistant: **Settings → Add-ons → Add-on store → ⋮ → Repositories**.
2. Add `https://github.com/frenchchoco/hassio-addons`.
3. Install **axeos-mcp**, set your miner list (`name@host`, for example `gamma@192.168.1.50,nerdqaxe@192.168.1.51`) and (recommended) an HTTP token, then start it.

To talk to your miners from Assist, follow [Talk to your miners with an LLM](axeos-mcp/DOCS.md#talk-to-your-miners-with-an-llm). That guide covers two read paths: Home Assistant's **Model Context Protocol Client** (native MCP tools, uses this add-on), and built-in **REST sensors** that a local LLM can read from exposed entity states (no MCP and no function calling).

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ffrenchchoco%2Fhassio-addons)

## License

[MIT](LICENSE) © 2026 frenchchoco
