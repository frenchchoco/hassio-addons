# axeos-mcp

This add-on starts the [axeos-mcp](https://github.com/frenchchoco/axeos-mcp) MCP server over Streamable HTTP on port 8765.

It is meant for Home Assistant's [Model Context Protocol Client](https://www.home-assistant.io/integrations/mcp/) and for MCP-capable apps on your LAN (Claude Desktop, Cursor, Open WebUI). It does **not** create Home Assistant sensors or dashboards. For those, install an existing HACS integration such as [AxeOS HA Integration](https://github.com/fgrfn/AxeOS-HA-Integration).

## Status

Experimental. The add-on `version` (`0.1.2`) matches the tag of the public image `ghcr.io/frenchchoco/axeos-mcp`. It has not yet been validated on a real Home Assistant instance; please report problems in the [issue tracker](https://github.com/frenchchoco/hassio-addons/issues).

## Configuration

| Option | Meaning |
| --- | --- |
| `MINERS` | Comma-separated `name@host` list, for example `gamma@192.168.1.50,nerdqaxe@192.168.1.51`. |
| `AXEOS_MCP_HTTP_TOKEN` | Recommended. When set, `/mcp` requires `Authorization: Bearer <token>`. |
| `AXEOS_MCP_ALLOW_WRITE` | `1` enables `set_miner_settings` and `restart_miner`. Leave at `0` unless you intend to change miner settings through the LLM. |
| `AXEOS_MCP_ALLOW_OVERCLOCK` | `1` allows frequency/voltage values outside the device option lists (still inside hard bounds). Leave at `0`. |
| `CKPOOL_URL` | Optional HTTP base for ckpool stats, for example `https://solo.ckpool.org`. |
| `CKPOOL_USER` | Optional default payout address for `get_ckpool_stats`. |

Options are passed to the container as environment variables (`legacy: true`).

## Network

The add-on uses `host_network` so it can reach miners at LAN addresses. Port 8765 is then also bound on the Home Assistant host. Do not forward that port to the internet. Prefer setting `AXEOS_MCP_HTTP_TOKEN`. `GET /health` is unauthenticated and returns only `{ "status": "ok", "version": "..." }`.

## Connect the MCP Client

1. Start the add-on after filling in `MINERS`.
2. Confirm `http://<home-assistant-host>:8765/health` returns JSON with `"status": "ok"`.
3. Settings → Devices & services → Add integration → **Model Context Protocol Client**.
4. URL: `http://<home-assistant-host>:8765/mcp`. If you set a token, configure the client to send it as a bearer token.
5. On your conversation agent, enable the new AI tool set.

Write tools stay disabled until you set `AXEOS_MCP_ALLOW_WRITE` to `1`. Tuning an ASIC can overheat or damage hardware; stay inside vendor frequency and voltage lists unless you know why you are leaving them.

## License

MIT. Upstream AxeOS / ESP-Miner and NerdQAxe++ have their own licenses.
