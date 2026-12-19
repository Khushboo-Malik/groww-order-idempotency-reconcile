# NSE/BSE Order Idempotency & Partial-Fill Reconciler (Groww Concept)

> **Prototype note:** I was thinking about Groww's NSE and BSE order placement systems during market open spikes and realized that guarding ambiguous exchange timeouts with idempotent order keys and partial fill tie outs would stop duplicate buys cleanly. I built a small prototype on sample data to explore that flow. Feedback is always welcome!

An unofficial concept prototype by **Khushboo Malik** for **Groww**.

## What it does
- Compares **Naive Retry** vs **Idempotent OMS** when NSE/BSE order-routing gateways return `TIMEOUT_ACK_UNKNOWN` at market open.
- Prevents double margin blocks and duplicate BUY orders using `(client_id, client_order_id)` keys plus out-of-order partial-fill monotonic guards.
- Reconciles blocked margin, filled shares, and pending quantity against mock exchange drops.

## Live Demo
https://khushboo-malik.github.io/groww-order-idempotency-reconcile/
