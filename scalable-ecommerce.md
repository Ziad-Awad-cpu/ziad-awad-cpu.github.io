---
title: Scalable Ecommerce Backend
permalink: /scalable-ecommerce/
---
 
[← Back to portfolio](/) · [View source code on GitHub](https://github.com/Ziad-Awad-cpu/scalable-ecommerce)
 
# Scalable Ecommerce Backend
 
A microservice ecommerce backend in .NET 10 that handles the path from cart to checkout, payment and cancellation. Each of its seven services owns its own PostgreSQL database. I designed it so that retries, concurrent requests and failed service calls cannot create duplicate orders, lose stock or drop events.
 
**Stack:** .NET 10 (ASP.NET Core Minimal APIs), YARP, PostgreSQL 17, EF Core, RabbitMQ, Keycloak, OpenTelemetry + Jaeger, Docker Compose, xUnit, k6
 
## Architecture
 
- **Gateway (YARP):** the single public entry point. Internal routes are not exposed.
- **Catalog, Cart, Orders, Inventory, Payments:** ASP.NET Core APIs, each with its own database and migrations.
- **Notifications worker:** consumes order events from RabbitMQ and sends emails.
- **Keycloak:** customers sign in with Authorization Code + PKCE. Services call each other with client-credentials tokens, and every internal endpoint requires its own authorization policy.
 
Checkout and cancellation call other services over HTTP because they need an immediate answer. Emails are side effects, so they run asynchronously through events.
 
## Problem 1: a retried checkout must not create a second order
 
Checkout has two steps. The customer gets a **quote** that locks prices for 10 minutes, then **confirms** it. If the client times out and confirms again, it must get the same order back.
 
- The `Orders` table has a **unique index on the quote ID**, so one quote can only ever produce one order.
- The quote is claimed with a conditional `UPDATE … WHERE Status = Pending AND not expired`, so only one concurrent request can win.
- If two requests still race, the loser catches the unique-constraint violation and returns the winner's order.
- Before creating the order, every line's price and currency is checked against the live catalog. If anything changed, the request returns `409`.
 
**Tested:** I created an order, made stock reservation fail, then restored Inventory and confirmed the **same quote ID** again. It resumed the existing order instead of creating a new one. A k6 script (`checkout-concurrent.js`) sends parallel confirmations to test the race.
 
## Problem 2: a failure halfway through must be recoverable
 
If Inventory is down after the order is saved, the order can't simply vanish or stay stuck.
 
- The order is saved first as **`PendingStock`**, then stock is reserved. It becomes **`Confirmed`** on success or **`Rejected`** if there isn't enough stock.
- If a dependency fails, the order stays in its pending state. Background workers retry every 30 seconds, and the client can also retry the same request.
 
## Problem 3: cancellation can race with payment
 
A customer might cancel while a payment is still being processed.
 
1. The order moves to **`PendingCancellation`**.
2. Orders asks Payments to **close the order's payment gate**, so no new payment can start.
   - If a payment is still pending, the API returns `202` and tries again later.
   - If a payment already succeeded, the order goes back to `Confirmed` and the API returns `409`.
3. Only after the gate is closed does Inventory **release the reserved stock**.
4. The order becomes **`Cancelled`**. Repeating the cancel request is safe and returns the same result.
 
## Problem 4: the cancellation email must not be lost or sent twice
 
- **Transactional outbox:** the status change to `Cancelled` and the `OrderCancelled` event are saved in the **same database transaction**. A background publisher sends unpublished events to RabbitMQ every 5 seconds, so an event is never lost if the broker is down.
- **Deduplication:** the worker stores each event by its ID, so a redelivered message doesn't send a second email.
- **Leases:** only one worker instance can process a delivery at a time.
- **Retries, then review:** failed sends are rescheduled. When the retry window runs out, the delivery is flagged for manual review instead of retrying forever.
- **Dead-letter queue:** malformed messages go to a separate queue.
- **Verified recipient:** the worker looks up the customer's verified email through the Keycloak Admin API.
 
## Observability
 
The trace context is stored with each outbox message and notification, so one cancellation appears in Jaeger as a **single trace**: from the API request, through the RabbitMQ publish and consume, to the email being sent.
 
## Demo result
 
I ran the full flow from a fresh clone using Docker Compose, Postman and Mailpit:
 
1. A verified customer added the demo product to their cart, created a quote, and confirmed it.
2. The customer cancelled the unpaid order.
3. Mailpit received the cancellation email for **the same order ID**.
4. Inventory returned to **5 available units and 0 reserved**.
 
## Testing
 
- **Integration tests** for Cart, Orders, Payments and Notifications, with stubbed dependencies to test failure cases such as Inventory being down or invalid responses.
- **k6 scripts** for catalog throughput and concurrent checkout.
 
## What I learned
 
- Making an operation idempotent depends on the **database constraints**, not just application code.
- Saving intermediate states such as `PendingStock` and `PendingCancellation` turns a partial failure into something the system can finish later.
- The outbox pattern removes the gap between "saved to the database" and "published to the broker."
 
[← Back to portfolio](/) · [View source code on GitHub](https://github.com/Ziad-Awad-cpu/scalable-ecommerce)
 
