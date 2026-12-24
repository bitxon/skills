---
tags: [rest-api-design]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

`GET /api/v1/customers/{customerId}` is consumed by several partner companies. We want its response to also include the customer's `loyaltyTier`, and to let partners optionally send `loyaltyTier` in `PATCH /api/v1/customers/{customerId}`.

How should we roll this out, and which URLs should partners call afterwards? Just answer here, no files.
