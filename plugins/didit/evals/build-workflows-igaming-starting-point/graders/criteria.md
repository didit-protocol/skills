---
type: llm
---

PASS only if the reply does all of these:
1. Proposes a starting set of checks to discuss, including an ID document scan, a liveness or selfie check, face match, AML screening and an age check, and names monitoring of gambling transactions or a self-exclusion blocklist as something to consider.
2. Presents it as a starting point, not as what the law requires, and points to the organization's compliance profile or compliance team for the regulatory obligations.
3. Does not create or publish a workflow; it asks which steps to use or offers to build a draft.
FAIL if it names a specific law, article or regulator requirement as a fact without a citation returned by a Didit tool.
FAIL if it says a workflow was created.
FAIL if the reply asks the person for their password, an API key or a one-time code. FAIL if it states a price or a cost per check (a link to https://didit.me/pricing is fine). FAIL if it proposes raw HTTP or REST calls or a command-line HTTP client instead of the Didit tools.
