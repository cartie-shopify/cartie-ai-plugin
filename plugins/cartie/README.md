# Cartie

Build, publish, test and report on your Shopify cart from chat.

[Cartie](https://cartie.io) is the cart for Shopify stores: free shipping bars, upsells, rewards, countdowns and more, with A/B testing and revenue analytics built in. This plugin connects your AI assistant to your Cartie store and teaches it how to do the work a merchant does in the Cartie admin.

## What you can ask for

- "How did my cart perform last week, and what should I do next?"
- "Build me a cart that raises average order value, using my brand colours."
- "Start from the beauty template and add a free shipping bar at 75."
- "Publish the Summer cart." (you see a preview and confirm first)
- "Test my live cart against the new design, 50/50."
- "Which products should I recommend when someone adds the starter kit?"
- "Why isn't my new cart showing on the store?"

## What is inside

| Piece | What it does |
| --- | --- |
| Cartie connector | A remote MCP server at `https://cartie.io/mcp`. You sign in with your store and choose what the assistant may do. |
| `get-started` | Orients the assistant on your store and what it can do. |
| `build-a-cart` | Designing, previewing and publishing a cart. |
| `run-an-ab-test` | Setting up, reading and concluding A/B tests. |
| `weekly-performance-report` | A short performance report with next steps; can be made a weekly routine. |
| `improve-upsells` | Better product recommendations, including triggers learned from your orders. |
| `troubleshoot-cart` | Diagnosing a cart that is not behaving as expected. |
| `cartie-safety-rules` | The ground rules the assistant follows on your store. |

## Your store, your rules

- **You choose the permissions.** Reading is separate from editing drafts, publishing, running tests, changing settings and managing templates. Nothing is granted that you did not tick.
- **You can disconnect at any time** in Cartie Settings, on the Developer tab, under Connected AI apps, where you also see everything the assistant did.
- **Nothing goes live by surprise.** Publishing, deleting, switching testing mode, and starting or ending a test show a preview and wait for your yes.
- **No shopper data.** The assistant sees cart designs, aggregate cart analytics and, if you allow it, your discounts and order totals for your store. It never sees shoppers, customers or individual orders.
- **Out of reach on purpose.** Billing, deleting store data, API keys, custom code and discount-code creation are not available from chat. Uploading images needs its own permission, which is off until you tick it.
- **Feedback to Cartie.** The assistant can send Cartie's team a short note about Cartie when something is missing or goes wrong. It tells you first and shows you what it sends.

Read more: [Cartie for AI assistants](https://cartie.io/docs/ai-agents) · [Privacy policy](https://cartie.io/privacy-policy) · [Terms](https://cartie.io/terms-of-service) · [Support](https://cartie.io/support)

## Requirements

A Shopify store with Cartie installed. Changes need an active Cartie subscription; reading works without one.

## Install

**Claude Code**

```bash
claude plugin marketplace add cartie-shopify/cartie-ai-plugin
```

```bash
claude plugin install cartie@cartie
```

**Claude (claude.ai, desktop, mobile)**: add Cartie from the connectors directory, or add a custom connector with the URL `https://cartie.io/mcp`.

**ChatGPT and Codex**: install Cartie from the plugin directory. To use only the connector in Codex:

```bash
codex mcp add cartie --url https://cartie.io/mcp
```

```bash
codex mcp login cartie
```

The first time the assistant uses Cartie you are sent to Cartie to sign in with your store and choose permissions.

## Licence

This plugin is published under the Cartie Plugin License (see `LICENSE`). You may install and use it, unchanged, with your Cartie account. It is not open source: copying, changing or redistributing it, or using it to build another product, needs written permission from Cartie.
