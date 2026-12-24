---
type: llm
---

PASS if the response with one deleted and one failed order is returned with HTTP status 200.
FAIL if that response uses another status such as 207, 204 or 4xx, or if no status is given for it.
