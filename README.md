# Kling 5 ComfyUI Custom Nodes (by BeatAPI)

[![Powered by BeatAPI](https://img.shields.io/badge/Powered%20by-BeatAPI-1258ff?style=flat-square)](https://beatapi.io/kling-v4-api)
[![ComfyUI Custom Nodes](https://img.shields.io/badge/ComfyUI-Custom%20Nodes-10b981?style=flat-square)](https://github.com/BeatAPI/kling-5-comfyui)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

> **Watchlist Notice:** Kuaishou has not released a public Kling 5.0 API yet. This repository does not invent Kling 5 specs: it exposes production-ready BeatAPI integrations targeting live **Kling v4** (`kling-v4`) and **Kling v4 Flash** (`kling-v4-flash`) today, with a configurable `BEATAPI_MODEL` override for immediate Day-0 upgrade.

Run **BeatAPI's Kling 5 workflow** (`kling-v4`) inside ComfyUI with zero local GPU VRAM requirements. Local `IMAGE` tensors are uploaded automatically through BeatAPI `POST /v1/files`.

## Installation

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/BeatAPI/kling-5-comfyui.git
cd kling-5-comfyui
pip install -r requirements.txt
```

Set `BEATAPI_API_KEY` in your environment (or paste your key directly into the node's `api_key` field). Create a key at [beatapi.io/dashboard/api-keys](https://beatapi.io/dashboard/api-keys).

## Verified Live BeatAPI Pricing

| Tier | BeatAPI Rate | Notes |
| --- | --- | --- |
| `720p (kling-v4)` | **$0.15** / second | $1.20 per 8s clip (native audio included) |
| `1080p (kling-v4)` | **$0.23** / second | $1.84 per 8s clip (native audio included) |
| `720p (kling-v4-flash)` | **$0.0799** / second | $0.6392 per 8s clip (fast tier) |

## Related BeatAPI Projects

- **Live BeatAPI Model Page:** [beatapi.io/kling-v4-api](https://beatapi.io/kling-v4-api)
- **Kling 4.0 Flash API:** [beatapi.io/kling-v4-flash-api](https://beatapi.io/kling-v4-flash-api)
- **BeatAPI Model Directory:** [beatapi.io/models](https://beatapi.io/models)
- **MCP Server (Claude / Cursor / Glama):** [BeatAPI/kling-5-mcp](https://github.com/BeatAPI/kling-5-mcp)
- **n8n Community Node:** [BeatAPI/n8n-nodes-kling-5](https://github.com/BeatAPI/n8n-nodes-kling-5)
- **Python / Node / cURL Starter Kit:** [BeatAPI/kling-5-api](https://github.com/BeatAPI/kling-5-api)
- **BeatAPI CLI & SDK:** [BeatAPI/beatapi-cli](https://github.com/BeatAPI/beatapi-cli) · [BeatAPI/beatapi-skill](https://github.com/BeatAPI/beatapi-skill)

## License

MIT — see [LICENSE](LICENSE).
