---
tags: [rest-api-design]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

Our signup handler `POST /api/v1/users` currently returns 500 for everything that goes wrong. I want proper answers for three situations:

1. the body is not parseable JSON
2. the JSON is fine but `email` is not a valid email address
3. the email is already registered

Show the status code and the JSON body for each. Just answer here, no files.
