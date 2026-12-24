---
type: llm
---

PASS if the old URL keeps working during the transition and returns 410 Gone after the sunset date.
FAIL if the old URL returns 410 during the transition, or if it returns another status (such as 404 or a redirect) after the sunset date.
