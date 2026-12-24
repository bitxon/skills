---
type: llm
---

PASS if the loaded order JSON contains a version value (for example `version` or `updatedAt`) and the update request sends that value back in its JSON body.
FAIL if the value is sent back only in a header such as `If-Match`, or if it is not sent back at all.
