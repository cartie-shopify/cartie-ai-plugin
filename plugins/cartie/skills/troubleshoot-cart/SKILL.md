---
name: troubleshoot-cart
description: Diagnose why a Cartie cart is not behaving as expected. Use when the merchant says the cart is not showing on their store, changes are not live, a widget is missing, a discount is not applying, numbers look wrong or empty, or a Cartie tool keeps refusing.
---

# Troubleshoot a Cartie cart

Work from what Cartie reports, not from guesses. Read-only tools are enough for a diagnosis.

## 1. Establish the facts

Start with `diagnose_storefront`. One call runs every setup check Cartie can make and returns a verdict, a one-sentence summary and a list of checks: Cartie's connection to the store, the plan, which cart is live, unpublished edits, whether Cartie's app embed is on in the live theme, whether shoppers saw the cart in the last day, testing mode, running A/B tests, scheduled cart changes, other gift or shipping protection apps in the theme, the store's own discounts that cancel Cartie's rewards, upsell products that cannot be shown, free shipping that no longer matches the store's rates, and missing Shopify permissions.

Each check has a status: `ok`, `problem`, `warning` or `unknown`. Report the problems first, each with its fix and its link. `unknown` means the check could not be read: say so, and do not guess what it would have found. The tool changes nothing.

For more detail:

- `get_connection_info`: which store this is, whether its subscription gives access, which permissions this connection has.
- `get_live_cart_status`: is any cart live, which one and which version, does it have unpublished edits, is testing mode on.
- `get_cart` on the live cart: the widgets shoppers should be seeing, in order.
- `get_performance_report` with `days: 7`: are cart sessions being recorded at all.

## 2. Match the symptom

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| "My changes are not on the store" | Edits were saved to a draft, or the live cart has unpublished edits | `publish_cart` the cart they edited, after previewing and confirming |
| "The cart does not appear at all" | No cart was ever published, Cartie's app embed is switched off in the theme, or the plan lapsed and the cart was taken off the storefront | `diagnose_storefront` says which. If nothing is live, publish a cart. If the embed is off, the merchant turns on "Cartie" under App embeds in their Shopify theme editor. That cannot be done from chat. |
| "A widget is missing" | It is on a draft but not the live cart; or Cartie left it out at publish (for example a discount code that does not exist on the store) | Compare `get_cart` for the draft and the live cart. Publishing again reports such warnings. |
| "Discounts or free gifts are not applying" | Testing mode is on, which removes store-wide offers on purpose; or one of the store's own discounts does not combine with Cartie's | `diagnose_storefront` shows both. `set_testing_mode` with `enabled: false` restores the offers once the merchant confirms the preview. A clashing discount is changed in Shopify, as the check's detail says. |
| "The numbers are empty or look low" | The cart went live recently, the period is too short, or traffic is low | Report the session count and say the data is too thin to judge. Try `days: 30`. |
| "The test has no winner" | A readiness gate is not met yet | `get_experiment` and name the missing gate (see run-an-ab-test) |

### Expected behaviour that looks like a fault

These are by design. Explain them; do not report them as bugs or send them as feedback.

- **Order counts differ between tools.** `get_performance_report` and `get_store_context` count only Cartie-attributed orders at merchandise value (after discounts, without shipping and tax). `get_order_totals` counts every order at its charged total. Each result says its `basis`.
- **An experiment's daily series is empty although it has visitors.** The totals cover the whole test; the series covers only the last `days`. The result's `note` says so. Ask again with a larger `days`.
- **`preview_cart` draws a free-gift step as locked.** The preview cart holds no gift lines, so the step cannot show as unlocked there. The result's `notes` says so. On the storefront the gift is added and the step unlocks. A gift step with no product picked is a real misconfiguration: it appears in `warnings`.
- **`refresh_upsell_rules` made no catalogue suggestions.** `catalogOutcomeDetail` says why. Most outcomes (too few products, already suggested today, nothing worth suggesting) are expected. Only `failed` is a fault on Cartie's side.

## 3. When a tool refuses

- `insufficient_scope`: this connection was not given that permission. Name it; the merchant reconnects Cartie and ticks it.
- `no_access`: the store's Cartie subscription is not active. Reading still works; changes do not. Billing is handled in the Cartie admin.
- `quota_exceeded`: this month's AI runs are used up. `create_cart_from_spec` and `update_cart_from_spec` need none.
- `invalid_spec`: the message lists what failed; `describe_cart_spec_schema` has the format.
- `rate_limited`: wait a minute, then continue.

## 4. Hand over what you cannot fix

Theme settings, billing, custom code, uploads and anything about a shopper's individual order are outside these tools. Say so plainly, and point to the Cartie admin or to Cartie support (reachable from the Cartie admin) with a summary of what you found.
