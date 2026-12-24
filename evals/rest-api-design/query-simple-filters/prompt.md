---
tags: [rest-api-design]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

Our service already has `GET /api/v1/orders`, which returns all orders. The support screen needs to show only orders that are pending or active and were created since 1 January 2024, newest first.

What should the endpoint for this look like? Show one full example request. Just answer here, no files.
