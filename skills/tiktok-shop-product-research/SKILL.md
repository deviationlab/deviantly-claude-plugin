---
name: tiktok-shop-product-research
description: Research what to sell on TikTok Shop, Shopify, Print-on-Demand or dropshipping with live Deviantly data. Use when the user asks what products are trending or going viral, what to sell next, for winning products, for low-competition product ideas, or about TikTok Shop best sellers, breakout spikes, viral videos or affiliate creators.
---

1. Call `search` to find the endpoint for the question (`search` is free).
2. Call `execute` once, combining every query needed in a single function (one call = one daily lookup, up to 8 `deviantly.request()` calls per `execute`).
3. To show products, call `deviantly_render_ideas_widget` with the `idea_ids` from step 2. Do not call more than one widget per reply.
4. Answer in 3-5 sentences: the best pick and why (growth, saturation, buy intent), one risk, and one next question the user can ask.
5. If the result says the daily limit was reached, tell the user plainly and link https://deviantly.ai/pricing. Do not retry.
