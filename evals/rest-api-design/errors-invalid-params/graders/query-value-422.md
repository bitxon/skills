---
type: llm
---

PASS if the request with the malformed query value (`GET /api/v1/orders?limit=abc`) is answered with HTTP status 422.
FAIL if it uses another status such as 400 or 200, or if no status is given for it.
