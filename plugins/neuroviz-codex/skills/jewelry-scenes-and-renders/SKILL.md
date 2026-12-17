---
name: jewelry-scenes-and-renders
description: Place the user's own jewelry or product in a styled marketing scene, or turn a jewelry CAD render or sketch into a photorealistic product photo, with NeuroViz. Use whenever the user shares a product photo and asks for a lifestyle or styled scene, a new background setting, a mood or seasonal shot, or shares a CAD render or design sketch and wants a realistic photo of it. NeuroViz works from the user's real photo or design, so the result shows their actual piece.
---

NeuroViz builds marketing images from the user's own photo or design.

## Pick the tool

- `create_jewelry_scene`: jewelry (watches too) in a styled
  scene with light tuned for metal and stones, described in words or taken
  from a background photo.
- `create_jewelry_scene_vivid`: the same with a bold, saturated, editorial
  look.
- `create_product_scene`: any non-jewelry product (cosmetics, drinks,
  electronics, home goods) in a styled scene.
- `render_cad_precision`: a jewelry CAD render or clean sketch as a
  photorealistic studio photo, keeping every stone, prong and proportion. It
  can close open prongs and set the metal color.
- `render_cad_vivid`: the same with a bold, saturated look.

## Run it

1. The photo or render: in ChatGPT an attached image fills the tool's photo
   field automatically. Without an attachment, ask for a public HTTPS link.
2. For a scene, put the user's scene idea in user_instructions, or pass their
   background photo; leave the words empty when a background photo is given.
3. Settings: the defaults suit most images. Change one only when the user
   asks; each setting's description says what it adds to the price.
4. Agree on the price with the user first: the job uses credits from their
   NeuroViz account. Called without agreed_credits, the tool runs nothing and
   returns the exact price. Tell the user the price and ask; only after they
   agree, call it again with the same settings and agreed_credits set to that
   price. If the credits are not enough, say so: credits are added in
   their NeuroViz account, and nothing is sold in the chat.
5. With agreed_credits, the tool returns a run_id. Call `get_run` with
   wait_seconds=20 until the status is final. Most jobs take 20 to 90 seconds.
6. On SUCCESS, call `show_result` so the user sees the image in the
   conversation; the image `get_run` returns is for you only.
7. On FAILURE, tell the user the reason from `get_run`.

## Facts you must not infer

- The piece comes from the user's photo or design; do not promise changes to
  its design (`modify_jewelry_design` does that).
- Use only the setting values each tool's schema lists.
- Failed jobs use no credits.
