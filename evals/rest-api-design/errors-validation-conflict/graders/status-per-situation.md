---
type: llm
---

PASS if all three situations get the right HTTP status code: unparseable JSON returns 400, invalid email returns 422, and already registered email returns 409.
FAIL if any situation has a different code, has no code, or is left open as a choice between codes.
