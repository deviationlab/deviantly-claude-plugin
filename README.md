# Deviantly for Claude

<img src=".claude-plugin/icon.png" width="84" alt="Deviantly logo">

**Discover rising e-commerce, Print-on-Demand, and dropshipping products before the market gets crowded.**

Ask in plain language. Deviantly brings multi-channel e-commerce, Print-on-Demand (POD), and dropshipping market intelligence—product demand velocity, niche saturation, buyer intent signals, and category opportunities—directly into Claude with interactive visual widgets.

[Website](https://deviantly.ai) · [Open the app](https://app.deviantly.ai) · [Plans](https://deviantly.ai/pricing) · [Docs](https://mcp.deviantly.ai/docs) · [Support](https://deviantly.ai/claude/support) · [Privacy](https://deviantly.ai/privacy)

## What you can do

| Skill | Use it to | Try asking |
| --- | --- | --- |
| `ecommerce-product-research` | Discover rising products, demand spikes, and winning product angles | *"What e-commerce products are trending right now?"* |
| `pod-winner-research` | Find emerging Print-on-Demand designs and low-competition niches | *"What POD hoodie designs are trending with low saturation?"* |
| `dropship-saturation-audit` | Audit niche saturation (`Emerging`, `Rising`, `Peaking`, `Saturated`) and compare 2–3 products | *"Is the LED face mask niche still rising or already saturated?"* |

### Example prompts

- What Print-on-Demand designs are trending this week?
- Find low-competition dropshipping products with rising demand in home & kitchen.
- Is the LED face mask niche still rising or already saturated?
- Compare portable blender vs posture corrector vs sunset lamp and tell me which one to sell.
- Show the top-performing product angles and buyer intent signals for this niche.

## Who it is for

E-commerce sellers, dropshippers, print-on-demand brands, agencies, and product researchers.

## Get started

You need a [Deviantly account](https://app.deviantly.ai) (free accounts include 5 data lookups per day, resetting at 00:00 UTC; see [Plans](https://deviantly.ai/pricing) for higher limits). No API key is needed—authentication uses OAuth.

### Claude.ai & Cowork

1. Install **Deviantly** from the Claude Marketplace (or **Plugins** → **Add**).
2. Open the plugin's **Connectors** tab, connect **Deviantly**, and sign in with your Deviantly account.
3. Start a chat and ask any product or niche research question.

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

- Product and market data focuses on US e-commerce trends.
- Sales, revenue, and saturation numbers are estimates; no score guarantees sales.
- `search` and `docs` calls are free; `execute` queries count toward your daily lookup limit.

## Data and privacy

- **Zero local code execution**: This plugin contains only Markdown skills and JSON configuration—no binaries, shell scripts, or hardcoded API keys.
- **Hosted MCP server**: Connects to `https://mcp.deviantly.ai/mcp` via OAuth 2.1. It reads aggregated trend, product, and niche analytics available to your Deviantly account and sends your research queries to that server.
- **Read-only research**: Research tools only read data; the only write action is an optional user-initiated feedback report. The plugin stores nothing itself and does not access your Claude files, email, or other accounts.
- [Privacy Policy](https://deviantly.ai/privacy) · [Support](https://deviantly.ai/claude/support)

## License

MIT License — see [LICENSE](LICENSE).
