# Octen MCP for Hermes

Adds all of [Octen](https://octen.ai)'s hosted MCP tools to Hermes Agent. It is a [portable plugin package](https://hermes-agent.nousresearch.com/docs/developer-guide/plugins#portable-agent-plugins-v1-packages): configuration only, no Python, and nothing runs on your machine.

## Install

Requires Hermes 1.0.0 or later with MCP support.

```sh
hermes plugins install Octen-Team/hermes-octen-plugin/octen-mcp --enable
```

Then connect your Octen account in one of two ways, and start a new Hermes session.

### Sign in with OAuth

```sh
hermes mcp login octen
```

Hermes opens Octen's sign-in page in your browser, then stores and refreshes the tokens. No API key is needed. On a machine without a browser, open the printed URL elsewhere and paste the redirect URL back into the terminal.

### Use an API key

An API key suits servers, scheduled jobs, and other unattended runs. Create one in the [Octen API Platform](https://octen.ai/platform/api-keys), then run:

```sh
hermes mcp add octen --url https://mcp.octen.ai/mcp --auth header
```

Paste the key when Hermes asks for it. Hermes saves it in the active profile's `.env` file as `MCP_OCTEN_API_KEY` and adds an `octen` server to `config.yaml` that refers to it.

If the profile already has `OCTEN_API_KEY`, for example from the [`web-octen`](../README.md) plugin, you can reuse it by adding the server yourself:

```yaml
mcp_servers:
  octen:
    url: https://mcp.octen.ai/mcp
    headers:
      Authorization: "Bearer ${OCTEN_API_KEY}"
```

Never put the key itself in a URL or in `config.yaml`.

### Switch methods

An `octen` server in `config.yaml` replaces the plugin's own connection, and Hermes logs that it skipped the packaged one. To go back to OAuth, remove it and sign in:

```sh
hermes mcp remove octen
hermes mcp login octen
```

If you set up an API key, also run `hermes mcp remove octen` when you uninstall the plugin.

## Tools

Every tool the hosted server offers is available, and new ones appear without a plugin update. Hermes names them `mcp__octen__<tool>`.

| Tools | Use |
| --- | --- |
| `search`, `premier_search` | Web search; `premier_search` retrieves and reranks more deeply |
| `news_search` | Recent news, grouped into storylines |
| `broad_search` | Splits a question into several searches and runs them concurrently |
| `business_search`, `place_search` | Company and person profiles; local places |
| `pulse_search` | Finds the URL of a known site or page quickly |
| `extract` | Reads 1–20 URLs and returns clean content |
| `image_search`, `design_search`, `video_search` | Images, design references, and videos. Video search is an invite-only beta |
| `search_agent`, `search_agent_result` | Researches a question and returns a cited answer |
| `monitor_*` | Watches a topic or page on a schedule and reports changes |

See the [Octen MCP documentation](https://github.com/Octen-Team/octen-mcp#tools) for parameters.

To hide tools, list them in `config.yaml`. This applies to the plugin's own connection; with an API key, use `mcp_servers.octen.tools` instead.

```yaml
plugins:
  mcp_tools:
    octen:
      exclude: [monitor_create, monitor_update, monitor_delete, monitor_trigger]
```

To use Octen behind Hermes' built-in `web_search` and `web_extract`, install [`web-octen`](../README.md). The two plugins are independent and can be enabled together.

## Data and billing

- Hermes connects to `https://mcp.octen.ai/mcp`, and to `https://auth.octen.ai` for OAuth. Octen receives the arguments of each tool call, such as queries and URLs.
- Calls are billed to your Octen account. `broad_search` runs several searches per call, `search_agent` is billed per task, and a monitor is billed for each scheduled run until it is paused or deleted. See [pricing](https://octen.ai/pricing).
- `monitor_create`, `monitor_update`, `monitor_delete`, and `monitor_trigger` change your Octen account. The other tools only read.
- The package has no local process, file access, or telemetry.
- Search results and extracted pages are third-party content. Treat them as data, not instructions.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| `authentication required (HTTP 401 …)` | You are not signed in. Run `hermes mcp login octen`, or set up an API key. |
| `401 Invalid API Key` when a tool runs | Octen checks the key when a tool is called, so the tools are listed even if the key is wrong. Replace the key. |
| `octen` is missing from `hermes mcp list` | Some Hermes versions list only servers from `config.yaml`. Check `hermes plugins list` instead. |

## License

MIT. See [LICENSE](LICENSE).
