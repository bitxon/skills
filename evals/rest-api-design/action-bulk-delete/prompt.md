---
tags: [rest-api-design]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

Our service already has `GET /api/v1/orders` and `DELETE /api/v1/orders/{orderId}`. Admins now want to select up to 500 orders in the UI and delete them in one go. Some of them may fail because they have already shipped.

What should the new endpoint look like? Show the request and the response for a case where one order is deleted and another one fails. Just answer here, no files.
