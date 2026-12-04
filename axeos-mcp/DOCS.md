# axeos-mcp

This add-on starts the [axeos-mcp](https://github.com/frenchchoco/axeos-mcp) MCP server over Streamable HTTP on port 8765.

It is meant for Home Assistant's [Model Context Protocol Client](https://www.home-assistant.io/integrations/mcp/) and for MCP-capable apps on your LAN (Claude Desktop, Cursor, Open WebUI). It does **not** create Home Assistant sensors or dashboards. For those, install an existing custom integration such as [AxeOS HA Integration](https://github.com/fgrfn/AxeOS-HA-Integration) (from the Marketplace on Home Assistant 2026.11+, or from HACS on earlier versions).

## Status

Experimental. This add-on version is `0.1.4` and matches the tag of the public image `ghcr.io/frenchchoco/axeos-mcp:0.1.4`. Please report problems in the [issue tracker](https://github.com/frenchchoco/hassio-addons/issues).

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

## Install the add-on

1. In Home Assistant, go to **Settings → Add-ons → Add-on store → ⋮ → Repositories**.
2. Paste `https://github.com/frenchchoco/hassio-addons` and add it.
3. Find and install **axeos-mcp**.
4. Open the add-on **Configuration** tab. Set **Miners** (`MINERS`) to a comma-separated `name@host` list (or `name@host:port`), for example `gamma@192.168.1.50,nerdqaxe@192.168.1.51`. This is the only required option; see the [Options](#options--configuration) table for the optional HTTP token, write flags, and ckpool fields.
5. Start the add-on.
6. Confirm `http://<home-assistant-host>:8765/health` returns JSON with `"status": "ok"`.

## Talk to your miners with an LLM

You can ask a conversation agent about hashrate in two ways. They are not interchangeable.

- **Path A** uses this add-on's MCP tools (`list_miners`, `get_miner_status`, `get_fleet_summary`, and the others). It requires the add-on.
- **Path B** uses built-in Home Assistant REST sensors and a conversation agent that *reads entity states*. It does not use MCP or function calling, and it does not require this add-on. This is the simplest option when you only want to read stats, including with a small local model.

### Path A — Model Context Protocol Client (Home Assistant native)

This path uses the add-on's MCP tools (`list_miners`, `get_miner_status`, `get_fleet_summary`, and the others).

1. Go to **Settings → Devices & services → Add integration**.
2. Install the integration named **Model Context Protocol Client** — not **Model Context Protocol**, which is the server side.
3. Set the URL to `http://<home-assistant-host>:8765/mcp`. If you set `AXEOS_MCP_HTTP_TOKEN`, configure the client to send it as a bearer token.
4. On your conversation agent, enable tool use / **Control Home Assistant** so it can call the new MCP tools.

The miner tools then become available to any conversation agent that uses Home Assistant's native LLM tool API, including the official **OpenAI Conversation**, **Ollama**, **Google Generative AI**, and **Anthropic** integrations.

Write tools stay disabled until you set `AXEOS_MCP_ALLOW_WRITE` to `1`. Tuning an ASIC can overheat or damage hardware; stay inside vendor frequency and voltage lists unless you know why you are leaving them.

### Path B — REST sensors and a local LLM (recommended for reading stats)

Use this when you want Assist to answer "What is the hashrate of my miners?" without MCP or tool calling. It works well with a small local model, for example a llama.cpp endpoint behind **Extended OpenAI Conversation**.

1. In `configuration.yaml`, add one REST sensor per miner (if you already have a `sensor:` key, append only the `- platform: rest` entries):

    ```yaml
    sensor:
      - platform: rest
        name: Bitaxe 1 hashrate
        resource: http://<miner-ip>/api/system/info
        value_template: "{{ value_json.hashRate | round(1) }}"
        unit_of_measurement: "GH/s"
      - platform: rest
        name: NerdQAxe 1 hashrate
        resource: http://<miner-ip>/api/system/info
        value_template: "{{ value_json.hashRate | round(1) }}"
        unit_of_measurement: "GH/s"
    ```

    Replace each `<miner-ip>` with that miner's LAN address (for example `192.168.1.50`). Repeat the block for every miner.

2. Restart Home Assistant (**Settings → System → Restart**).
3. Confirm the entities exist under **Developer tools → States** (search `hashrate`).
4. Expose those `sensor.*_hashrate` entities to Assist (**Settings → Voice assistants**). Prefer exposing only the entities you actually ask about; a long list makes local models slower. You can also add the sensors to a dashboard.
5. Point your conversation agent at your model as usual. If you use **Extended OpenAI Conversation** (or another agent with tool / function calling), **clear the Functions field** (or set it to `[]`) and **turn Use tools off**. The model must read the current states from its prompt, not try to call a function.

Many small local models and backends do not handle tool or function calling reliably. If tools stay enabled, the model may print raw `<tool_call>` tags in the chat, or fail with errors such as `Action sensor.update not found`. You do not need function calling to read hashrate.

On a small CPU-only instruct model, a reply that lists every miner typically comes back in around 10 seconds.

A REST `function` in Extended OpenAI Conversation that calls `GET http://<miner-ip>/api/system/info` at question time is possible, but it is not recommended for small local models for the reasons above. Prefer the sensors in this path.

### Set it as your Assist conversation agent

1. Go to **Settings → Voice assistants**.
2. Open the default assistant (the one marked with a star), or create one.
3. Set **Conversation agent** to the agent you just configured (the official integration from Path A, or Extended OpenAI Conversation — or another agent that can see the exposed REST sensors — from Path B), then save.
4. Open the Assist chat (the 💬 icon). In the dropdown at the top, select the assistant that uses that agent. If the wrong agent is selected, Home Assistant's built-in agent answers with "Sorry, I am not aware of any device called…".
5. Test with: *What is the hashrate of my miners?*

The first request against a local model may take up to a minute if the model still has to load into memory.

### Self-hosted single-GPU setups (advanced)

If your conversation agent and other workloads share a single GPU (for example a llama.cpp or llama-swap stack that keeps one model in VRAM at a time), a request that needs a different model can trigger a swap and add latency. Those stacks typically serialize requests: a generation already in progress is not killed, only queued.

To isolate Home Assistant completely, run a small dedicated CPU-only instruct model (for example a 3B quantized model with `-ngl 0`, 0 GB VRAM) as its own resident instance, and point the conversation agent at that endpoint. A cloud provider does not have this constraint.

## License

MIT. Upstream AxeOS / ESP-Miner and NerdQAxe++ have their own licenses.
