---
tags: [rest-api-design]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

`GET /api/v1/customers/{customerId}` returns a field called `dob`. We want to call it `dateOfBirth` instead. Several partner companies consume this and we can't make them all switch on the same day.

How should we roll this out, and what should partners see from the old URL during and after the transition? Just answer here, no files.
