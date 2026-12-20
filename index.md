---
title: Ziad | Backend Software Engineer
---

# Ziad
**Backend Software Engineer**

I build backend APIs and workflows with .NET, PostgreSQL, and Docker.

## [Scalable Ecommerce Backend](/scalable-ecommerce/)

I built a .NET backend for checkout and order cancellation. It uses YARP as the API gateway, Keycloak for authentication, PostgreSQL for data, and RabbitMQ for cancellation events.

- **Checkout retries** — Retrying confirmation with the same quote ID resumes the existing order.
- **Cancellation** — Inventory releases the reserved stock, and a background worker sends the customer a cancellation email.
- **Reproducible setup** — I verified the full flow from a fresh clone using Docker Compose, Postman, and Mailpit.
