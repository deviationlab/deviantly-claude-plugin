---
name: ecommerce-product-research
description: Research what to sell online with live Deviantly data across Shopify, print on demand (POD), dropshipping and TikTok Shop. Use when the user asks what to sell, what products are trending or going viral, for winning or viral products, low-competition product ideas, breakout demand spikes, or which creators, affiliates and videos are driving a product.
---

1. Call `search` to find the endpoint for the question (`search` is free).
2. Call `execute` once, combining every query needed in a single function (one call = one daily lookup, up to 8 `deviantly.request()` calls per `execute`).
3. To show products, call `deviantly_render_ideas_widget` with the `idea_ids` from step 2. Do not call more than one widget per reply.
4. Answer in 3-5 sentences: the best pick and why (growth, saturation, buy intent), one risk, and one next question the user can ask.
5. If the result says the daily limit was reached, tell the user plainly and suggest upgrading their Deviantly plan. Do not retry.
