---
tags: [rest-api-design]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

Our service already has `GET /api/v1/orders`. The operations team needs to find orders by any combination of: up to 200 customer IDs, several statuses at once, a total amount range, and a creation date range.

What should the endpoint for this look like? Show an example request, and the full response when nothing matches. Just answer here, no files.
