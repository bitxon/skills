---
type: llm
---

PASS if the update from the agent who saves second is rejected with HTTP status 409.
FAIL if it uses another status such as 412, 422 or 200, or if no status is given for it.
