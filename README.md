# frenchchoco Home Assistant add-ons

Local skeleton only. This repository has **not** been created on GitHub and nothing has been published.

Intended public location, when there is an explicit go: [https://github.com/frenchchoco/hassio-addons](https://github.com/frenchchoco/hassio-addons).

Maintainer: **frenchchoco**.

## Add-ons

| Add-on | Purpose |
| --- | --- |
| [axeos-mcp](axeos-mcp/) | Runs [axeos-mcp](https://github.com/frenchchoco/axeos-mcp) over Streamable HTTP so Home Assistant's [MCP Client](https://www.home-assistant.io/integrations/mcp/) (or Claude / Cursor on the LAN) can talk to Bitaxe and NerdQAxe++ miners. |

This is **not** a HACS integration. For dashboards, sensors, and automations, use an existing custom integration such as [AxeOS HA Integration](https://github.com/fgrfn/AxeOS-HA-Integration).

## Install (after the GitHub repo and GHCR image exist)

The container image `ghcr.io/frenchchoco/axeos-mcp` is **not published yet**. Do not add this repository to a production Home Assistant until that image exists and the add-on `version` matches the image tag.

1. In Home Assistant: Settings → Apps (Add-on Store) → ⋯ → Repositories.
2. Add `https://github.com/frenchchoco/hassio-addons`.
3. Install **axeos-mcp**, set your miner list and (recommended) HTTP token, then start it.
4. In Settings → Devices & services, add **Model Context Protocol Client** with `http://<home-assistant-host>:8765/mcp`, and send `Authorization: Bearer <token>` if you configured one.

A [My link](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ffrenchchoco%2Fhassio-addons) can pre-fill the repository dialog once the GitHub repo exists.

## License

[MIT](LICENSE) © 2026 frenchchoco
