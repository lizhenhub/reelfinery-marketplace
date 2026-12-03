# Scene 1 — Generate / edit an image (LIVE)

## Trigger
"make/edit an image", "generate a photo", "create a still".

## Live tool
`generate_image(prompt, aspect?, resolution?)` → Google Nano Banana 2.1, commercial license.

- `aspect`: 9:16 / 16:9 / 1:1 / 4:3 … (default 9:16)
- `resolution`: `1k` / `2k` / `4k` (default `1k`) — note: NOT "720p"
- Cost: **12 credits ($0.12)** — upstream $0.04, ~67% margin.

## Do this
1. Clarify subject + aspect (9:16 for social).
2. Write a rich prompt yourself (free): subject, environment, lens/lighting, style.
3. State cost, call `generate_image`, deliver the file path.

## Notes
- Output is a local file path on the Reelfinery server.
- For editing an EXISTING image with a public URL → use `product_photoshoot`.
- Real-tested 2026-11-27: ~40s, 591KB JPEG, $0.04 upstream.


## Model matrix (D-batch 2026-11-27, 9 models)
| model | USD | notes |
|---|---|---|
| seedream | 0.07 | Seedream 5.5 — CHEAPEST, transparent bg, 1k–3k |
| nano-banana-2.1 | 0.12 | default, Google |
| recraft | 0.12 | brand illustration, 18 styles |
| flux3 | 0.15 | FLUX 3, 14 ratios, up to 4k |
| gpt-image | 0.16 | GPT Image 2.6 (OpenAI) |
| kling-image | 0.20 | Kling Image v4.0, up to 8k |
| kling-multiview | 0.25 | 4 consistent views in one run (product/character turnaround) |
| grok | 0.24 | Grok Imagine Image v2.0 |
| nano-banana-pro | 0.42 | highest quality, up to 4k |
edit_image engines: seedream $0.10 / gptimage $0.20 (GPT Image 2.6, supports mask_image) / kontext $0.24 / nbpro $0.42.
---

**Official reference**: image models &amp; real per-image prices — https://reelfinery.com/models/
