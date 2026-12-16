---
name: pod-winner-research
description: Find winning print on demand (POD, Print-on-Demand) designs and niches. Use when the user sells POD t-shirts, hoodies, mugs, tumblers, posters or signs and asks which designs are trending, what to print, which niches are emerging, or which POD ideas have low competition before a holiday or season.
---

1. Call `search` (free), then one `execute` call on the POD trending-ideas endpoint (`/v1/pod-dropship/trending-ideas` with `mode: "pod"`), filtered by the product type (`carrier`) and season/query the user named.
2. Prefer ideas in the `emerging` or `rising` stage with low creator saturation (`saturation_pct < 35%`) and high buy intent (`buy_intent_pct`).
3. Show picks with `deviantly_render_ideas_widget`. For a single design the user wants to validate, use `deviantly_render_detail_widget` instead. Do not call more than one widget per reply.
4. Never suggest copying trademarked or copyrighted designs; suggest an original angle on the trend.
5. If the result says the daily limit was reached, tell the user plainly and suggest upgrading their Deviantly plan. Do not retry.
