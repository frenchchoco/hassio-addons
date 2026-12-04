# axeos-mcp

This add-on starts the [axeos-mcp](https://github.com/frenchchoco/axeos-mcp) MCP server over Streamable HTTP on port 8765.

It is meant for Home Assistant's [Model Context Protocol Client](https://www.home-assistant.io/integrations/mcp/) and for MCP-capable apps on your LAN (Claude Desktop, Cursor, Open WebUI). It does **not** create Home Assistant sensors or dashboards. For those, install an existing HACS integration such as [AxeOS HA Integration](https://github.com/fgrfn/AxeOS-HA-Integration).

## Status

Experimental. This add-on version is `0.1.3` and expects the image tag `ghcr.io/frenchchoco/axeos-mcp:0.1.3`. That image is not published yet; this tree is a local preparation. Please report problems in the [issue tracker](https://github.com/frenchchoco/hassio-addons/issues) once it is released.

## Options / Configuration

Only **Miners** (`MINERS`) is required. Everything else can be left at its default. In the add-on UI, a required field is marked with an asterisk; optional fields should not show one.

Home Assistant writes these options into the add-on configuration and, because this add-on sets `legacy: true`, passes them to the container as environment variables with the same names.

| Option | Required or optional | What it does | How to set it | Why you'd want it |
| --- | --- | --- | --- | --- |
| `MINERS` | **Required** | The list of miners the server should know about. Each entry is `name@host` (or `name@host:port`). Bitaxe devices running official AxeOS and NerdQAxe++ are both supported; the firmware family is detected automatically when the server talks to the device. | In the add-on Configuration tab, enter a comma-separated list, for example `gamma@192.168.1.50,nerdqaxe@192.168.1.51`. Use a short name you will recognise, then `@`, then the miner's hostname or LAN address. | Without this, the add-on has no fleet to query. This is the only value you must fill in before you can start usefully. |
| `AXEOS_MCP_HTTP_TOKEN` | Optional | When set, every request to `/mcp` must include `Authorization: Bearer <token>`. `GET /health` stays open and returns only status and version. If you leave it empty, `/mcp` is unauthenticated. | Generate any long random string (a password manager or `openssl rand -hex 32` is fine). Paste it here, then use **the same string** as the bearer token in your MCP client. Do not commit or paste the token into a public issue. | Recommended whenever port 8765 is reachable on your LAN (this add-on uses host networking). It stops other devices on the network from calling miner tools, especially if you later enable writes. |
| `AXEOS_MCP_ALLOW_WRITE` | Optional (default `0`) | `0` keeps the server read-only. `1` enables the write tools `set_miner_settings` and `restart_miner`, which can change frequency, voltage, or fans, or reboot a miner. | Leave the default `0` unless you intend the LLM to change settings. Switch to `1` only on a fleet you own, and watch chip and VR temperatures when you do. | Leave it off for monitoring. Turn it on only when you want the conversation agent to tune or restart a miner. |
| `AXEOS_MCP_ALLOW_OVERCLOCK` | Optional (default `0`) | Even with writes enabled, values outside the frequency or voltage lists published by the device are rejected unless this is `1`. Hard safety bounds still apply either way (see the [upstream README](https://github.com/frenchchoco/axeos-mcp#safety)). | Leave at `0`. Set to `1` only if you knowingly want a value the firmware does not list as an option. | Keep this off unless you have a specific reason to step outside the vendor lists. Tuning outside those lists can overheat or damage an ASIC. |
| `CKPOOL_URL` | Optional | HTTP base URL used by the `get_ckpool_stats` tool to read solo-pool stats. | A base such as `https://solo.ckpool.org`, or the stats URL of a pool you run yourself. Leave empty if you do not need pool stats. | Set this when you solo-mine and want the LLM to read pool or user stats alongside miner status. |
| `CKPOOL_USER` | Optional | Default payout address (or worker user) passed to `get_ckpool_stats` when the tool call does not name one. | Your pool username or payout address. Leave empty if you will pass the user in the tool call, or if you are not using ckpool stats. | Saves you from repeating the address on every stats request. Use it together with `CKPOOL_URL`. |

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
