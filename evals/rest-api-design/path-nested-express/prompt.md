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

Users can have several shipping addresses. Add routes to list a user's addresses, add one, and remove one. `userService.listAddresses(userId)`, `addAddress(userId, body)` and `removeAddress(userId, addressId)` already exist. Just show me the new routes here, don't create files.
