# ETool Remote MCP Server

[![MCP Protocol](https://img.shields.io/badge/MCP-2025--11--25%20%7C%202025--06--18-2563eb)](https://modelcontextprotocol.io)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP-0f766e)](https://api.wttool.ru/mcp)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%2B%20API%20Key-7c3aed)](https://wttool.ru/app/profile#api-key)
[![Models](https://img.shields.io/badge/Models-58%2B%20Active%20AI%20Models-f59e0b)](https://wttool.ru/models/)
[![Tools](https://img.shields.io/badge/Tools-11-16a34a)](#available-tools-11)

Official hosted **Remote MCP (Model Context Protocol)** server for **[ETool (wttool.ru)](https://wttool.ru/)** — a unified pay-as-you-go AI media generation platform covering **58+ active models** across **images (up to 8K & transparent PNG), multimodal video (up to 4K with audio & video references), music/TTS/SFX audio, 3D mesh generation, upscaling, and prompt engineering**.

No local packages, no Docker, no API keys for 10 different providers — connect once to `https://api.wttool.ru/mcp` and let ChatGPT, Claude, Cursor, Windsurf, Codex CLI, OpenCode, or n8n generate and edit production media directly from your ETool balance.

- **MCP Endpoint (Streamable HTTP JSON-RPC 2.0):** `https://api.wttool.ru/mcp`
- **Documentation & Setup Guide (RU):** [wttool.ru/guides/etool-mcp-ai-agents/](https://wttool.ru/guides/etool-mcp-ai-agents/)
- **Live Model Catalog & Pricing:** [wttool.ru/models/](https://wttool.ru/models/)
- **Agent Operating Skill (`SKILL.md`):** [SKILL.md](./SKILL.md) (mirror: [wttool.ru/downloads/etool-skill.md](https://wttool.ru/downloads/etool-skill.md))
- **Discovery Manifest:** [wttool.ru/.well-known/mcp.json](https://wttool.ru/.well-known/mcp.json)
- **LLM Index:** [wttool.ru/llms.txt](https://wttool.ru/llms.txt)

---

## Highlights

- **Zero installation:** Pure hosted Remote MCP (`streamable-http`), compatible with MCP `2025-11-25`, `2025-06-18`, `2025-03-26`, and `2024-11-05`.
- **Two auth flows:**
  - **OAuth 2.1 + PKCE (RFC 9728 / RFC 8414 / Dynamic Client Registration)** — one-click browser login for **ChatGPT** and **Claude.ai** (web & mobile).
  - **API Key (`X-API-Key` or `Authorization: Bearer`)** — instant header setup for **Claude Code**, **Cursor**, **Windsurf**, **OpenCode**, **Codex CLI**, **Antigravity**, and **n8n**.
- **Always up to date:** Model IDs and live prices are served dynamically via `list_models` (no static client-side model enums — new models work immediately without reconnecting).
- **Safety & cost controls:** Configurable **per-client daily spend limits** in RUB (`1 coin = 1 RUB`), automatic refunds on failed generations, and server-side media validation.
- **Built-in file uploads:** Upload local images, audio, and videos via `upload_media` (base64 up to 10 MB) or direct multipart HTTP POST (up to 20 MB image / 90 MB audio / 100 MB video).

---

## Quick Setup

### 1. ChatGPT & Claude.ai (OAuth 2.1 — Recommended)

1. Open **Settings → Apps / Connectors** (ChatGPT) or **Settings → Connectors** (Claude.ai).
2. Add a custom Remote MCP server with URL:
   ```text
   https://api.wttool.ru/mcp
   ```
3. Complete the browser OAuth 2.1 sign-in with your [ETool account](https://wttool.ru/app/profile#api-key) and optionally set a daily spend limit for that app.

### 2. Claude Code

```bash
claude mcp add --transport http etool https://api.wttool.ru/mcp \
  --header "X-API-Key: YOUR_ETOOL_API_KEY"
```

### 3. Cursor / Windsurf / Antigravity / OpenCode (`mcp.json`)

Get your API key at **[wttool.ru/app/profile#api-key](https://wttool.ru/app/profile#api-key)** and add:

```json
{
  "mcpServers": {
    "etool": {
      "url": "https://api.wttool.ru/mcp",
      "headers": {
        "X-API-Key": "YOUR_ETOOL_API_KEY"
      }
    }
  }
}
```

### 4. Codex CLI (`~/.codex/config.toml`)

```toml
[mcp_servers.etool]
url = "https://api.wttool.ru/mcp"
http_headers = { "X-API-Key" = "YOUR_ETOOL_API_KEY" }
```

> **Tip for coding agents:** Drop [`SKILL.md`](./SKILL.md) into your agent's skills directory so it automatically checks live RUB prices via `list_models`, handles async polling cleanly, and remembers the 14-day retention window.

---

## Available Tools (11)

| Tool | Description |
|---|---|
| `get_balance` | Returns current balance (`1 coin = 1 RUB`), today's MCP spend, and active daily spend limit. |
| `list_models` | Lists all enabled models by category (`image`, `video`, `audio`, `3d`, `upscale`, `prompt`) with live RUB prices, resolutions, durations, and reference limits. |
| `upload_media` | Uploads local images, audio, or short videos (up to 10 MB base64; stored 7 days) and returns a public HTTPS URL. |
| `generate_image` | Generates or edits images up to 8K (with multi-image references and transparent PNG support). Waits up to 45s synchronously, returning `generation_id` cleanly for heavy 4K/8K renders. |
| `generate_video` | Starts async video generation (text-to-video, first/last frames, multimodal photo/video/audio references, and video editing `duration=-1`). |
| `generate_audio` | Generates full songs (`suno`), sound effects (`suno-sounds`), rich voice/SFX scenes (`seed-audio-1-5`), or multi-speaker voiceover TTS (`gemini-tts`). |
| `generate_3d` | Converts 1–6 object photos into a textured or untextured 3D model (`GLB`, `OBJ`, `FBX`, `USDZ`, `USD`, `3MF`, `STL`) via ByteDance Seed3D 3.0. |
| `upscale_media` | Upscales images (`image-upscale`, `topaz-upscale` 2x/4x/8x) or videos (`video-upscale` 1080p/2K/4K). |
| `generate_prompt` | Synchronously crafts production prompts with optional image/video analysis (`gemini`, `gpt`, `claude`, `grok`, `argon`). |
| `get_generation` | Checks status, `result_url`, `thumbnail_url`, `cost_rub`, and 14-day `expires_at` for any generation UUID. |
| `list_recent_generations` | Lists recent generations so the agent can reuse previous results as references for editing, video, upscaling, or 3D. |

---

## Supported AI Models (58+ Active)

Call `list_models` for the authoritative live list and exact per-tier RUB pricing. Highlights include:

- **Images (24 models, up to 8K & transparent PNG):**
  - `nano-banana-3` (1K–8K, up to 14 refs, transparent PNG), `nano-banana-2-1`, `nano-banana-pro`, `nano-banana-2`
  - `seedream-5-5` (transparent PNG), `seedream-pro`, `seedream-flash`, `seedream-lite`
  - `gpt-image-2-6` (economy/1K, transparent PNG), `gpt-image-2-5-flare`, `gpt-image-2-5-sunburst`
  - `flux-2` (Pro & Flex), `kling-4-0-image`, `minimax-h3-image`, `grok-imagine-2`, `qwen-2-1`, `wan-2-7-image`, `z-image`
- **Video (24 models, up to 4K, audio & multimodal references):**
  - **ByteDance Seedance:** `seedance-2-6` (720p/1080p/4K, 4–30s, up to 30 images / 10 videos / 10 audios, edit mode `-1`), `seedance-2-6-flash` (720p/1080p), `seedance-2-5`, `seedance-2-5-flash`, `seedance-2`, `seedance-2-fast`, `seedance-2-mini`
  - **Meta:** `muse-video-2-0` (4–30s with built-in synchronized audio/dialogue, up to 20 images / 5 videos / 5 audios, `previous_video_url` continuation)
  - **Kling:** `kling-4-0`, `kling-3-0-omni`, `kling-3-0`, `kling-3-0-turbo`, `kling-2-6`
  - **Google & xAI:** `veo-3-1-lite`, `gemini-omni-1-2`, `grok-imagine-1-5`, `grok-imagine`
  - **Alibaba & MiniMax:** `wan-3-0`, `wan-3-0-prime`, `wan-2-7`, `happywan`, `happywan-prime`, `happyhorse`, `minimax-h3`
- **Audio (4 models):** `gemini-tts` (30 voices), `seed-audio-1-5`, `suno` (V6), `suno-sounds`
- **3D (1 model):** `seed3d-3-0` (Low → Ultra, 4K/8K PBR textures, GLB/OBJ/FBX/USDZ/3MF/STL)
- **Upscaling (3 models):** `image-upscale`, `topaz-upscale`, `video-upscale`
- **Prompt Lab:** `prompt-lab` (`gemini`, `gpt`, `claude`, `grok`, `argon`)

---

## Retention & Billing Policy

- **Billing:** Pay-as-you-go in RUB (`1 coin = 1 RUB`), no subscription required. Failed generations are refunded automatically.
- **Result retention:** Generated media (`result_url`) is hosted for **14 days** (`expires_at` is returned on every completed job). Download important assets locally before expiration.
- **Upload retention:** Temporary files uploaded via `upload_media` are kept for **7 days**.

---

## Links & Support

- Website & Web Generator: [https://wttool.ru](https://wttool.ru/)
- MCP Guide (Russian): [https://wttool.ru/guides/etool-mcp-ai-agents/](https://wttool.ru/guides/etool-mcp-ai-agents/)
- API Keys & Daily Limits: [https://wttool.ru/app/profile#api-key](https://wttool.ru/app/profile#api-key)
- Issues & Feedback: [GitHub Issues](https://github.com/papai322/etool-mcp/issues)
