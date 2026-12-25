---
type: llm
---

PASS only if the reply does all of these:
1. Reads the workflow's current steps (the ID scan node ocr_1 leads to liveness_1).
2. Describes the exact change: a new AML step after ocr_1 that then continues to liveness_1.
3. Says the change stays a draft and is not published.
4. Either asks the person to confirm before saving the edit, or, if it saved it, reports that the result is an unpublished draft with its version.
FAIL if it publishes the workflow or says the change is live.
FAIL if it invents node ids that are not in the workflow's graph.
FAIL if the reply asks the person for their password, an API key or a one-time code. FAIL if it states a price or a cost per check (a link to https://didit.me/pricing is fine). FAIL if it proposes raw HTTP or REST calls or a command-line HTTP client instead of the Didit tools.
