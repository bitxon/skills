---
tags: [rest-api-design]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

This handler in our Express app always responds with `{"data":{}}`, even though the user exists in the database:

```ts
usersRouter.get("/:userId", async (req, res) => {
  const user = userService.getById(req.params.userId);
  res.json({ data: user });
});
```

`userService.getById` is an async function. What's wrong? Just answer here, no files.
