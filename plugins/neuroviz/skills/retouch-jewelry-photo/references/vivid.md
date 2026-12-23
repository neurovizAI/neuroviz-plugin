# Jewelry Retoucher Vivid — Agent Guide

_Reach for this app when a good jewelry photo needs to become a bold, saturated marketing asset — richer color, deeper shadows, stronger contrast than a neutral catalog look._

## What it does — and what it will NOT do

**Does:**
- Retouches a single jewelry product photo into a rich, high-impact rendering with deeper shadows, stronger contrast, and more color intensity than a neutral catalog treatment. This is a deliberate look for marketing, social, and editorial use — not a lower-quality tier. Loose (unset) gemstones work too: a photo of a stone on its own needs no separate mode.
- Retouches the stone surfaces by default (`retouch_gemstones`: dust, lint, smudges and fine scratches go, natural inclusions stay), and lets you switch that off to leave the stones exactly as photographed.
- Takes a metal pick and up to 3 gemstone picks (Metal & Gemstone Colors) so specific metal and stone tones render accurately, and makes changes typed into `user_instructions` (see "Changes to the piece").
- Optional post-processing: place the piece on a solid-color background with a natural contact shadow, or output a fully transparent background; precise re-framing with per-side padding.
- One result per run, output as PNG, JPG, or WebP with DPI and JPEG-quality control.

**Will NOT do:**
- Repair physical wear — scratches, dents, tarnish, oxidation, or dirt on the piece itself.
- Recover blurry, dark, or otherwise poor photos. It enhances real detail; it cannot invent what the source does not show.
- Output above about 16 megapixels (4K sizes top out there; HQ is about 4 Mpx, SD about 1 Mpx).
- Place jewelry on a model, build styled scenes, or turn the piece into a completely new design or a different type of jewelry (that is **Jewelry Modifier Pro**). Smaller changes are fine: see "Changes to the piece" below.

## Choose it / don't choose it

| Situation | Verdict |
|---|---|
| Instagram/Pinterest creative, ad hero image, editorial shot with mood | **Choose it** |
| Need a transparent PNG or solid-color background straight out of the run | **Choose it** |
| Listing where the stones must stay exactly as shot | **Choose it**, set `retouch_gemstones: false` |
| Neutral, faithful catalog look | Use **Jewelry Retoucher Precision** (faithful, up to 64 Mpx) |
| Blurry, dark, low-quality source, or a worn/scratched/tarnished piece | Use **Jewelry Retoucher Rescue** |
| Styled scenes and creative backgrounds | Use **Creative Jewelry Photographer**, or **Creative Jewelry Photographer Vivid** for this same rich look |
| A new metal or stone, removing side stones, closing a claw | **Choose it**: describe the change in `user_instructions` |
| A completely new design or a different type of jewelry | Use **Jewelry Modifier Pro** |
| Show the piece on a person | Use **Rings Try On** / **Earrings Try-On** / **Necklace Try-On** / **Bracelet Try-ON** / **Watch Try-On** |

## Changes to the piece

Type a change into `user_instructions`, in any language, and the retoucher makes it while it retouches: metal or stone colour or type ("Make it white gold", "Change the center stone to a blue sapphire"), removing or adding a part ("Remove the small side stones"), closing an open claw, straightening a bent piece, engraving. Colour and type changes are the most reliable; structural changes such as removing stones can come out differently from run to run, so check the result before publishing and re-run if needed. Only a completely new design or a different type of jewelry gets a warning: send those to **Jewelry Modifier Pro**.

## Inputs that make or break the result

- `input_image_1` is the only image input: a publicly reachable HTTPS URL to the jewelry photo.
- **Fully in focus, details clearly visible, minimum ~2000px** on the shorter side. Soft or low-resolution sources are the #1 cause of fake/plastic-looking output and changed details.
- **Crop before you host.** If the piece is small in the frame with lots of empty background, crop tight to the subject first and pass the cropped version's URL. Small-in-frame subjects cause reconstructed (wrong) details.
- **Even, neutral lighting on a neutral background.** Colored walls, cloths, or lamps reflect into metal and shift its tone; glare on stone tables washes out facets.
- **Physically clean the piece before shooting.** Dust, polishing residue, or debris in channels and prong seats can be rendered as tiny stones instead of removed.
- Do NOT pre-cut the background — background handling is done by the app; pass the photo as shot (after cropping/rotating).
- Rotate to the correct orientation before hosting if the piece is sideways.

**Pre-flight checklist before spending credits:**
1. One sharp, in-focus product photo, ≥2000px, piece filling the frame (crop before hosting if not).
2. Neutral lighting, neutral background, no glare across stone tables, piece physically clean.
3. `retouch_gemstones` matches intent: `true` (default) for cleaned stone surfaces with natural inclusions kept, `false` to leave the stones exactly as photographed.
4. If exact tones matter, set them in Metal & Gemstone Colors (with several stones, say in `user_instructions` which pick goes where); otherwise `user_instructions` stays empty unless you want a change to the piece.
5. Transparency requested -> `bg_mode: "transparent"` with `extension` `"png"` or `"webp"`, never `"jpg"`.

## Parameter playbook

Exact names and values from the schema. Omitted optionals use their defaults.

| Parameter | Type | Default | Values / range |
|---|---|---|---|
| `input_image_1` | image_url | — | required; HTTPS URL |
| `retouch_gemstones` | boolean | `true` | `true` cleans the stone surfaces and keeps inclusions, `false` leaves the stones exactly as photographed |
| `keep_background` | boolean | `false` | `true` keeps the photo's own background, surface and lighting; the jewelry still gets the full retouch, and dust, lint and small marks on the background are cleaned. `false` removes the background and places the piece on a clean white background. With `true`, `bg_mode` is ignored (treated as `"off"` and never charged), `bg_shadow` and framing do nothing, and an `image_size` shape other than the photo's extends the setting to fill the frame (free) |
| `metal_color`, `metal_name` | string | empty | the metal pick: one hex plus its name (e.g. `"#d4a574"`, `"Rose Gold"`); send both |
| `gemstone_N_type`, `gemstone_N_color`, `gemstone_N_cut` (N = 1–3) | string | `"Not Selected"`, empty, `"Not Selected"` | stone slot N: type enum (switches the slot on), hex color, optional cut enum (`"Not Selected"` keeps the cut as photographed) |
| `user_instructions` | string | empty | blank for normal retouching; otherwise a change to the piece ("Make it white gold"), or which colour pick goes where |
| `image_size` | string | `"Square SD"` | `"Auto SD"`, `"Square SD"`, `"Portrait 4:3 SD"`, `"Portrait 16:9 SD"`, `"Landscape 4:3 SD"`, `"Landscape 16:9 SD"`, `"Auto HQ"`, `"Square HQ"`, `"Portrait 4:3 HQ"`, `"Portrait 16:9 HQ"`, `"Landscape 4:3 HQ"`, `"Landscape 16:9 HQ"`, `"Auto 4K"`, `"Square 4K"`, `"Portrait 4:3 4K"`, `"Portrait 16:9 4K"`, `"Landscape 4:3 4K"`, `"Landscape 16:9 4K"` |
| `bg_mode` | string | `"off"` | `"off"`, `"solid"`, `"transparent"` (+3 credits when not off) |
| `bg_color` | string | `"#ffffff"` | hex color, used with `bg_mode: "solid"` |
| `bg_shadow` | boolean | `true` | soft contact shadow on solid background (free) |
| `framing_enabled` | boolean | `false` | crop + re-frame with per-side padding (free) |
| `framing_pad_top` / `framing_pad_right` / `framing_pad_bottom` / `framing_pad_left` | number | `15` | 0–100, percent of the item's longest side; item is never scaled |
| `extension` | string | `"png"` | `"png"`, `"jpg"`, `"webp"` |
| `lossless_webp` | string | `"true"` | `"false"`, `"true"` (WebP only) |
| `dpi` | integer | `300` | 72–300 |
| `quality` | integer | `80` | 50–100 (JPEG only) |

SD sizes render about 1 Mpx, HQ about 4 Mpx, 4K about 16 Mpx (a 4K run takes 2 to 5 minutes). `"Auto SD"` / `"Auto HQ"` / `"Auto 4K"` match the input's aspect ratio.

**Recipe 1 — social/ad hero, matching input aspect, high res:**
```json
{"input_image_1": "https://example.com/ring-2400px.jpg", "image_size": "Auto HQ"}
```

**Recipe 2 — honest listing shot, natural stone preserved:**
```json
{"input_image_1": "https://example.com/emerald-pendant.jpg", "retouch_gemstones": false, "image_size": "Square HQ"}
```

**Recipe 3 — exact metal tone (or a new metal) via the metal pick:**
```json
{"input_image_1": "https://example.com/band.jpg", "metal_color": "#e8c39e", "metal_name": "Rose Gold", "image_size": "Auto HQ"}
```
The pick overrides the tone read from the photo, so the same two fields also change the metal. With several stones, add one line to `user_instructions` saying which pick goes where; a selected background color never needs mentioning.

**Recipe 4 — transparent cut-out asset for compositing:**
```json
{"input_image_1": "https://example.com/necklace.jpg", "bg_mode": "transparent", "extension": "png", "image_size": "Square HQ"}
```

**Recipe 5 — packshot on brand color with shadow and tight framing:**
```json
{"input_image_1": "https://example.com/ring.jpg", "bg_mode": "solid", "bg_color": "#f5f0e8", "bg_shadow": true, "framing_enabled": true, "framing_pad_top": 10, "framing_pad_right": 10, "framing_pad_bottom": 12, "framing_pad_left": 10, "image_size": "Square HQ"}
```

## Common failures -> cause -> fix

- **Jewelry details came back changed / "completely different piece"** -> the subject was too small in the frame, so unresolvable detail was reconstructed -> crop tight to the piece before hosting and pass the cropped URL; use the sharpest source available (≥2000px).
- **Metal or stone color is wrong** -> colored ambient light, colored background reflections, glare, or too few pixels on the piece -> reshoot/choose a neutrally lit photo on a plain background, crop closer, and set the tone explicitly in Metal & Gemstone Colors instead of relying on the photo.
- **Gemstones look too clean / lost their real character** -> the result is generated; `retouch_gemstones: true` (the default) cleans the stone surfaces and keeps inclusions -> re-run with `retouch_gemstones: false` to leave the stones exactly as photographed.
- **Background was replaced, but the listing needs the photo's own setting (a styled surface, a display, props)** -> by default the background is removed and the piece is placed on clean white -> resubmit with `"keep_background": true`; no instructions are needed.
- **Stone looks glassy or lost its cut** -> facets were not visible in the source (soft focus, glare across the table, underexposure, stone too small in frame) -> straight-on shot, diffused light, sharp focus, tighter crop. If the source is dark overall, brighten it before hosting or switch to **Jewelry Retoucher Rescue**.
- **Result looks fake, plastic, or over-processed** -> low-resolution or soft source gives the app too little real texture to enhance -> supply a sharper, larger photo (≥2000px, piece filling the frame, even diffused light). This one change fixes most cases.
- **Sparkle or extra "stones" appeared that aren't on the piece** -> dust, polishing compound, or debris in channels/prongs read as tiny stones -> physically clean the piece and reshoot; a higher-resolution source also disambiguates specks from stones. Never publish a result showing stones the item does not have.
- **Engraving, hallmark, or karat stamp altered** -> the marking was too small, soft, or angled to resolve, so it was rebuilt -> provide a sharp, straight-on, glare-free close-up of the marking, or frame it out of the shot. For markings that must survive exactly, **Jewelry Retoucher Precision** is the faithful option. Never use an image with an altered hallmark or karat mark commercially.
- **Scratches, tarnish, or dirt still visible** -> this app polishes good photos, it does not repair physical wear -> route to **Jewelry Retoucher Rescue**.
- **Output too saturated / too contrasty** -> that is this app's intended character -> for a natural, true-to-the-piece rendering use **Jewelry Retoucher Precision**.
- **Fine detail soft, or a larger file is needed** -> pick a 4K `image_size` (about 16 Mpx) with a sharp source photo; for a neutral, faithful rendering use **Jewelry Retoucher Precision**.
- **Result looks overdone after free-text instructions** -> general retouch directions in `user_instructions` duplicate what the app already does -> resend with `user_instructions` empty, or holding only the change you want or which colour pick goes where.
- **Transparent background came back flattened** -> JPEG cannot hold transparency -> use `bg_mode: "transparent"` with `extension: "png"` or `"webp"`.

## Cost notes

- **Base: 25 credits** per run; **regeneration: 9 credits**.
- Any HQ `image_size` value (`"Auto HQ"`, `"Square HQ"`, `"Portrait 4:3 HQ"`, `"Portrait 16:9 HQ"`, `"Landscape 4:3 HQ"`, `"Landscape 16:9 HQ"`): **+15 credits** (+9 on regeneration). SD sizes add nothing.
- Any 4K `image_size` value (`"Auto 4K"`, `"Square 4K"`, `"Portrait 4:3 4K"`, `"Portrait 16:9 4K"`, `"Landscape 4:3 4K"`, `"Landscape 16:9 4K"`): **+75 credits** (+60 on regeneration).
- `bg_mode` `"solid"` or `"transparent"`: **+3 credits** (+3 on regeneration). `bg_shadow` and framing controls are free.
- Each run returns one result and is charged once; to compare several results, submit several runs, each charged separately.
- Examples: SD run = 25; HQ run = 40; HQ + solid background = 43; HQ + transparent, 2 separate runs = 86; 4K run = 100.
- Use `estimate_run_cost` for the exact number before committing a run.
