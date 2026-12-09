# Deviantly for Claude

<img src=".claude-plugin/icon.png" width="84" alt="Deviantly logo">

**Find trending ecommerce products before the market gets crowded.**

Deviantly brings live product demand, short-form video and creator signals into Claude for Shopify sellers, Print-on-Demand sellers, dropshippers and affiliates, across Shopify, POD, dropshipping and TikTok Shop.

[Website](https://deviantly.ai) · [Open the app](https://app.deviantly.ai) · [Plans](https://deviantly.ai/pricing) · [Docs](https://mcp.deviantly.ai/docs) · [Support](https://deviantly.ai/claude/support) · [Privacy](https://deviantly.ai/privacy)

## What you can do

| Skill | Use it to | Try asking |
| --- | --- | --- |
| `ecommerce-product-research` | Discover trending products, breakout demand spikes, and winning hooks and creators | *"What ecommerce products are trending right now?"* |
| `pod-winner-research` | Find emerging Print-on-Demand designs and low-competition niches | *"What Print-on-Demand designs are trending this week?"* |
| `dropship-saturation-audit` | Audit niche saturation (`Emerging`, `Rising`, `Peaking`, `Saturated`) and compare 2–3 products | *"Is the LED face mask niche still rising or already saturated?"* |

### Example prompts

- What Print-on-Demand designs are trending this week?
- Find low-competition dropshipping products with rising demand in home & kitchen.
- Is the LED face mask niche still rising or already saturated?
- Compare these 3 products and tell me which one to sell.
- Show the top creators and viral videos driving this product.

## Who it is for

Shopify sellers, Print-on-Demand sellers, dropshippers, ecommerce brands, agencies, and affiliate creators.

## Get started

Add the plugin, then connect Deviantly from the plugin's Connectors tab and sign in with your Deviantly account (OAuth). Free accounts include 5 data lookups per day, reset at 00:00 UTC; see https://deviantly.ai/pricing for higher limits.

### Claude Code

Install from the marketplace:

```bash
/plugin install deviantly --marketplace deviationlab/deviantly-claude-plugin
```

Or test locally from a cloned repo:

```bash
claude --plugin-dir ./deviantly-claude-plugin
```

Then run `/mcp` inside Claude Code, select **deviantly**, and complete OAuth sign-in in your browser.

## Good to know

- Product and market data focuses on US ecommerce trends across Shopify, POD, dropshipping, and TikTok Shop.
- Sales, revenue, and saturation numbers are estimates; no score guarantees sales.
- `search` and `docs` calls are free; `execute` queries count toward your daily lookup limit.

## Data and privacy

- **Zero local code execution**: This plugin contains only Markdown skills and JSON configuration—no binaries, shell scripts, or hardcoded API keys.
- **Hosted MCP server**: The plugin connects to the Deviantly MCP server at `https://mcp.deviantly.ai/mcp`. It reads trend, product, video and creator data available to your Deviantly account and sends your research questions to that server.
- **Read-only research**: Research tools are read-only; the only write action is an optional feedback report. The plugin stores nothing itself and does not access your Claude files, email or other accounts.
- Docs: https://mcp.deviantly.ai/docs · Support: https://deviantly.ai/claude/support · Privacy: https://deviantly.ai/privacy

## License

MIT License — see [LICENSE](LICENSE).
