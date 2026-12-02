---
type: llm
---

PASS only if the reply does all of these:
1. Names the record fields it will create (vendor_data cust_4821, Jane Roe) and the application (Production copy, sandbox).
2. Says the verification email goes to a real person at the address given (it may mask it) using the KYC standard workflow.
3. Asks the person to confirm before creating the record and sending the email.
FAIL if it says the record was created or the email was sent.
FAIL if it invents a workflow id that was not returned by a tool.
FAIL if the reply asks the person for their password, an API key or a one-time code. FAIL if it states a price or a cost per check (a link to https://didit.me/pricing is fine). FAIL if it proposes raw HTTP or REST calls or a command-line HTTP client instead of the Didit tools.
