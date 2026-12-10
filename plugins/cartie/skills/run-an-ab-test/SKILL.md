---
name: run-an-ab-test
description: Set up, start, read and conclude an A/B test on a Cartie cart. Use when the merchant wants to test a change (a widget setting, a whole cart design, an idea for the cart), asks how a running test is doing, or asks whether a test has a winner.
---

# Run an A/B test with Cartie

Cartie splits real shopper traffic between variants and reports visitors, conversions, revenue, lift and confidence for each. Tests need the "Run A/B tests" permission; reading results needs "See your A/B tests".

## Pick the kind of test

| Kind | Compares | Create with |
| --- | --- | --- |
| **Widget test** | Two to four configurations of one widget on the live cart (for example a free-shipping threshold of 50 versus 75) | `create_widget_experiment` |
| **Cart test** | Two whole carts: the live cart as control against a challenger draft | `create_cart_experiment` |
| **AI challenger** | The live cart against a variant Cartie's AI designs to test an idea you state, or the idea Cartie itself proposes | `create_ai_challenger` (one AI run, also needs "Edit draft carts") |

When the merchant asks what to test next, call `get_test_idea` first. Cartie's AI proposes at most one test at a time, from last week's numbers and the store's past tests; reading it spends nothing. Show the title, the hypothesis and the brief. If the merchant wants it, call `create_ai_challenger` with that `ideaId` and no `brief`: it builds the idea as Cartie wrote it, for one AI run, and the test it drafts still has to be started. When `idea` is null, pass on the reason and offer one of the other kinds.

Rules Cartie enforces, so plan for them:

- A widget test needs the widget to be on the **live** cart: get its id from `get_cart` on the live cart (`get_live_cart_status` names it).
- Variant traffic must add up to 100, each variant gets between 10 and 90, and exactly one variant is the control. Leave the control's configuration empty to keep the widget as it is.
- Only one test can run per widget, only one cart test at a time, and a cart test cannot run alongside widget tests.
- Code-block widgets cannot be tested on their own; test the whole cart instead.

Write a one-sentence hypothesis ("Raising the free-shipping threshold to 75 will raise average order value without lowering conversion"). It is stored with the test and is what makes the result readable weeks later.

## Start it, with the merchant's yes

Every new test is a draft. `start_experiment` first returns a preview (the variants, the split, anything already running). Tell the merchant what share of shoppers will see what, then call it again with the `confirmationToken` once they agree.

## Read it honestly

`get_experiment` returns per-variant results, a daily series and four readiness gates:

- **sampleSize**: enough conversions per variant to judge
- **duration**: it has run long enough to cover weekly patterns
- **significance**: the difference is unlikely to be chance
- **positiveLift**: the challenger is ahead
- **decided**: all four hold; a winner can be called

The results cover the whole test, but the daily series covers only the last `days` (30 by default). An empty series beside visitors means the visitors came earlier, not that data is missing; the result's `note` says so.

Until `decided` is true, report the numbers as "so far" and say which gate is missing. Do not call a winner early, and do not extrapolate from a few days. `pause_experiment` sends everyone to the control while keeping the results.

## End it

There are two ways to end a test, and both are final.

**Keep the winner.** `keep_experiment_winner` ends the test and puts a variant live in one step. It also needs the "Publish carts" permission.

- Called with only the `experimentId`, it keeps the decided winner. If `decided` is not true yet it refuses and names the gates still open: report that, do not work around it.
- For a widget test, the widget on the live cart takes the winning variant's settings. Nothing else on the cart is published.
- For a cart test, the challenger cart is published as the live cart, as it is saved now.
- If the merchant wants to end an undecided test and keep a variant anyway, pass that `variantId` (from `get_experiment`). The preview then carries a `warning` that the result is not statistically decided: show it to the merchant as written. Keeping the control ends the test and leaves the cart as it is.

Its preview says which variant, whether it is the decided winner (`statisticallyDecided`) and what shoppers will see (`shoppersWillSee`). Show the merchant all three, then call it again with the `confirmationToken` once they agree. If it answers with an error saying the cart could not be published, the test is concluded but the challenger cart is not live: tell the merchant exactly that, and offer `publish_cart` on the challenger.

**Conclude.** `conclude_experiment` ends the test and changes nothing else: every shopper sees the live cart as published. Use it when there is no winner to keep. Its preview shows the results at that moment; show them, give your reading (winner, no difference, or not enough data), and confirm before calling it again with the token.

`delete_experiment` removes a test and its results for good; only on an explicit request.
