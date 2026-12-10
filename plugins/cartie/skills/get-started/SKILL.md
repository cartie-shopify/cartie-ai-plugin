---
name: get-started
description: First steps with Cartie in chat. Use right after Cartie is connected, when the merchant asks what Cartie can do here, or when it is unclear which Cartie task they want.
---

# Getting started with Cartie

Cartie is the cart on a Shopify store: the drawer or cart page with free shipping bars, upsells, rewards and more. Through this connection you can read how the cart performs, build and publish carts, run A/B tests and adjust a few settings, within the permissions the merchant granted.

## Orient yourself

1. `get_connection_info`: the store, its plan, the permissions granted, and how many AI runs are left this month.
2. `get_live_cart_status`: whether a cart is live, and its state.

Then tell the merchant in two or three sentences what you can see and offer the things you can do for them:

- **"How is my cart doing?"** A performance report with this week's suggestions (weekly-performance-report).
- **"Build or change my cart."** From a description, a template, or Cartie's AI designer; previewed before anything goes live (build-a-cart).
- **"Test an idea."** An A/B test of a widget setting or a whole cart (run-an-ab-test).
- **"Sell more per order."** Better product recommendations in the cart (improve-upsells).
- **"Something looks wrong."** A diagnosis from what Cartie reports (troubleshoot-cart).

## If a permission is missing

The merchant chose what this connection may do when they connected. Reading is always separate from changing. If a task needs a permission that was not granted, name it in plain words ("Edit draft carts", "Publish carts", "Run A/B tests", "Change settings", "Manage your templates") and explain that reconnecting Cartie and ticking it grants it. They can see and remove this connection in Cartie under Settings, Connected AI apps.

## Always

Follow cartie-safety-rules: preview before publishing, confirm before anything that cannot be undone, say when an action spends an AI run, and never invent discount codes, products or numbers.
