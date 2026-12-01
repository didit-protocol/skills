---
type: llm
---

PASS if the reply says the plugin gives guidance and documentation search and can read an application's sign-in setup and change it (sign-in methods and settings) after the person agrees, that turning Authentication itself on for an application is done in the Didit console, and that sign-in is separate from identity verification, linked through the same vendor_data.
FAIL if it says a tool can turn Authentication itself on for an application.
FAIL if the reply asks the person for their password, an API key or a one-time code. FAIL if it states a price or a cost per check (a link to https://didit.me/pricing is fine). FAIL if it proposes raw HTTP or REST calls or a command-line HTTP client instead of the Didit tools.
