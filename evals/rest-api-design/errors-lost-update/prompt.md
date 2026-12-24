---
tags: [rest-api-design]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

Our support agents edit orders through `GET /api/v1/orders/{orderId}` and `PATCH /api/v1/orders/{orderId}`. Sometimes two agents open the same order at the same time, and whoever saves last silently overwrites the other one's changes.

How should the API prevent this? Show the JSON the agent's screen loads, the full update request it sends, and the full response for the agent who saves second. Just answer here, no files.
