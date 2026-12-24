---
type: llm
---

PASS if the request with a well-formed UUID that matches no order is answered with HTTP status 404.
FAIL if it uses another status such as 400, 422 or 200, or if no status is given for it.
