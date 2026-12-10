---
name: build-a-cart
description: Design, build and publish a Cartie cart for a Shopify store. Use when the merchant asks to create a new cart, redesign their cart, add or change cart widgets (free shipping bar, upsells, rewards, countdown, trust badges), start from a template, or put a cart live.
---

# Build a cart with Cartie

A Cartie cart is a shell (colours, fonts, header, footer) plus an ordered list of widgets around the product list. You describe it as a **cart spec**; Cartie validates the spec against the store's real catalogue and capabilities and builds the cart. Nothing reaches shoppers until the cart is published.

## 1. Understand the store first

1. `get_connection_info`: which store, which permissions, AI runs left. Building needs "Edit draft carts"; publishing needs "Publish carts".
2. `get_store_context`: currency, brand and theme colours, best sellers with handles and prices, collections, 30-day cart metrics, and which capabilities exist (video, audio, shipping protection).
3. `list_carts` and `get_live_cart_status`: what is live now, and which drafts exist.
4. If the connection has "See order totals": `get_order_totals` with `days: 30` gives the real average order value, how order values spread, the products sold most and how often orders use a discount. Use it to set thresholds and pick featured products.
5. If the connection has "See your discounts": `list_discounts` shows the discounts already running, so the cart does not promise a second free-shipping offer or clash with a sale the merchant already has.

Ask the merchant what the cart should achieve if they have not said (raise order value, convert more carts, clear stock, launch a sale) and any hard requirements (a threshold, a code they already created, products to feature).

## 2. Choose how to build

| Path | When | Cost |
| --- | --- | --- |
| **Write the spec yourself** with `create_cart_from_spec` | You know what the cart should contain. The default. | No AI runs |
| **Start from a template** with `list_templates`, `get_template`, `create_cart_from_template` | The merchant likes a ready design, or wants a quick start to adapt | No AI runs |
| **Let Cartie's AI design it** with `generate_cart_with_ai` | The merchant wants Cartie's own designer to propose a layout from a brief | One AI run |

For the spec path, call `describe_cart_spec_schema` once and follow it exactly: it lists the widget types, their fields and what this store can support. Rules that make a spec pass first time:

- Always include the product list and a checkout button; put the checkout button in the footer.
- Use product **handles** from `get_store_context`, never titles or ids.
- A free-shipping threshold or reward checkpoint should sit a little above the store's average order value, in the store's currency. `get_order_totals` gives the average and the spread; a threshold just above the bucket most orders fall in works well.
- Only use a discount code the merchant gave you, and pass their sentence in `merchantRequest`. `list_discounts` shows which codes exist; ask the merchant which one to use rather than picking one.
- Leave out video, audio and shipping protection unless the capabilities say the store has them.
- Prefer the built-in widgets. Add a `code_block` (your own HTML and CSS) only for a layout no built-in widget can express, such as a comparison table or a "how it works" strip, at most two per cart. Follow the `codeBlock` format from `describe_cart_spec_schema`: plain HTML and CSS, no scripts, no event handlers, no external stylesheets or fonts, https images only. It must fit the slide-out drawer and the /cart page, so keep widths fluid, and use the cart's own colour variables (their names begin with cartie-) so it matches the cart. A block that breaks the rules is dropped and listed in `repairs`.

The result lists `repairs`: what Cartie changed or dropped and why. Read them and tell the merchant in plain words.

## 3. Review before anyone sees it

- `preview_cart` returns an image of the cart. Show it or describe it. Pass on its `warnings` (real misconfiguration). Its `notes` describe what the preview draws differently on purpose, such as a free-gift step shown as locked; that is not a fault.
- To change a draft: `get_cart_spec`, edit the spec, `update_cart_from_spec`. Widgets you keep stay as they are; widgets the spec cannot express (for example a video banner the merchant placed by hand) are preserved. Or use `refine_cart_with_ai` with a one-line instruction (one AI run).
- `rename_cart` and `duplicate_cart` help keep versions apart.
- If the merchant wants an image banner and you can make images, make one, show it to the merchant, and with their yes add it to their media library with `upload_media` (needs "Upload media"). Use the URL it returns in the banner widget. PNG, JPEG, WebP or GIF; send it as base64 up to 700 KB, or give a public https URL up to 5 MB.

## 4. Publish, with the merchant's yes

1. Call `publish_cart` with the cart id and no token. It returns a preview: what it replaces, whether it contains custom code (a code block counts), whether testing mode is on.
2. Tell the merchant exactly that, and ask.
3. On a yes, call `publish_cart` again with the `confirmationToken`. Report the new version and any warnings (for example a widget left out because its discount code does not exist on the store).

If the merchant wants to try it without real discounts first, `set_testing_mode` switches store-wide offers off (and back on) for the live cart. It previews the change first and needs the merchant's yes, like publishing.

## 5. Suggest the next step

After publishing, offer an A/B test against the previous cart (see the run-an-ab-test skill) or a check on results in a week (weekly-performance-report).
