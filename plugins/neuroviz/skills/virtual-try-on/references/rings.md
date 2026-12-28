# Rings Try On — Agent Guide

_Reach for this app when a ring product photo needs to be shown worn on a realistic model hand — for listings, social posts, or lookbooks._

## What it does — and what it will NOT do

**Does:** Places a ring from a product photo (public HTTPS URL) onto a model's hand. The model can be generated from scratch, guided by an optional model photo, or be the person in that photo (`preserve_model_look: true`). Control gender, hand (left/right), finger, ring size (XS–XL), close-up vs wider framing, white-studio vs lifestyle environment, and output tier (STANDARD, or PRO up to 64 Mpx) and aspect ratio. The ring is placed exactly as it appears in the photo — same design, same finish.

**Will NOT do:**
- Retouch, polish, or enhance the ring. Whatever the product photo shows is what lands on the hand.
- Change the ring's design — metal, stones, shape, size of the piece itself.
- Handle other jewelry types (earrings, necklaces, bracelets, watches) or multiple jewelry types in one run.
- Copy a model photo exactly. By default it is a STYLE GUIDE: the output model looks similar, but pose, hand shape, and details differ. With `preserve_model_look: true` the same recognizable person or hand is kept, in a new pose that fits the ring, and small details can still differ. Never promise an exact copy.

## Choose it / don't choose it

**Choose it for:**
- Product photos of rings (single or a pair) on plain backgrounds → on-hand context shots
- Engagement, statement, and fashion rings for e-commerce listings and social content
- Trying several model styles, hand poses, or crops on the same ring (submit several runs; each returns one result and is charged separately)

**Don't choose it when:**
- The ring photo needs retouching or cleanup first → **Jewelry Retoucher Precision** (clean, sharp photo) or **Jewelry Retoucher Rescue** (rough photo or worn piece), then return here with the retouched output's URL
- The design itself should change (metal, stones, shape) → **Jewelry Modifier Pro** first, then try on the modified result
- The photo shows earrings → **Earrings Try-On**; necklace or pendant → **Necklace Try-On**; bracelet or bangle → **Bracelet Try-ON**; watch → **Watch Try-On**
- Several jewelry types must appear together on one model → **Jewelry Set Try-On**

## Inputs that make or break the result

- **`jewelry_photo_1`: a clear product photo of a ring, outer surface visible.** A shot showing only the inner band (the side that touches the finger) cannot be placed correctly — the app needs the decorated outer surface. A three-quarter or front angle that matches how the ring reads when worn gives the most predictable result.
- **Orientation matters for placement.** If placement comes out wrong or rotated, rotate the ring image so its orientation matches how it sits when worn, host the rotated version, and pass that URL.
- **Fill the frame.** A ring that is tiny in the photo with lots of empty background loses fine detail. Crop close before hosting and pass the cropped version's URL.
- **Sharpness carries through.** A soft photo still runs, but fine details are lost in the result. For sharp output, pass a higher-quality source.
- **One ring, or say which.** With multiple rings in the photo and no instructions, the choice is ambiguous. Either crop to the one ring, or set `user_instructions` like "use the ring on the left" or "place all rings together".
- **Model reference (optional): bare hands work best.** Rings already worn in the reference can interfere with placement. Leave `model_input` empty to have the model generated. While `preserve_model_look` is off, match the reference type to `is_closeup`: a hand close-up reference pairs with `is_closeup: true`; a wider model shot pairs with `is_closeup: false` — mismatches mean more of the output is generated rather than guided by the reference.
- **The user wants their own model or hand in the picture:** send `preserve_model_look: true` with `model_input`. It is off by default and costs no extra credits. The result keeps the recognizable person in the photo (the face if it shows, skin tone, hands and nails, clothes), with the background and light close to the photo, in a new natural pose that shows the ring. While it is on, `is_closeup`, `is_lifestyle` and `is_glamour` are ignored and the framing follows the photo: for a close-up, crop the photo to the hand before hosting it. Changes to the person or the background in `user_instructions` still apply. Use a real person's photo only with that person's consent. Without a model photo the run is refused before any charge.
- **Clean piece, neutral light.** Colored light or nearby colored surfaces shift metal/stone color; dirt specks in channels or prongs can be read as detail. Clean and neutrally lit sources keep the ring true.

## Parameter playbook

| Parameter | Type | Required | Default | Values / notes |
|---|---|---|---|---|
| `jewelry_photo_1` | image_url | yes | — | Public HTTPS URL; good quality, angle showing the ring's features |
| `ring_gender` | string | no | `"female"` | Enum: `"male"`, `"female"` |
| `ring_finger` | string | no | `"ring"` | Enum: `"thumb"`, `"index"`, `"middle"`, `"ring"`, `"pinky"`. For any non-ring finger, providing `model_input` is highly recommended |
| `ring_hand` | string | no | `""` | Enum: `""`, `"left"`, `"right"` (empty = unspecified) |
| `model_input` | image_url | no | `""` | Optional model photo: a style guide, or the person to keep with `preserve_model_look`. Empty = model generated |
| `preserve_model_look` | boolean | no | `false` | `true` = keep the person or hand in `model_input` (then required; `is_closeup`, `is_lifestyle` and `is_glamour` are ignored); `false` = the photo only inspires a look-alike |
| `is_lifestyle` | boolean | no | `false` | `true` = lifestyle environment; `false` = white studio background |
| `is_closeup` | boolean | no | `true` | `true` = only the hand with the ring; `false` = model's face may be visible |
| `is_glamour` | boolean | no | `true` | "Beauty Look": `true` = glamorous beauty shot with professional makeup, `false` = clean catalog look; applies on every tier |
| `model_tier` | string | no | `"ViTryon STANDARD - 1Mpx"` | Enum: `"ViTryon STANDARD - 1Mpx"`, `"ViTryon STANDARD - 4Mpx"`, `"ViTryon PRO - 1Mpx"`, `"ViTryon PRO - 4Mpx"`, `"ViTryon PRO - 16Mpx"`, `"ViTryon PRO - 64Mpx"` |
| `product_size` | string | no | `"M (Medium)"` | Enum: `"XS (Extra Small)"`, `"S (Small)"`, `"M (Medium)"`, `"L (Large)"`, `"XL (Extra Large)"` — reference size of the ring on the hand |
| `user_instructions` | string | no | `""` | Leave blank; use only for something more specific than "put a ring on a model". Multi-language |
| `quality` | integer | no | `80` | 50–100 (JPEG quality) |
| `dpi` | integer | no | `300` | 72–300 |
| `extension` | string | no | `"png"` | Enum: `"png"`, `"jpg"`, `"webp"` |
| `lossless_webp` | string | no | `"true"` | Enum: `"false"`, `"true"` (strings) |
| `aspect_ratio` | string | no | `"auto"` | Enum: `"auto"`, `"1:1"`, `"1:4"`, `"1:8"`, `"2:3"`, `"3:2"`, `"3:4"`, `"4:1"`, `"4:3"`, `"4:5"`, `"5:4"`, `"8:1"`, `"9:16"`, `"16:9"`, `"21:9"`. `"auto"` matches the crop's aspect |

Tier guide: STANDARD is fast, with realistic metal shine, up to 4 Mpx and less fine detail than PRO. PRO is the highest precision and fidelity (most natural skin, light and colours, and the ring on the asked finger most often), up to 64 Mpx; the PRO sizes are about 1, 4, 16 and 64 megapixels (1K, 2K, 4K and 8K), and larger sizes take longer and use more credits. Older tier names are still accepted and map to PRO at the same size.

**Recipe 1 — clean catalog hand shot (cheapest, defaults do the work):**
```json
{"jewelry_photo_1": "https://cdn.example.com/solitaire.jpg"}
```

**Recipe 2 — lifestyle social shot, generated model, PRO 4 Mpx, portrait crop:**
```json
{"jewelry_photo_1": "https://cdn.example.com/gold-band.jpg", "is_lifestyle": true, "is_closeup": false, "model_tier": "ViTryon PRO - 4Mpx", "aspect_ratio": "4:5"}
```

**Recipe 3 — men's signet ring, index finger of the left hand, large size:**
```json
{"jewelry_photo_1": "https://cdn.example.com/signet.jpg", "ring_gender": "male", "ring_finger": "index", "ring_hand": "left", "product_size": "L (Large)", "model_input": "https://cdn.example.com/male-hand-ref.jpg"}
```

**Recipe 4 — A/B candidate at 16 Mpx (one result per run; submit it several times to compare, each run charged separately):**
```json
{"jewelry_photo_1": "https://cdn.example.com/halo-ring.jpg", "model_tier": "ViTryon PRO - 16Mpx"}
```

**Recipe 5 — the user's own model or hand kept (framing and background follow the model photo):**
```json
{"jewelry_photo_1": "https://cdn.example.com/gold-band.jpg", "model_input": "https://cdn.example.com/own-model-bare-hands.jpg", "preserve_model_look": true, "model_tier": "ViTryon PRO - 4Mpx"}
```

## Common failures -> cause -> fix

| Failure | Cause | Fix |
|---|---|---|
| "Couldn't find a ring" rejection | The image shows no ring — or shows earrings/necklace/bracelet/watch | Pass a clear ring product photo; for other types route to **Earrings Try-On**, **Necklace Try-On**, **Bracelet Try-ON**, **Watch Try-On**; mixed pieces → **Jewelry Set Try-On** |
| Ring too large or too small on the hand | `product_size` doesn't match the real piece | Set `product_size` to match (`"L (Large)"`/`"XL (Extra Large)"` for massive rings, `"S (Small)"`/`"XS (Extra Small)"` for tiny ones) and re-run — this resolves most proportion issues. A clear, straight-on, uncropped source also helps proportions read correctly |
| Placement incorrect / ring sits at an odd angle | Source photo's orientation or angle doesn't match how the ring is worn; or only the inner band is visible | Rotate the ring image to match worn orientation and pass that URL; use a three-quarter or front-angle photo showing the outer, decorated surface |
| Ring details changed or muddy in the result | Source too soft, ring too small in frame, or debris misread as stones | Pass a sharper, tighter-cropped URL; clean the piece before shooting; a higher `model_tier` preserves more fine detail |
| Metal or stone color shifted | Colored light/background reflecting into the metal, or glare on stones | Reshoot in neutral light on a neutral background; you may also state the true color in `user_instructions` ("the band is white gold — keep it cool silver-toned") |
| Output model isn't the person in the reference | `preserve_model_look` was off (the default), so the photo only inspired a look-alike | Re-run with `preserve_model_look: true`. With it on the person or hand stays recognizable, but the pose is new and small details can differ |
| `is_closeup`, `is_lifestyle` or `is_glamour` changed nothing | `preserve_model_look` is on, so the framing, background and look follow the model photo | Crop the model photo to the area you want, ask for another background or look in `user_instructions`, or turn the switch off |
| Result crops to the hand but a wider scene was wanted (or vice versa) | With `preserve_model_look` off, `is_closeup` conflicts with the reference type or the instructions | Wider shot → `is_closeup: false`; hand-focused → `is_closeup: true`; keep `user_instructions` consistent with the chosen framing |
| Stray or doubled rings near the placement | The model reference's hands already wear rings | Pass a bare-hands reference URL, or omit `model_input` |
| Wrong ring picked from a multi-ring photo | Ambiguous source with no guidance | Crop to the intended ring, or set `user_instructions` ("use the ring on the left" / "place all rings together") |
| Request to polish/fix or redesign the ring | Out of scope — this is placement only | Retouch first: **Jewelry Retoucher Precision** or **Jewelry Retoucher Rescue**; redesign: **Jewelry Modifier Pro**; then re-run the try-on with the new output's URL |

## Cost notes

- **Base: 20 credits** per run at the default `"ViTryon STANDARD - 1Mpx"` tier.
- `model_tier` sets the price per run (credits): STANDARD 1 Mpx **20**, STANDARD 4 Mpx **40**, PRO 1 Mpx **20**, PRO 4 Mpx **40**, PRO 16 Mpx **80**, PRO 64 Mpx **200**.
- Discounted regeneration (credits): STANDARD 1 Mpx **7**, STANDARD 4 Mpx **15**, PRO 1 Mpx **7**, PRO 4 Mpx **14**, PRO 16 Mpx **26**, PRO 64 Mpx **69**.
- **Each run returns one result and is charged once**; to compare several looks, submit several runs, each charged separately (e.g. 3 runs at PRO 4 Mpx = 3 x 40 = 120 credits).
- Cost-efficient loop: settle `product_size`, the finger and the framing at `"ViTryon STANDARD - 1Mpx"`, then produce the deliverable once at a PRO tier.
- `quality`, `dpi`, `extension`, `lossless_webp`, `aspect_ratio`, framing booleans, and instructions do not affect price.
- Enum strings must be copied exactly (case and spacing included, e.g. `"M (Medium)"`) — off-spec values are rejected before any charge. Use `estimate_run_cost` for the exact figure.
