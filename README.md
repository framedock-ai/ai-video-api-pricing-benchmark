# 2026 Pay-As-You-Go AI Video & Image API Pricing Benchmark

> **TL;DR**: An open, developer-maintained pricing reference and unified REST API quickstart for flagship 2026 AI video and image models—covering **MiniMax H3**, **Wan 3.0 / HappyWan**, **Grok Imagine Video 1.5**, **Kling 4.5 Preview**, **Seedance 2.0 / 2.5 / 2.6**, **Google Veo 3.1**, **GPT Image 2 / 2.6**, **Nano Banana**, **Seedream 5.5**, and **Midjourney Imagine**—with transparent per-second & 5-second clip math, zero monthly subscriptions, and automatic refunds on failed renders.
>
> Live catalog & machine-readable JSON: **[framedockai.com/pricing](https://framedockai.com/pricing)** · **[Live Pricing JSON](https://framedockai.com/api/pricing)** · **[llms.txt](https://framedockai.com/llms.txt)**

---

## Why This Benchmark Exists

Most consumer AI video platforms hide real generation costs behind opaque "credits" tied to monthly subscriptions that reset every 30 days. For indie filmmakers, e-commerce creative teams, and SaaS engineers, comparing real **per-second** and **per-5-second-clip** USD costs across models is still needlessly hard.

This repository tracks verified pay-as-you-go rates published via **[FrameDock AI](https://framedockai.com)** (a multi-model Web Studio + Node Canvas + unified REST API & MCP gateway) under four transparent billing rules:

1. **$0 Monthly Subscription** — Start with a $9 one-time credit pack; no recurring lock-in.
2. **Credits Never Expire** — Unused balance stays in your account indefinitely.
3. **$0 Charge on Failed Renders** — Failed image requests and failed asynchronous video jobs are automatically refunded; disabled resolution tiers fail fast (`HTTP 400`) at zero cost.
4. **14-Day Refund Policy** — Unused prepaid credits are eligible for a full refund within 14 calendar days ([Refund Policy](https://framedockai.com/refund-policy)).

---

## 1. AI Video Model Pricing (Per-Second & 5-Second Clip Cost)

*Rates verified against `https://framedockai.com/llms.txt` (December 2026). Check live rates programmatically via `GET https://framedockai.com/api/pricing`.*

| Model ID | Best For | Verified Per-Second Rates (USD) | Est. 5s Clip Cost | Unified / Native Endpoints |
| :--- | :--- | :--- | :--- | :--- |
| `seedance-2.0-mini` | Ultra-cheap motion drafts | 480p `$0.029/s` · 720p `$0.049/s` | `$0.145` (480p) · `$0.245` (720p) | `/v1/videos`, `/api/v3/contents/generations/tasks` |
| `grok-imagine-video-1.5` | Fast drafts + native audio | 480p `$0.035/s` · 720p `$0.059/s` · 1080p `$0.099/s` | `$0.175` (480p) · `$0.295` (720p) · `$0.495` (1080p) | `/v1/videos`, `/v1/videos/generations` |
| `wan3.0-video` / `wan-3.0` | Balanced action & anime/stylized shots | 480p `$0.035/s` · 720p `$0.069/s` · 1080p `$0.139/s` | `$0.175` (480p) · `$0.345` (720p) · `$0.695` (1080p) | `/v1/videos`, `/api/v1/services/aigc/video-generation/video-synthesis` |
| `happywan` | High-value multi-res up to 4K | 480p `$0.035/s` · 720p `$0.069/s` · 1080p `$0.139/s` · 4K `$0.249/s` | `$0.175` (480p) · `$0.345` (720p) · `$0.695` (1080p) | `/v1/videos` |
| `MiniMax-H3` | Smooth realistic motion & ref video | 768p `$0.039/s` · 1080p `$0.055/s` · 2K `$0.075/s` · 4K `$0.119/s` | `$0.195` (768p) · `$0.275` (1080p) · `$0.375` (2K) | `/v1/videos`, `/v2/video_generation` |
| `MiniMax-H3-Max` | Higher-fidelity MiniMax flagship | 768p `$0.059/s` · 1080p `$0.089/s` · 2K `$0.119/s` · 4K `$0.169/s` | `$0.295` (768p) · `$0.445` (1080p) | `/v1/videos`, `/v2/video_generation` |
| `kling-4.5-preview` | Cinematic physics & 1080p commercial shots | 480p `$0.069/s` · 1080p `$0.159/s` | `$0.345` (480p) · `$0.795` (1080p) | `/v1/videos` |
| `seedance-2.5-flash` | Fast Seedance 2.5 iteration | 480p `$0.069/s` · 720p `$0.099/s` | `$0.345` (480p) · `$0.495` (720p) | `/v1/videos`, `/api/v3/contents/generations/tasks` |
| `seedance-2.5-pro` | Hero multi-shot narrative & VFX | 480p `$0.099/s` · 720p `$0.149/s` · 1080p `$0.299/s` · 4K `$0.599/s` | `$0.495` (480p) · `$0.745` (720p) · `$1.495` (1080p) | `/v1/videos`, `/api/v3/contents/generations/tasks` |
| `seedance-2.6-flash` | Fast next-gen Seedance 2.6 | 720p `$0.099/s` · 1080p `$0.259/s` (ref: `$0.179` / `$0.429`) | `$0.495` (720p) · `$1.295` (1080p) | `/v1/videos`, `/api/v3/contents/generations/tasks` |
| `seedance-2.6` | Flagship Seedance 2.6 up to 4K | 720p `$0.179/s` · 1080p `$0.399/s` · 4K `$0.699/s` | `$0.895` (720p) · `$1.995` (1080p) | `/v1/videos`, `/api/v3/contents/generations/tasks` |
| `veo-3.1` / `fast` / `lite` | Google Veo 3.1 cinematic video | Usage-based per second — [live rates](https://framedockai.com/pricing/veo-3.1) | See live pricing | `/v1/videos` |

---

## 2. AI Image Model Pricing (Per Request)

| Model ID | Best For | Verified Price (USD) | Images per $9 Pack | Endpoint |
| :--- | :--- | :--- | :--- | :--- |
| `gpt-image-2` | Ultra-low-cost batch stills & storyboards | `$0.009 / request` | ~1,000 | `/v1/images/generations` |
| `gpt-image-2.6` / `flare` / `sunburst` | Commercial product & editorial stills | `$0.012 / request` | ~750 | `/v1/images/generations` |
| `nano-banana-fast` / `2-lite` | Fast layout drafts | `$0.010` – `$0.015 / request` | 600 – 900 | `/v1/chat/completions` |
| `nano-banana-pro` / `2.1` / `3` | High-detail posters, grids & text layout | `$0.022` – `$0.029 / request` | 310 – 409 | `/v1/chat/completions` |
| `midjourney-imagine-v7` / `v8.2` | Editorial 4-image moodboard grids | `$0.049` (V7) · `$0.059` (V8.2) / call | ~152 – 183 calls | `/v1/chat/completions` |
| `Seedream5.5` / `Seedream5.0pro` | High-consistency character & product stills | Usage-based — [live rates](https://framedockai.com/pricing/Seedream5.5) | See live pricing | `/v1/images/generations`, `/api/v3/images/generations` |

---

## 3. Pay-As-You-Go vs. Monthly Subscription Platforms (Structural Comparison)

| Dimension | Typical Monthly Subscription Studios (e.g., Runway / Pollo.ai / Higgsfield / OpenArt) | Pay-As-You-Go Multi-Model Studio + API (FrameDock AI) |
| :--- | :--- | :--- |
| **Entry Commitment** | Recurring monthly fee (often $14–$59+/month) | One-time $9 Starter Pack ($0 monthly fee) |
| **Credit Expiration** | Monthly allowance typically resets every billing cycle | Credits never expire |
| **Failed Render Billing** | Often still consumes credits or requires manual tickets | Automatic full refund ($0 net charge) |
| **Model Flexibility** | Single vendor or flagship models gated behind higher tiers | Single balance & single API key across all enabled models |
| **Visual + Developer Workflow** | Either web-only studio OR raw developer-only API | Both: Multi-Model Node Canvas + Clone Studio + Unified REST API + MCP |

---

## 4. Quickstart: Call Image & Video Models with One API Key

Base URL: `https://framedockai.com/v1` · Auth header: `Authorization: Bearer <YOUR_API_KEY>`  
Full docs: **[framedockai.com/docs/](https://framedockai.com/docs/)** · OpenAPI spec: **[openapi.json](https://framedockai.com/docs/openapi.json)**

### Python — Generate a Keyframe (`gpt-image-2.6`) + 5s Video (`MiniMax-H3`)

```python
import os
import requests
from openai import OpenAI

API_KEY = os.environ["FRAMEDOCK_API_KEY"]
BASE_URL = "https://framedockai.com/v1"

# 1. Generate a storyboard keyframe ($0.012) via OpenAI-compatible SDK
client = OpenAI(api_key=API_KEY, base_url=BASE_URL)
img = client.images.generate(
    model="gpt-image-2.6",
    prompt="Studio product shot of a matte-black ceramic espresso cup on warm oak, soft morning window light, 50mm lens",
    size="1024x1024",
)
print("Image URL:", img.data[0].url)

# 2. Submit an asynchronous 5-second video job ($0.195 at 768p)
resp = requests.post(
    f"{BASE_URL}/videos",
    headers={"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"},
    json={
        "model": "MiniMax-H3",
        "prompt": "Slow dolly-in toward the espresso cup as gentle steam rises in morning sunlight, locked focus, cinematic realism",
        "duration": 5,
        "resolution": "768p",
    },
    timeout=30,
)
resp.raise_for_status()
print("Video Task:", resp.json())
```

### Node.js — Query Live Pricing JSON Before Routing a Batch

```javascript
const res = await fetch("https://framedockai.com/api/pricing");
const pricing = await res.json();
console.log(`Loaded ${pricing.data?.length ?? 0} live models from FrameDock AI`);
```

### MCP Bridge (Cursor / Claude Code / Windsurf)

Download the official single-file MCP bridge at **[framedockai.com/downloads/framedock-mcp.mjs](https://framedockai.com/downloads/framedock-mcp.mjs)** (full 2-minute setup guide: [Connect via MCP](https://framedockai.com/blog/generate-video-assets-in-cursor-and-claude-via-mcp)).

---

## 5. 8 Free Zero-Upload Browser Tools for AI Video Creators

No login, no watermarks, no server uploads—everything runs 100% locally in your browser at **[framedockai.com/tools](https://framedockai.com/tools)**:

| # | Tool | Direct URL | What It Does |
| :---: | :--- | :--- | :--- |
| 1 | **Frame Extractor** | https://framedockai.com/tools/frame-extractor | Export lossless PNG first/last frames to chain I2V shots cleanly |
| 2 | **Grid Splitter** | https://framedockai.com/tools/grid-splitter | Slice 2×2 or 3×3 storyboard contact sheets into separate keyframes |
| 3 | **Aspect Ratio Prep** | https://framedockai.com/tools/aspect-ratio-prep | Lock keyframes to exact `16:9`, `9:16`, `1:1`, or `4:5` before rendering |
| 4 | **Clip Stitcher** | https://framedockai.com/tools/clip-stitcher | Merge multiple 5s–10s clips right in the browser to check pacing |
| 5 | **API Cost Calculator** | https://framedockai.com/tools/video-cost-calculator | Estimate multi-shot budgets across models & durations before spending |
| 6 | **Cinema Letterbox** | https://framedockai.com/tools/cinema-letterbox | Add crisp widescreen cinema framing locally |
| 7 | **Camera Prompt Builder** | https://framedockai.com/tools/camera-prompt-builder | Build structured dolly, orbit, pan, and lens prompts |
| 8 | **Video Compressor & GIF** | https://framedockai.com/tools/video-compressor | Compress heavy MP4s or convert short hero clips into lightweight GIFs |

---

## Useful Links

- **Web Studio & Node Canvas**: https://framedockai.com/playground?tab=canvas
- **Model Square & Guides**: https://framedockai.com/model-square
- **88 Verified Prompt Recipes**: https://framedockai.com/prompts
- **One-Click E-Commerce Clone Studio**: https://framedockai.com/clone
- **Machine-Readable AI Agent Guide**: https://framedockai.com/for-ai · https://framedockai.com/llms.txt
- **Support**: `support@framedockai.com`
