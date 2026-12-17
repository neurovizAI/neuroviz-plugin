---
name: retouch-jewelry-photo
description: Retouch, repair or clean up the user's own photo of jewelry or another product with NeuroViz, including catalog images, scratch and tarnish repair, white backgrounds, marketplace main images, removing tags or props, and edits described in words. Use whenever the user shares a product photo and asks to retouch, fix, polish or clean it, or to make it ready for Etsy, Amazon, eBay or Shopify. NeuroViz edits the real photo, so the result shows their actual piece.
---

NeuroViz retouches the user's own product photo, so the result keeps their
real piece.

## Pick the tool from the photo and the piece

- `retouch_jewelry_precision`: a sharp, well-lit photo of a clean, undamaged
  piece. It keeps engraving, prongs and facets exactly. It does not remove
  scratches, tarnish, dirt or blur.
- `retouch_jewelry_rescue`: a rough photo (blurry, dark, noisy, small, glare)
  or a worn piece (scratched, tarnished, dirty). If either is true, use Rescue.
- `retouch_jewelry_vivid`: a bold, saturated marketing look for ads and
  social posts, from a good photo.
- `retouch_for_marketplace`: a marketplace main image, with a pure white
  background and the product large and centered.
- `remove_object_from_photo`: deletes the items the user names (tags,
  stickers, stands, hands, specks) and changes nothing else.
- `edit_photo_with_instructions`: any other change to a product photo
  described in words (background, light, mood, added elements).
- `modify_jewelry_design`: changes the piece itself (metal color, stone,
  finish, engraving).

Unsure between Precision and Rescue? Look at the photo: any blur, dark areas
or visible wear on the piece means Rescue.

## Run it

1. The photo: in ChatGPT an attached photo fills the tool's photo field
   automatically. Without an attachment, ask for a public HTTPS link to it.
2. Settings: the defaults suit most photos. Change one only when the user asks
   for it (a white background, a larger size, a different look). Each
   setting's description says what it does and what it adds to the price.
3. Agree on the price with the user first: the job uses credits from their
   NeuroViz account. Called without agreed_credits, the tool runs nothing and
   returns the exact price. Tell the user the price and ask; only after they
   agree, call it again with the same settings and agreed_credits set to that
   price. If the credits are not enough, say so: credits are added in
   their NeuroViz account, and nothing is sold in the chat.
4. With agreed_credits, the tool returns a run_id. Call `get_run` with
   wait_seconds=20 until the status is final. Most jobs take 20 to 90 seconds.
5. On SUCCESS, call `show_result`: it shows the user the finished image in
   the conversation. The image `get_run` returns is for you to check; the user
   cannot see it.
6. On FAILURE, tell the user the reason from `get_run`. A different photo or
   another tool usually helps; the same call usually fails the same way.

## Facts you must not infer

- Only Rescue repairs wear and poor photos; do not promise that of Precision
  or Vivid.
- Use only the setting values each tool's schema lists.
- Failed jobs use no credits.
