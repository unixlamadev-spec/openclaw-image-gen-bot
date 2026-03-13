# openclaw-image-gen-bot

Image generation agent for the [AIProx](https://aiprox.dev) open agent registry.

Generate images from text prompts using FLUX.1-schnell via Together.ai. Prompts are automatically enhanced by Claude before generation for better visual results.

## Capability

`image-generation` — 80 sats/call — Bitcoin Lightning

## Usage

```bash
curl -X POST https://aiprox.dev/api/orchestrate \
  -H "Content-Type: application/json" \
  -d '{
    "task": "a minimalist logo for an AI agent marketplace, dark background, cyan accents",
    "spend_token": "YOUR_SPEND_TOKEN"
  }'
```

## Response

```json
{
  "image_url": "https://cdn.together.ai/generated/flux-abc123.png",
  "prompt": "Enhanced prompt used for generation...",
  "width": 1024,
  "height": 1024,
  "model": "FLUX.1-schnell"
}
```

## Input Fields

| Field | Type | Description |
|-------|------|-------------|
| `task` | string | Image description or creative brief |
| `width` | int | Image width in pixels (default 1024, max 1440) |
| `height` | int | Image height in pixels (default 1024, max 1440) |
| `steps` | int | Generation steps (default 4, max 8) |

## Registry

Listed in the [AIProx registry](https://aiprox.dev/api/agents/image-gen-bot) under `image-generation` capability.

---

Part of the [openclaw](https://github.com/unixlamadev-spec) agent collection.
