---
name: etool-media-generation
description: Generate and edit images, videos, audio/TTS, 3D models, upscales, and prompts via the ETool (wttool.ru) Remote MCP server (55+ active AI models, paid in RUB, 1 coin = 1 RUB). Always query `list_models` for live models and exact RUB prices before generating.
---

# ETool Remote MCP — Agent Operating Skill

## Connection

- **MCP Endpoint (Streamable HTTP JSON-RPC 2.0):** `https://api.wttool.ru/mcp`
- **Auth header:** `X-API-Key: <USER_API_KEY>` (also accepts `Authorization: Bearer <USER_API_KEY>` or OAuth 2.1 + PKCE)
- **Get/reset API key & set daily spend limit:** `https://wttool.ru/app/profile#api-key`
- **Currency:** `1 coin = 1 RUB`. Failed jobs are automatically refunded.

## Live Models & Prices (CRITICAL — Single Source of Truth)

ETool continuously adds new AI models and updates RUB prices on the server **without requiring API-key reconnection**. Never rely on memorized model lists or static prices from this file:

1. **Inside MCP (authoritative, always live):**
   - Call `list_models(category="all"|"image"|"video"|"audio"|"3d"|"upscale"|"prompt", flagship_only=false)` to get every currently enabled model `id`, live `prices_rub` (per tier/resolution/mode), `pricing_unit`, `aspect_ratios`, `durations`, `max_prompt_chars`, and reference limits (`max_references`, `max_reference_images`, `max_reference_videos`, `max_reference_audios`).
   - Use `flagship_only=true` for a quick shortlist of current top models.
   - Call `get_balance` to check `balance_rub`, `spent_today_mcp_rub`, and `daily_spend_limit_rub`.
2. **Public web references (human/web lookup):**
   - Full model directory & live tariffs: `https://wttool.ru/models/`
   - AI-readable platform overview: `https://wttool.ru/llms.txt`
   - Latest version of this skill file: `https://wttool.ru/downloads/etool-skill.md`

## Required Workflow

1. **Inspect before spending:** Call `get_balance` and `list_models(category=...)` to verify the exact live RUB price and calculate total cost before running a generation (especially for `per_second` video models).
2. **Confirm expensive jobs:** If a generation costs more than ~50 RUB (e.g., flagship video, 4K video, or High/Ultra 3D), briefly state the estimated cost and confirm with the user before running.
3. **Reuse previous outputs:** Call `list_recent_generations` when the user refers to a recently generated image/video/asset. Always pass the model's `id` (from `list_models`) or `base_model` (from `list_recent_generations`) into `generate_*`.
4. **Never re-run on `status: "processing"`:** `generate_image` and `upscale_media` wait up to 45s by default so they finish inside client 60s timeouts. If a heavy 4K/8K job is still running after 45s, the server cleanly returns `status: "processing"` with `generation_id` — wait 15–20s and poll `get_generation(generation_id)` instead of launching a duplicate job.

## Uploading Local Files (References, Video, Audio, 3D Views)

- **Small files (< 10 MB):** Use the MCP tool `upload_media(media_type="image"|"audio"|"video", filename=..., content_base64=...)`. It returns a public ETool URL stored for **7 days**.
- **Large files (images up to 20 MB, audio up to 90 MB, video up to 100 MB):** Upload directly via multipart HTTP POST instead of base64:
  ```bash
  curl -sS -X POST https://api.wttool.ru/api/v1/upload/image \
    -H "X-API-Key: $ETOOL_API_KEY" \
    -F "file=@./local_photo.jpg"
  ```
  (Use `/api/v1/upload/video` for MP4/MOV/WebM/MKV and `/api/v1/upload/audio` for MP3/WAV.)
- **Important for Seedance video references:** `reference_video_urls` must be hosted on ETool (returned by `upload_media` / `/api/v1/upload/video` or a previous generation `result_url`) so the server can accurately measure input duration.

## Multimodal Video Modes (Seedance & Muse Video 2.0)

### Seedance Family (`seedance-2-6`, `seedance-2-5`, `seedance-2-5-flash`, `seedance-2*`)
All 4 modes work through `generate_video` — the server routes automatically based on the parameters you pass:

1. **Simple mode (Text-to-Video or First/Last Frame):** Pass `prompt` (and optionally `first_frame_url`, `last_frame_url`). Billed at `simple-1s-* × duration`.
2. **Reference Photo / Audio mode (no video input):** Pass `reference_image_urls` (up to 30 on `seedance-2-6`/`2-5`, 10 on `2-5-flash`, 9 on `2*`) and/or `reference_audio_urls` (up to 10 / 5 / 3). Refer to them as `@Image1..`, `@Audio1..` in `prompt`. Still billed at `simple-1s-* × duration` (no input-duration charge). Do not combine with `first_frame_url`/`last_frame_url`.
3. **Reference Video / Photo+Video mode (Pro billing):** Pass `reference_video_urls` (up to 10 videos ≤ 30s total on `2-6`/`2-5`, 5 ≤ 30s on `2-5-flash`, 3 ≤ 15s on `2*`), optionally combined with `reference_image_urls` and `reference_audio_urls`. Refer to them as `@Video1..`, `@Image1..`, `@Audio1..`. Server measures input video duration automatically and bills the **lower `pro-1s-*` rate × `(input_video_duration + output_duration)`**.
4. **Video Editing mode (`seedance-2-6`, `seedance-2-5`, `seedance-2-5-flash`):** Pass exactly **1** video in `reference_video_urls` and set `duration: -1` ("match original duration"; `aspect_ratio` becomes `adaptive` automatically). Billed at `pro-1s-* × (input_duration × 2)`.

### Muse Video 2.0 (`muse-video-2-0`)
- Multimodal 720p video with built-in synchronized dialogue & sound (4–30s, flat per-second rate from `list_models`).
- Supports up to 20 `reference_image_urls` (`@Image1..@Image20`), 5 `reference_video_urls` (total ≤ 30s, `@Video1..@Video5`), 5 `reference_audio_urls` (`@Audio1..@Audio5`), and `previous_video_url` to continue a previous shot (mention `"the previous video"` in `prompt`).

## Starting Recommendations (Always Verify Live via `list_models`)

| Task | Suggested `model` IDs | Notes |
|---|---|---|
| **Ultra-cheap draft / composition test** | `z-image` | Fast 1K draft before spending on flagship models |
| **Flagship photo / editing / transparent PNG / up to 8K** | `nano-banana-3` | Best all-rounder, up to 14 refs, `transparent_background: true` |
| **Fast affordable editing** | `nano-banana-2-1`, `qwen-2-1` | Great for batch edits; `qwen-2-1` excels at text & transparent PNG |
| **Photorealistic & stylized aesthetics** | `seedream-5-5` | Strong aesthetics & transparent PNG |
| **Editorial & graphic design visuals** | `flux-2` | Crisp editorial photography & UI/design graphics (Pro / Flex) |
| **Strict prompt adherence & Russian text on images** | `gpt-image-2-6` | Best when exact layout or Russian text matters (`economy` / `1K`) |
| **Flagship cinematic / multimodal video (up to 4K)** | `seedance-2-6`, `seedance-2-5`, `kling-4-0` | Async (1–5 min) — poll `get_generation` after 30–60s; check `simple-1s-*` vs `pro-1s-*` in `list_models` |
| **Fast / affordable multimodal video** | `muse-video-2-0`, `seedance-2-5-flash`, `seedance-2-mini`, `grok-imagine` | `muse-video-2-0` includes audio & video refs at low per-second cost |
| **Voiceover / SFX / Music** | `gemini-tts`, `seed-audio-1-5`, `suno-sounds`, `suno` | `seed-audio-1-5` expects spoken dialogue in quotes |
| **Photo → 3D model (GLB/OBJ/FBX/STL/3MF)** | `seed3d-3-0` | Single opaque object on clean background; real people rejected; `file_format="stl"` requires `texture=false` |
| **2K/4K/8K Upscale** | `image-upscale`, `topaz-upscale`, `video-upscale` | Use `upscale_media` tool |
| **Craft an optimized prompt** | `generate_prompt` | Synchronous, supports `gemini`, `gpt`, `claude`, `grok`, `argon` |

### High-Success Multi-Step Pipelines
- **Concept → 3D print / Blender asset:** Generate a clean studio photo of a single object on white background with `nano-banana-3` → pass `result_url` as `front_image_url` to `generate_3d(geometry_quality="low"|"medium", texture=true, file_format="glb")` (or `texture=false, file_format="stl"` for 3D printing).
- **Character/product refs → cinematic video:** Generate consistent character/product/location stills with `nano-banana-3` → pass their `result_url`s as `reference_image_urls` (`@Image1`, `@Image2`, ...) into `generate_video(model="seedance-2-6"|"muse-video-2-0", generate_audio=true)`.
- **Edit/restyle existing video:** Upload clip via `upload_media(media_type="video", ...)` (or take a previous `result_url`) → pass as `reference_video_urls: [url]` with `duration: -1` to `generate_video(model="seedance-2-6", ...)`.

## 14-Day Retention Policy (CRITICAL)

- Generated files (`result_url`) are stored on ETool servers for **14 days** (`retention_days: 14`, exact deadline in `expires_at`).
- Uploaded source files are stored for **7 days**.
- **Always download important results to the user's local workspace or explicitly remind the user to save the file before `expires_at`.**
