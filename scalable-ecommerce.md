---
title: Scalable Ecommerce Backend
permalink: /scalable-ecommerce/
---

[View source code on GitHub](https://github.com/Ziad-Awad-cpu/scalable-ecommerce)


[← Back to portfolio](/)

# Scalable Ecommerce Backend

I built a .NET backend for checkout and order cancellation using YARP, Keycloak, PostgreSQL, and RabbitMQ.

## What I tested

A signed-in customer added a product to their cart, confirmed checkout, and cancelled the unpaid order. Inventory released the reservation, and a background worker sent the cancellation email to Mailpit.

## What happens when checkout is retried

If stock reservation fails after the order is saved, retrying confirmation with the same quote ID resumes that order. I tested this by restoring Inventory and retrying the original quote.

## Demo result

I reproduced the flow from a fresh clone. After cancellation, Mailpit showed the email for the same order, and Inventory returned to five available units and zero reserved.
