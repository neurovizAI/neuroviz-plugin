# NeuroViz

Professional jewelry and product photos from the photos you already have. Share a link to a photo of your piece, say what you need, and Claude runs the right NeuroViz tool on your actual photo: a clean retouch for your listing, your piece worn on a model, or a short product video. NeuroViz starts from your real photo and never draws a new piece from a text prompt, so the result shows the product you sell.

## What you can ask for

- **Retouching.** Clean up dust and glare, fix the light and get a clean background for Etsy, Amazon, Shopify or your own store. Precision keeps a sharp photo of a clean piece exactly as it is, Rescue repairs worn pieces and rough phone photos, and Vivid gives a richer look for ads and social posts.
- **Virtual try-on.** See a ring on a hand, or earrings, a necklace, a bracelet or a watch on a model.
- **Product videos.** A short turning clip for a product page, or a scene with camera moves for Reels and ads.

## Try it

Paste a link to your photo with the request:

- "Retouch this ring photo so it's ready for my Etsy listing."
- "This is a quick phone photo of my pendant. Clean it up and fix the light."
- "Show this ring on a woman's hand."
- "Make a short video of this bangle turning, for my product page."
- "How many NeuroViz credits do I have left?"

## How it works

The plugin runs no code on your computer. It has two parts:

- **The NeuroViz connector** at `https://app.neuroviz.ai/mcp`. You sign in once with your NeuroViz account through OAuth, so there are no keys or passwords in this plugin.
- **Three skills**: `retouch-jewelry-photo`, `virtual-try-on` and `product-video`. They tell Claude when NeuroViz fits and how to pick the right tool for your photo.

For each job, Claude sends NeuroViz the link to your photo, your instructions and the settings it chose. NeuroViz sends back the job's status, the finished image or video, and your credit balance. The plugin talks to app.neuroviz.ai only, and finished images and videos load from NeuroViz's own storage.

Photos go in as a link to the image file itself, such as a JPEG, PNG or WebP on your website or in cloud storage. A photo attached to your message doesn't reach NeuroViz from Claude yet.

## Install

In Claude Code, one line installs it (Claude Code 2.1.275 or later):

```
/plugin install neuroviz --marketplace neurovizAI/neuroviz-plugin
```

On Claude Code 2.1.76 to 2.1.274, run `/plugin marketplace add neurovizAI/neuroviz-plugin` and then `/plugin install neuroviz@neuroviz-plugins`. Then type `/mcp`, pick **neuroviz**, choose **Authenticate** and approve in your browser. Steps for Claude on the web and the desktop app are in the [repository README](https://github.com/neurovizAI/neuroviz-plugin#install).

## Your account

You need a NeuroViz account, which you can make at [app.neuroviz.ai](https://app.neuroviz.ai). Each job uses credits from that account, and Claude checks with you before it starts one. If you want the cost first, say so: "tell me the cost before you run anything." Every result is also saved in your NeuroViz gallery.

## Privacy

Your photos and results stay private to your NeuroViz account, and we never use them to train AI models. Read our [privacy policy](https://neuroviz.ai/privacy-policy/).

## Support

Write to support@neuroviz.ai or visit [neuroviz.ai/help](https://neuroviz.ai/help/).

## License

MIT, see [LICENSE](LICENSE). The NeuroViz name and logo are trademarks of NeuroViz Corp. and aren't covered by the license.
