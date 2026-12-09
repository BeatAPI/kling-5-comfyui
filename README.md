<p align="center">
  <img src="assets/banner.svg" alt="Kling 5.0 / Kling 5 ComfyUI Custom Nodes by BeatAPI" width="100%" />
</p>

# Kling 5.0 / Kling 5 ComfyUI Custom Nodes — Zero-VRAM Cloud Inference (by BeatAPI)

[![CI](https://github.com/BeatAPI/kling-5-comfyui/actions/workflows/ci.yml/badge.svg)](https://github.com/BeatAPI/kling-5-comfyui/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/BeatAPI/kling-5-comfyui?style=flat-square&color=1258ff)](https://github.com/BeatAPI/kling-5-comfyui/releases)
[![Powered by BeatAPI](https://img.shields.io/badge/Powered%20by-BeatAPI-1258ff?style=flat-square)](https://beatapi.io/kling-v4-api)
[![ComfyUI Custom Nodes](https://img.shields.io/badge/ComfyUI-Custom%20Nodes-10b981?style=flat-square)](https://github.com/BeatAPI/kling-5-comfyui)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

> **Watchlist Notice:** Kuaishou has not released a public Kling 5.0 API yet. This repository does not invent Kling 5 specs: it exposes production-ready BeatAPI integrations targeting live **Kling v4** (`kling-v4`) and **Kling v4 Flash** (`kling-v4-flash`) today, with a configurable `BEATAPI_MODEL` override for immediate Day-0 upgrade.

Run **BeatAPI's Kling 5.0 / Kling 5 pipeline** (`kling-v4`) inside ComfyUI with **zero local GPU VRAM** and **zero third-party HTTP dependencies** (built on Python's stdlib `urllib.request`). Local ComfyUI `IMAGE` tensors are encoded to PNG and uploaded automatically via BeatAPI `POST /v1/files`.

- **Live Model Page & Playground:** [beatapi.io/kling-v4-api](https://beatapi.io/kling-v4-api)
- **All BeatAPI Models:** [beatapi.io/models](https://beatapi.io/models)
- **Get a BeatAPI API Key:** [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys)

## Architecture

```mermaid
flowchart LR
  A["ComfyUI Canvas (Local IMAGE Tensors)"] --> B["BeatAPI Kling 5 Custom Nodes"]
  B -->|"Optional local media"| C["POST /v1/files"]
  C -->|"Public HTTPS URL"| B
  B -->|"Idempotency-Key + model=kling-v4"| D["POST /v1/videos/tasks"]
  D -->|"task_id"| E["Poll GET /v1/tasks/{id} or Webhook"]
  E -->|"succeeded"| F["MP4 Video URL + Usage Receipt"]
  E -->|"failed / moderated"| G["100% Automatic Refund"]
```

## Included Node & Parameters (`BeatAPIKling5VideoNode`)

Category: **`BeatAPI/Kling 5`**

- **`BeatAPIKling5VideoNode`** — Generates video on BeatAPI (`POST /v1/videos/tasks`), uploads ComfyUI `IMAGE` tensors via `POST /v1/files`, and returns `video_url` + `task_id`.
- **`BeatAPIKling5VideoSaver`** — Downloads `video_url` directly into ComfyUI's `output/` folder as a local `.mp4` file (zero external packages) and returns `(file_path, bytes_written)`.

| Input / Output | Direction | Type | Description |
| --- | --- | --- | --- |
| `prompt` | Required | `STRING` | Generation script (up to 5,000 chars). |
| `model` | Required | `ENUM` | Selectable live models: `kling-v4`, `kling-v4-flash`, `kling-3`. |
| `duration` | Required | `INT` | Clip length in whole seconds (3–30s). |
| `resolution` | Required | `ENUM` | Output tier: `720p`, `1080p`. |
| `aspect_ratio` | Required | `ENUM` | Aspect ratio (`16:9`, `9:16`, `1:1`, `21:9`). |
| `first_frame` / `last_frame` | Optional | `IMAGE` | Local ComfyUI tensors auto-uploaded to BeatAPI `POST /v1/files`. |
| `reference_video_url` / `reference_audio_url` | Optional | `STRING` | Public HTTPS reference media URLs for omni-modal guidance. |
| `custom_model_override` | Optional | `STRING` | Override model slug at runtime (or set `BEATAPI_MODEL` env var) for Day-0 switching. |
| `video_url` / `task_id` | Output | `STRING` | Final watermark-free MP4 URL and BeatAPI task receipt ID. |

## Installation

### Option 1: Git Clone (Recommended)

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/BeatAPI/kling-5-comfyui.git
cd kling-5-comfyui
pip install -r requirements.txt
```

Restart ComfyUI and search for **`BeatAPI Kling 5`** in the node menu.

### Option 2: API Key Configuration

Create a BeatAPI Bearer key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys), then either:
1. Export `BEATAPI_API_KEY="sk-your-beatapi-key"` before launching ComfyUI (recommended so keys are never stored inside saved workflow JSONs), **or**
2. Paste the key directly into the node's optional `api_key` widget for quick testing.

## Ready-to-Import ComfyUI Workflows

Drag and drop any JSON file from [`workflows/`](workflows/) directly onto your ComfyUI canvas:

- [`workflows/text-to-video.json`](workflows/text-to-video.json) — Prompt-only video generation outputting `video_url` and `task_id`.
- [`workflows/image-to-video.json`](workflows/image-to-video.json) — `LoadImage` wired into `first_frame` (uploads automatically to `POST /v1/files`).
- [`workflows/reference-to-video.json`](workflows/reference-to-video.json) — Subject/character consistency template ready for multi-modal reference URLs.

## Production Prompt & Workflow Cookbook (Kling v4 / Kling 5 Watchlist)

Live `kling-v4` stands out for **physical motion realism**, **up to 10 keyframe references**, and **bundled native audio**:

### Recipe 1: Multi-Keyframe Storyboard Continuity
- Supply sequential keyframe URLs via `images` (up to 10) and describe the camera arc between beats:
  > *"Smooth crane movement transitioning from the wide harbor establishing keyframe into a tight portrait of the captain stepping onto the wet deck, authentic gull cries and harbor bell."*
- **Critical Contract Rule:** When passing `images` to `kling-v4`, **omit `aspect_ratio`** (the gateway derives framing from the input image; our clients strip it automatically so you never hit HTTP 422).

### Recipe 2: Subject + Voice Anchoring (`@image_1`, `@video_1`, `@voice_1`)
- Kling v4 uses underscore citation tags (`@image_1`, `@video_1`, `@voice_1`) rather than unseparated indices:
  > *"Keep the chef from `@image_1` plating pasta in a warm trattoria kitchen, matching the handheld push-in of `@video_1` and spoken cadence of `@voice_1`."*

### Recipe 3: Flash-First Rapid Prototyping
- Draft motion timing at `kling-v4-flash` 720p (**$0.0799/sec**, nearly half the cost of standard `kling-v4` 720p at `$0.15/sec`), then upgrade hero clips to `kling-v4` 1080p.

## Why Use BeatAPI for Kling 5?

| Capability | BeatAPI (`kling-v4`) | Typical Third-Party Wrappers |
| --- | --- | --- |
| **Verified Pay-As-You-Go Rates** | 720p (kling-v4): **$0.15**/s · 1080p (kling-v4): **$0.23**/s · 720p (kling-v4-flash): **$0.0799**/s | Often marked up or bundled into expiring credits |
| **Pricing Benchmark** | Includes native audio with pay-as-you-go per-second billing and automatic refunds on failed jobs | Opaque credit multipliers |
| **Failed / Moderated Jobs** | **100% automatic refund** to balance | Frequently non-refundable |
| **Idempotency & Retries** | Native `Idempotency-Key` header prevents duplicate charges | Rare or manual |
| **Unified Multi-Model Gateway** | One Bearer key unlocks video, image, audio, and LLM routes on `api.beatapi.io` | Separate keys & schemas per vendor |
| **Zero-Code Day-0 Upgrade** | Override `BEATAPI_MODEL` when next-gen model ID ships | Hardcoded routes require rewrites |

## Verified Live BeatAPI Pricing

| Tier | BeatAPI Rate | Notes |
| --- | --- | --- |
| `720p (kling-v4)` | **$0.15** / second | $1.20 per 8s clip (native audio included) |
| `1080p (kling-v4)` | **$0.23** / second | $1.84 per 8s clip (native audio included) |
| `720p (kling-v4-flash)` | **$0.0799** / second | $0.6392 per 8s clip (fast tier) |

## Live Gateway Contract & Practical Notes

- **Gateway Base URL:** `https://api.beatapi.io`
- **Create Task Endpoint:** `POST /v1/videos/tasks`
- **Task Status Endpoint:** `GET /v1/tasks/{task_id}`
- **Media Upload Endpoint:** `POST /v1/files` (raw binary body + exact `Content-Type` + explicit `Content-Length`)
- **Default Live Model:** `kling-v4` (selectable live models: `kling-v4`, `kling-v4-flash`, `kling-3`)
- Important contract rule: **do not send `aspect_ratio` when `images` is provided** on Kling v4 (aspect ratio is inherited from the input image; our clients handle this automatically).
- Supports 3–30 second clips in 720p/1080p with native audio and up to 10 keyframes / 10 reference images + 5 videos + 3 voices (`@image_1`, `@video_1`, `@voice_1`).
- Use `kling-v4-flash` for high-volume drafts at `$0.0799/sec` (720p).

## Troubleshooting & HTTP Status Codes

| HTTP Status | Meaning | How to Fix |
| --- | --- | --- |
| `401 Unauthorized` | Missing or invalid `BEATAPI_API_KEY` | Generate or rotate your Bearer key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys). |
| `402 Payment Required` | Insufficient USD balance for selected tier | Top up your BeatAPI balance; failed jobs are refunded automatically. |
| `413 / 415` | Upload file exceeds size limit or unsupported MIME | Keep images/audio ≤ 50 MB and videos ≤ 100 MB; send raw bytes with exact `Content-Type` & `Content-Length`. |
| `422 Unprocessable Entity` | Parameter outside live model contract | Do not send `aspect_ratio` alongside `images` on Kling v4; verify duration/resolution bounds. |
| `429 Too Many Requests` | Short-term burst rate limit hit | Respect `Retry-After` and reuse the same `Idempotency-Key` when retrying safely. |
| `status: "failed"` | Upstream render or safety check failed | Inspect `task.error.message`; BeatAPI automatically refunds failed tasks. |

## Frequently Asked Questions (FAQ)

### 1. Is Kling 5.0 / Kling 5 officially released yet?
No. Kuaishou (Kling AI) has not launched a confirmed public `kling-5` API endpoint yet. Rather than shipping fake placeholders, this ComfyUI custom node pack runs today against BeatAPI’s live **`kling-v4`** production route and lets you switch on Day 0 via `BEATAPI_MODEL`.

### 2. How much does it cost to run Kling 5 via BeatAPI?
Live Kling v4 on BeatAPI: 720p $0.15/s ($1.20/8s) · 1080p $0.23/s ($1.84/8s); Flash 720p $0.0799/s ($0.64/8s). There is no monthly seat subscription—you only pay for succeeded output seconds.

### 3. How do I switch models when a new Kling 5 model ID launches?
Set `BEATAPI_MODEL=<new-model-id>` (or pass the `model` parameter directly in your ComfyUI custom node pack). Because BeatAPI normalizes `POST /v1/videos/tasks` and `GET /v1/tasks/{task_id}`, your integration keeps working without rewriting request or polling logic.

### 4. Does this support reference images, videos, audio, and watermark-free output?
Yes. Live `kling-v4` accepts up to **10 reference images**, **5 reference videos**, and **3 audio files** (@image_1, @video_1, @voice_1) with resolutions up to **1080p** and clean watermark-free MP4 output.

### 5. Do I get charged if a generation fails or hits content moderation?
No. BeatAPI automatically refunds 100% of the task charge when a job ends in `failed` or `canceled` status, and every `POST` request includes an `Idempotency-Key` to prevent duplicate billing on network retries.

### 6. Do I need a local GPU with high VRAM to run these ComfyUI nodes?
No. All inference runs remotely on BeatAPI’s infrastructure. Your ComfyUI machine only converts input `IMAGE` tensors to PNG and uploads them to `POST /v1/files` using Python’s built-in `urllib.request` (zero extra HTTP dependencies).

## Running Tests

```bash
python3 -m unittest discover -s tests -v
```

Verifies node registration (`NODE_CLASS_MAPPINGS`), input schema integrity, URL extraction, and all workflow JSON files without making live network calls.

## Related BeatAPI Projects

- **Kling 4.0 API Pricing Breakdown:** [beatapi.io/blog/kling-4-0-api-pricing](https://beatapi.io/blog/kling-4-0-api-pricing)
- **Kling 4.0 Release Deep Dive:** [beatapi.io/blog/kling-4-release](https://beatapi.io/blog/kling-4-release)
- **Live BeatAPI Model Page & Playground:** [beatapi.io/kling-v4-api](https://beatapi.io/kling-v4-api)
- **Kling 4.0 Flash API:** [beatapi.io/kling-v4-flash-api](https://beatapi.io/kling-v4-flash-api)
- **BeatAPI Model Directory:** [beatapi.io/models](https://beatapi.io/models)
- **MCP Server (Claude / Cursor / Glama):** [BeatAPI/kling-5-mcp](https://github.com/BeatAPI/kling-5-mcp)
- **n8n Community Node:** [BeatAPI/n8n-nodes-kling-5](https://github.com/BeatAPI/n8n-nodes-kling-5)
- **Python / Node.js / cURL Starter Kit:** [BeatAPI/kling-5-api](https://github.com/BeatAPI/kling-5-api)
- **BeatAPI CLI & Agent Skill:** [BeatAPI/beatapi-cli](https://github.com/BeatAPI/beatapi-cli) · [BeatAPI/beatapi-skill](https://github.com/BeatAPI/beatapi-skill)

## License

MIT — see [LICENSE](LICENSE).
