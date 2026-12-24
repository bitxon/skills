---
type: llm
---

PASS if the response when nothing matches is returned with HTTP status 200.
FAIL if it uses another status such as 404 or 204, or if no status is given for it.
