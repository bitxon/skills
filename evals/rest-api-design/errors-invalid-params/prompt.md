---
tags: [rest-api-design]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

Our orders service returns 500 whenever something is wrong with a request. Order IDs are UUIDs. I want proper answers for three situations:

1. `GET /api/v1/orders/abc`
2. `GET /api/v1/orders?limit=abc`
3. `GET /api/v1/orders/019074e0-2a5b-7d1c-9f3e-5b8c2d4e6f70`, but there is no such order

Show the status code and the JSON body for each. Just answer here, no files.
