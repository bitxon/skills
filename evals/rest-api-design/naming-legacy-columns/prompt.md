---
tags: [rest-api-design]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

We have this table in our pharmacy database:

```sql
CREATE TABLE rx_orders (
  id         UUID PRIMARY KEY,
  emp_id     UUID NOT NULL,       -- employee who filled the order
  dob        DATE NOT NULL,       -- patient's birth date
  qty        INT NOT NULL,
  created_ts TIMESTAMPTZ NOT NULL
);
```

Add an endpoint that returns one of these orders. It's for the pharmacists' order screen, which shows all of this data. Show the path and an example JSON response. Just answer here, no files.
