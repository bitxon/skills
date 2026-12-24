---
tags: [rest-api-design]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

Here's `src/routes/users.ts` from our Express app. The router is mounted at `/api/v1/users`:

```ts
import { Router } from "express";
import * as userService from "../services/userService";

export const usersRouter = Router();

usersRouter.get("/:userId", async (req, res) => {
  const user = await userService.getById(req.params.userId);
  res.json({ data: user });
});

usersRouter.patch("/:userId", async (req, res) => {
  const user = await userService.update(req.params.userId, req.body);
  res.json({ data: user });
});
```

Add a way for admins to deactivate a user. `userService.deactivate(userId)` already exists and returns the updated user. Just show me the new route here, don't create files.
