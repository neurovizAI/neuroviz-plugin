---
name: product-video
description: Turn the user's own jewelry or product photo into a short product video with NeuroViz, such as a spin or zoom showcase for a listing, a transition between two photos, a front-to-back turn, or a clip with sound for Reels, TikTok or ads. Use whenever the user shares a product photo and asks for a video, clip, reel, animation, "make it move", "spin" or "showcase". NeuroViz animates the real photo, so the video shows their actual piece.
---

NeuroViz video tools animate the user's own product photo into a short MP4.

## Pick the tool

- `make_product_video`: one photo, camera motion (a spin, a zoom, or a still
  camera with moving light). The lowest-cost video.
- `make_product_video_pro`: one or two photos of the same product: animate
  one, move to a last frame, or turn the piece front to back
  (back_side_image), with optional sound.
- `make_product_video_ultra`: up to 4K, with the PRO options.

Start with `make_product_video` unless the user wants two photos, a
front-to-back turn, sound or a 4K video.

## Run it

1. The photo: in ChatGPT an attached photo fills the tool's first_frame field
   automatically. Without an attachment, ask for a public HTTPS link.
2. Settings: movement picks the camera motion; resolution and video_duration
   set the size and length, and both change the price (each setting's
   description lists it). Accounts that never bought credits make 720p,
   5-second videos with `make_product_video` only.
3. Agree on the price with the user first: the job uses credits from their
   NeuroViz account. Called without agreed_credits, the tool runs nothing and
   returns the exact price. Tell the user the price and ask; only after they
   agree, call it again with the same settings and agreed_credits set to that
   price. If the credits are not enough, say so: credits are added in
   their NeuroViz account, and nothing is sold in the chat.
4. With agreed_credits, the tool returns a run_id. Videos take a few
   minutes: call `get_run` with wait_seconds=20 until the status is final.
5. On SUCCESS, call `show_result`: it tells the user the video is ready, with
   a button that opens their NeuroViz gallery to play and download it.
6. On FAILURE, tell the user the reason from `get_run`.

## Facts you must not infer

- The video shows the product from the photo; it does not invent other angles
  unless a back_side_image or last_frame is given.
- Failed jobs use no credits.
