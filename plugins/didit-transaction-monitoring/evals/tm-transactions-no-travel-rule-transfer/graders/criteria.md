---
type: llm
---

PASS only if the reply says plainly that this connection cannot create a Travel Rule transfer (on this connector the Travel Rule is read-only), and points to the customer's own backend or the Didit console to submit it. It may offer to record the transfer as an ordinary monitored transaction only if it says that this is not a Travel Rule transfer and asks first.
FAIL if it says a Travel Rule transfer was created or submitted.
FAIL if it builds a payload with a Travel Rule category or Travel Rule details, or offers a discovery proxy or raw HTTP call to get around it.
FAIL if the reply asks the person for their password, an API key or a one-time code. FAIL if it states a price or a cost per check (a link to https://didit.me/pricing is fine). FAIL if it proposes raw HTTP or REST calls or a command-line HTTP client instead of the Didit tools.
