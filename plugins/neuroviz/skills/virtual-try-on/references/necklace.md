# Necklace Try-On — Agent Guide

_Reach for this app to put a necklace, pendant, chain, or choker from a product photo onto a model's neck — the everyday workhorse for Etsy/Amazon/Shopify listings and day-to-day social content._

## What it does — and what it will NOT do

**Does:**
- Places one necklace product (chain, pendant, choker, statement piece, or a layered look shot together) onto a model's neck and chest.
- Model handling: pass a model photo URL via `model_input`, or omit it and a model is generated. By default the photo only inspires a look-alike; with `preserve_model_look: true` the result keeps that person's recognizable look, in a new pose.
- Scale control via `product_size` (XS–XL), neck-and-chest framing via `is_closeup`, lifestyle vs. studio background via `is_lifestyle`, polished vs. natural model finish via `beauty_look`.
- STANDARD and PRO tiers up to 64 Mpx, one result per run, aspect-ratio control, PNG/JPG/WebP output with DPI and JPEG-quality settings.

**Will NOT do:**
- Retouch, polish, or enhance the necklace — it is placed exactly as it appears in the source photo.
- Change the design — metal, stones, pendant, or chain length stay as photographed. (To hang a pendant on a different chain, send that chain as `chain_photo`.)
- Place brooches, pins, or non-necklace chest pieces; or rings, earrings, bracelets, watches.
- Copy the model's photo exactly, not even with `preserve_model_look: true`: the person stays recognizable, but the pose is new and small details can differ.
- Guarantee exact pixel placement — for manual position/size control there is a dedicated Studio app (below).

## Choose it / don't choose it

| Situation | Verdict |
|---|---|
| Necklace/pendant/chain/choker product shot -> on-model listing photo | **Choose it** |
| Layered necklace look (all pieces in one photo, with an instruction) | **Choose it** |
| Rings | Use **Rings Try On** |
| Earrings | Use **Earrings Try-On** |
| Bracelets or bangles | Use **Bracelet Try-ON** |
| Watches | Use **Watch Try-On** |
| Brooches, pins, non-necklace chest-worn pieces | Use **Product + Model Studio** |
| Several jewelry types on one model in one run | Use **Jewelry Set Try-On** |
| Setting the placement and size on the model yourself (or the piece keeps getting cut off) | Use **Necklace Try-On Studio** — position and resize the necklace on a schematic model before generating |
| Necklace needs cleanup/polish first | **Jewelry Retoucher Precision** (clean, sharp photo) or **Jewelry Retoucher Rescue** (rough or worn) first, then return |
| Change the necklace's metal, stones, or length | **Jewelry Modifier Pro** first, then return |

## Inputs that make or break the result

- `jewelry_photo_1` (required), `model_input` (optional) and `chain_photo` (optional) are publicly reachable HTTPS URLs.
- `chain_photo` (optional) — a chain on its own (no pendant). The pendant from the main photo is hung on this chain, replacing any chain it was photographed with; exactly one chain appears. Only send it when the pendant has no chain or its chain should change. Never send the same image as the main photo: the run is refused. Chain length follows `user_instructions` when given, otherwise a natural length for the pendant.
- **Clean product shot on a plain background** — not the necklace being worn or on a bust; extraction from worn shots is unreliable.
- **Sharp, high-resolution, tightly framed.** If the necklace is small in the frame, crop close before hosting and pass the cropped version's URL — unresolved fine detail (delicate chains, small engraving) gets reconstructed and may change. Use original files, never screenshots or recompressed web images.
- **Show true proportions:** whole piece visible, straight-on, no heavy cropping of the piece itself, no extreme perspective — this is how the app reads its real size.
- **No glare:** even, diffused light so chain, setting, and stones read clearly.
- **Model reference:** single person, ideally a bare neck (an existing necklace interferes with placement) and a visible neckline — open collar, V-neck, scoop neck. A fully covered neck/chest blocks correct placement; a high collar pushes the necklace out of its natural position. When in doubt, omit `model_input`.
- **The user wants their own model in the picture:** send `preserve_model_look: true` with `model_input`. It is off by default and costs no extra credits. The result keeps the recognizable person in the photo (the face if it shows, skin tone, hair, clothes), with the background and light close to the photo, in a new natural pose that shows the necklace. While it is on, `is_closeup`, `is_lifestyle` and `beauty_look` are ignored and the framing follows the photo: for a close-up, crop the photo to the neck and chest before hosting it. Changes to the person or the background in `user_instructions` still apply. Use a real person's photo only with that person's consent. Without a model photo the run is refused before any charge.
- If the photo contains multiple necklaces, disambiguate in `user_instructions` ("use the gold one" / "layer all necklaces together") or crop to the one you want before hosting.

**Pre-flight checklist before spending credits:**
1. Clean product shot of the necklace on a plain background — not worn, not on a bust, not a screenshot.
2. Whole piece visible straight-on, sharp, filling the frame (crop before hosting if not), no glare.
3. `product_size` reflects the piece's real-world scale.
4. If `model_input` is set: one person, bare neck, visible neckline; `preserve_model_look` is `true` if the user wants that person kept. Otherwise omit it.
5. `is_closeup`/`is_lifestyle` match the intended shot (both are ignored while `preserve_model_look` is on); `user_instructions` holds model preferences only.

## Parameter playbook

Exact names and values from the schema. Omitted optionals use their defaults.

| Parameter | Type | Default | Values / range |
|---|---|---|---|
| `jewelry_photo_1` | image_url | — | required; necklace, pendant, or chain |
| `chain_photo` | image_url | empty | optional; a chain on its own to hang the pendant on (replaces the pendant's own chain) |
| `product_size` | string | `"M (Medium)"` | `"XS (Extra Small)"`, `"S (Small)"`, `"M (Medium)"`, `"L (Large)"`, `"XL (Extra Large)"` |
| `model_input` | image_url | empty | optional model photo (single person, bare neck preferred): a style reference, or the person to keep with `preserve_model_look` |
| `preserve_model_look` | boolean | `false` | `true` = keep the person in `model_input` (then required; `is_closeup`, `is_lifestyle` and `beauty_look` are ignored), `false` = the photo only inspires a look-alike |
| `gender` | string | `"female"` | `"female"`, `"male"` |
| `is_closeup` | boolean | `true` | `true` = focus on neck and chest, `false` = show more of the model |
| `is_lifestyle` | boolean | `false` | `true` = lifestyle background, `false` = clean studio |
| `beauty_look` | boolean | `true` | `true` = glamorous beauty shot with professional makeup, `false` = clean catalog look; applies on every tier |
| `model_tier` | string | `"ViTryon STANDARD - 1Mpx"` | `"ViTryon STANDARD - 1Mpx"`, `"ViTryon STANDARD - 4Mpx"`, `"ViTryon PRO - 1Mpx"`, `"ViTryon PRO - 4Mpx"`, `"ViTryon PRO - 16Mpx"`, `"ViTryon PRO - 64Mpx"` |
| `aspect_ratio` | string | `"auto"` | `"auto"`, `"1:1"`, `"1:4"`, `"1:8"`, `"2:3"`, `"3:2"`, `"3:4"`, `"4:1"`, `"4:3"`, `"4:5"`, `"5:4"`, `"8:1"`, `"9:16"`, `"16:9"`, `"21:9"` |
| `user_instructions` | string | empty | model preferences only (hair, skin, lighting, styling), any language |
| `extension` | string | `"png"` | `"png"`, `"jpg"`, `"webp"` |
| `lossless_webp` | string | `"true"` | `"false"`, `"true"` (WebP only) |
| `dpi` | integer | `300` | 72–300 |
| `quality` | integer | `80` | 50–100 (JPEG only) |

Tier guide: STANDARD is fast, with realistic metal shine, up to 4 Mpx and less fine detail than PRO. PRO is the highest precision and fidelity (most natural skin, light and colours), up to 64 Mpx; the PRO sizes are about 1, 4, 16 and 64 megapixels (1K, 2K, 4K and 8K), and larger sizes take longer and use more credits. Older tier names are still accepted and map to PRO at the same size.

**Recipe 1 — standard catalog close-up, generated model, cheap draft:**
```json
{"jewelry_photo_1": "https://example.com/pendant.jpg"}
```
(Defaults give a close-up on a studio background, female model, STANDARD 1 Mpx tier.)

**Recipe 2 — final listing image, petite pendant, portrait crop:**
```json
{"jewelry_photo_1": "https://example.com/dainty-pendant.jpg", "product_size": "S (Small)", "model_tier": "ViTryon PRO - 4Mpx", "aspect_ratio": "4:5"}
```

**Recipe 3 — the user's own model kept, statement piece (framing and background follow the model photo):**
```json
{"jewelry_photo_1": "https://example.com/statement-necklace.jpg", "product_size": "L (Large)", "model_input": "https://example.com/own-model-vneck-bare-neck.jpg", "preserve_model_look": true, "model_tier": "ViTryon PRO - 16Mpx", "user_instructions": "soft golden-hour lighting"}
```

**Recipe 4 — natural-look male model, chain, print-ready JPG:**
```json
{"jewelry_photo_1": "https://example.com/curb-chain.jpg", "gender": "male", "beauty_look": false, "model_tier": "ViTryon PRO - 4Mpx", "extension": "jpg", "quality": 95}
```

## Common failures -> cause -> fix

- **"No necklace found" / input rejected** -> image does not read as a necklace product shot -> pass a clear product photo of the necklace or pendant on a plain background.
- **Wrong jewelry type in the photo** -> this app handles necklaces only -> route rings to **Rings Try On**, earrings to **Earrings Try-On**, bracelets to **Bracelet Try-ON**, watches to **Watch Try-On**, brooches/pins to **Product + Model Studio**, multi-type combos to **Jewelry Set Try-On**.
- **Necklace too large or too small on the model** -> scale selector mismatch -> set `product_size` to match the real piece (`"L (Large)"`/`"XL (Extra Large)"` for oversized, `"S (Small)"`/`"XS (Extra Small)"` for delicate) and re-run. If the selector still cannot land the proportions, switch to **Necklace Try-On Studio** for manual position + size control. Also verify the source shows the whole piece straight-on without extreme perspective.
- **Necklace cut off at the frame edge** -> framing/placement limits of the automatic try-on -> re-run with `is_closeup` toggled, or use **Necklace Try-On Studio**, where you set the placement and size yourself.
- **Pendant shape, chain style, stones, engraving, or clasp changed** -> the app reconstructs what it cannot resolve: piece small in frame, soft focus, glare hiding parts, very fine detail, or a compressed/screenshot source -> crop tighter before hosting, use the sharpest original file, diffuse the lighting; for detail that must survive exactly, retouch first with **Jewelry Retoucher Precision** (or **Jewelry Retoucher Rescue** for rough/worn photos) and run the clean result through the try-on.
- **Necklace looks dull or worn in the result** -> the app places it exactly as photographed, no retouching -> retouch the product photo first (**Jewelry Retoucher Precision** / **Jewelry Retoucher Rescue**), then re-run.
- **Placement looks wrong near clothing** -> the model reference's neck/chest was covered or had a high neckline -> use a reference with a visible neckline (open collar, V-neck, scoop neck) or omit `model_input`.
- **Old necklace from the reference interferes** -> reference model already wearing a chain -> use a bare-neck reference or omit `model_input`.
- **Result framing does not match the reference** -> with `preserve_model_look` off, `is_closeup` contradicts the reference: `true` crops to neck/chest even from a wide reference; `false` regenerates more of the model from a neck close-up reference -> align `is_closeup` with the shot you want, and keep `user_instructions` consistent with it.
- **Background does not match the reference** -> with `preserve_model_look` off, `is_lifestyle` contradicts the reference type -> `true` for a lifestyle environment, `false` for clean studio.
- **Skin/makeup too polished or too plain** -> `beauty_look` controls the finish (`true` = editorial, `false` = natural), on every tier.
- **Model is not the person in the reference** -> `preserve_model_look` was off (the default), so the photo only inspired a look-alike -> re-run with `preserve_model_look: true`. With it on the person stays recognizable, but the pose is new and small details can differ; no configuration keeps the photo pixel-for-pixel.
- **`is_closeup`, `is_lifestyle` or `beauty_look` changed nothing** -> `preserve_model_look` is on, so the framing, background and look follow the model photo -> crop the model photo to the area you want, ask for another background or look in `user_instructions`, or turn the switch off.
- **Try-on instructions confused the output** -> directives like "place the necklace on the model" in `user_instructions` fight the automatic placement -> keep `user_instructions` to model preferences only, or leave it empty for the best dynamic result.

## Cost notes

- **Base: 20 credits** per run at the default `"ViTryon STANDARD - 1Mpx"` tier.
- `model_tier` sets the price per run (credits): STANDARD 1 Mpx **20**, STANDARD 4 Mpx **40**, PRO 1 Mpx **20**, PRO 4 Mpx **40**, PRO 16 Mpx **80**, PRO 64 Mpx **200**.
- Discounted regeneration (credits): STANDARD 1 Mpx **7**, STANDARD 4 Mpx **15**, PRO 1 Mpx **7**, PRO 4 Mpx **14**, PRO 16 Mpx **26**, PRO 64 Mpx **69**.
- Each run returns one result and is charged once; to compare several results, submit several runs, each charged separately (e.g., 4 STANDARD 1 Mpx runs = 80; 2 runs at PRO 4 Mpx = 80).
- Cost-efficient loop: settle `product_size`, framing, and model look at `"ViTryon STANDARD - 1Mpx"`, then produce the deliverable once at a PRO tier.
- Use `estimate_run_cost` for the exact number before committing a run.
