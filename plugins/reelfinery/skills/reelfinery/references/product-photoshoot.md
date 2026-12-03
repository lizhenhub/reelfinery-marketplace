# Scene 2 — Product photoshoot (LIVE)

## Trigger
"product photos from one pic", "ad stills", "my product in a new setting".

## Live tool — product_photoshoot
Google Nano Banana 2.1 edit. Params: `images[]` (public HTTPS URLs of the product photo), `prompt` (new scene), `aspect`, `resolution` (1k/2k/4k).

- Cost: **12 credits ($0.12)** per image — upstream $0.04.

## Do this
1. Ask for the product image. If the user provides a local file, call `upload_asset` first to get a public URL, then pass it in `images[]`.
2. Write 4–6 angle prompts yourself (free): hero shot, macro detail, in-use, lifestyle, scale, packaging.
3. State cost (×N images), call `product_photoshoot` per angle, deliver all image paths.
4. Offer to turn them into a product film via `film.md`.
---

**Official reference**: product-photoshoot showcase — https://reelfinery.com/showcase/
