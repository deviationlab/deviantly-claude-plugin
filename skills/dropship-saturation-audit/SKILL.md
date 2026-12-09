---
name: dropship-saturation-audit
description: Check whether an e-commerce, dropshipping, or POD product or niche is still worth entering. Use when the user asks if a product is saturated, too late, still rising or peaking, wants to compare 2-3 products, or asks what buyers are saying in product feedback and comments.
---

1. Call `search` (free), then one `execute` call for the product's lifecycle state, saturation, sales trend, and buyer intent signals.
2. Give a clear verdict: Emerging, Rising, Peaking, or Saturated, with the numbers behind it.
3. For one product use `deviantly_render_detail_widget`; to compare 2-3 products use `deviantly_render_radar_widget`. Do not call more than one widget per reply.
4. Before explaining how a metric is calculated, call `docs`.
5. If the result says the daily limit was reached, tell the user plainly and link https://deviantly.ai/pricing. Do not retry.
