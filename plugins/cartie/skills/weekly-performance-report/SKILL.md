---
name: weekly-performance-report
description: Report how a store's Cartie cart performed and what to do next. Use when the merchant asks how their cart is doing, wants a weekly or monthly summary, asks what would make them more money, or asks to set up a recurring cart report.
---

# Weekly cart performance report

Reading needs "See your analytics" (and "See your A/B tests" for experiments). Everything here is aggregate cart data: there is no shopper or order-level data in Cartie's tools.

## Gather

1. `get_weekly_suggestions`: Cartie's own data-driven suggestions for this week, each with a reason, an expected impact and the action that carries it out. It may be empty (a new store, a quiet week, or the plan's AI runs are used up); carry on without it.
2. `get_performance_report` with `days: 7`, and again with `days: 30` for context: conversion rate, orders, revenue through the cart, average order value, and how each compares with the period before.
3. `get_widget_performance` with `days: 7`: which widgets are seen, clicked and followed by a purchase.
4. `list_experiments`: anything running, and whether a test is ready to be decided.
5. `get_live_cart_status`: is the cart live, does it have unpublished edits, is testing mode on.

## Write the report

Keep it short enough to read on a phone:

- **Headline**: one sentence on the week (for example "Cart conversion rose from 3.1% to 3.6%; average order value was flat").
- **What moved**: two or three figures with their change, in the store's currency.
- **What is working / not**: the strongest and weakest widget, with numbers.
- **Tests**: status of each running test and which readiness gate it is waiting on.
- **Do next**: at most three actions, most valuable first. Prefer Cartie's own suggestions when present; say why each should pay off.

The report counts only Cartie-attributed orders at merchandise value; `get_order_totals` counts every order at its charged total, so its figures are larger. That gap is expected (each result's `basis` says which it counts): do not report it as a discrepancy.

Be straight about data: if a comparison period is marked incomplete (the cart was not live for all of it) do not quote a change against it, and if there were too few sessions to judge, say so. Never estimate a number the tools did not return.

## Offer to act

Each of Cartie's suggestions names the action that carries it out (opening a widget's settings, adjusting a threshold, starting or concluding a test, turning on learned upsell triggers). Offer to do the ones you can from chat, one at a time, following the build-a-cart and run-an-ab-test skills: changes are made on a draft or previewed first, and publishing or starting a test always waits for the merchant's yes.

## Make it a routine

If the merchant wants this every week, set it up with your own scheduling feature (a scheduled task or routine) to run this skill each Monday morning in their time zone and send the report. Cartie also emails a weekly digest when the merchant turns it on in Settings (`update_notification_prefs` with `weeklyDigest: true`).
