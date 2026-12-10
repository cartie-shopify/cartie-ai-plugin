---
name: improve-upsells
description: Improve the product recommendations in a Cartie cart. Use when the merchant asks about upsells, cross-sells, "customers also bought", recommending products in the cart, raising average order value with add-ons, or Cartie's learned upsell triggers.
---

# Improve upsells in the cart

The upsell widget recommends products inside the cart. It can show Shopify's related products, a fixed list the merchant picked, or **triggers**: "when product X is in the cart, recommend Y". Triggers convert best because they answer what the shopper just added.

## Look first

1. `get_live_cart_status`, then `get_cart` on the live cart: is there an upsell widget, where is it, what is its source, how many triggers does it have.
2. `get_widget_performance` with `days: 30`: how often the upsell widget is seen and how often a recommended product is added.
3. `get_upsell_rules`: the triggers Cartie has learned from the store's own orders (each with how often the pair was bought together), the manual triggers, when the rules were last refreshed, and whether learning is switched on. When `source` is `catalog` the store has too few orders to learn from yet: the pairs are AI suggestions from its catalogue, with no order numbers behind them. Say so, and do not present them as what customers bought.
4. `get_store_context`: best sellers, price range and average order value, to judge whether recommendations sit at a sensible price.
5. If the connection has "See order totals": `get_order_totals` with `days: 60` lists the 10 products sold most by quantity, the average order value and how order values spread. Products that sell often and cost little are good add-ons.
6. If the connection has "See your discounts": `list_discounts` shows Buy X Get Y and product discounts already running. Recommending a product a live discount already rewards can stack offers the merchant did not plan.

## Choose the improvement

- **No upsell widget on the live cart.** Add one with `get_cart_spec` then `update_cart_from_spec` (place it below the product list), preview, and publish with the merchant's yes.
- **Learned triggers are off.** Recommend turning on "Learn triggers from your orders" in the upsell widget's settings in the Cartie builder. This is the merchant's choice to make there, because it lets Cartie read which products are bought together in their orders (product ids and quantities only, never customers). Every Monday Cartie then refreshes the triggers by itself, from the last 30 days of orders.
- **Learned triggers are on but stale or empty.** `refresh_upsell_rules` re-learns them now. It previews first, uses none of the store's AI runs, and can be used once a day. With few recent orders there is nothing to learn yet; Cartie then suggests pairs from the catalogue instead, until the orders are there. Say so. When it made no catalogue suggestions, read `catalogOutcomeDetail` to the merchant: most reasons are expected, and only `failed` is a fault.
- **A learned pair looks wrong** (for example it recommends a product the merchant is retiring). The merchant can hide that pair in the widget's settings; hidden pairs stay hidden across refreshes.
- **The merchant knows a pairing Cartie has not learned.** Add a manual trigger in the upsell widget (via the cart spec, using product handles). Manual triggers always come first.
- **Recommendations are too expensive or too cheap.** As a rule of thumb an add-on priced at 20 to 50 percent of the average order value is added most often. Suggest products from the catalogue in that range, using the average from `get_order_totals` when you have it.

## Measure

Triggers only matter if they raise order value. After a change, offer a cart test of the new cart against the old one (run-an-ab-test skill), or revisit `get_widget_performance` and average order value in `get_performance_report` after two weeks.
