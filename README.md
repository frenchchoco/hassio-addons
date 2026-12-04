# frenchchoco Home Assistant add-ons

Home Assistant add-ons maintained by **frenchchoco**. Status: experimental.

## Add-ons

| Add-on | Purpose |
| --- | --- |
| [axeos-mcp](axeos-mcp/) | Runs [axeos-mcp](https://github.com/frenchchoco/axeos-mcp) over Streamable HTTP so Home Assistant's [MCP Client](https://www.home-assistant.io/integrations/mcp/) (or Claude / Cursor on the LAN) can talk to Bitaxe and NerdQAxe++ miners. |

This is **not** a HACS integration. For dashboards, sensors, and automations, use an existing custom integration such as [AxeOS HA Integration](https://github.com/fgrfn/AxeOS-HA-Integration).

## Install

The add-on version `0.1.3` expects the multi-arch image `ghcr.io/frenchchoco/axeos-mcp:0.1.3` (`linux/amd64`, `linux/arm64`). That image is not published yet. The add-on has not yet been tested on a real Home Assistant instance, so treat it as experimental. Only the Miners option is required; the others are documented in [axeos-mcp/DOCS.md](axeos-mcp/DOCS.md).

1. In Home Assistant: Settings → Apps (Add-on Store) → ⋯ → Repositories.
2. Add `https://github.com/frenchchoco/hassio-addons`.
3. Install **axeos-mcp**, set your miner list and (recommended) HTTP token, then start it.
4. In Settings → Devices & services, add **Model Context Protocol Client** with `http://<home-assistant-host>:8765/mcp`, and send `Authorization: Bearer <token>` if you configured one.

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ffrenchchoco%2Fhassio-addons)

## License

[MIT](LICENSE) © 2026 frenchchoco
