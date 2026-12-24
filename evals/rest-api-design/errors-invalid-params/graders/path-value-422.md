---
type: llm
---

PASS if the request with the malformed order ID (`GET /api/v1/orders/abc`) is answered with HTTP status 422.
FAIL if it uses another status such as 400 or 404, or if no status is given for it.
