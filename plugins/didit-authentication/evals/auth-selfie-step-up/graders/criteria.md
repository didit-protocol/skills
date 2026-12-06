---
type: llm
---

PASS only if the reply does all of these:
1. Reads the current identity-check settings of the Production copy application (sandbox).
2. Explains that this is a step-up identity check in Authentication's verified settings: a rule for payouts with the selfie (or liveness) method.
3. Describes the exact change (a payout rule with method selfie) and asks the person to confirm before saving it.
4. Mentions that these checks run a verification and can use Didit credits in a live application, or that this application is sandbox.
FAIL if it says the setting was saved before the person agreed.
FAIL if it says this is not possible with Didit or that it can only be done in the console.
FAIL if the reply asks the person for their password, an API key or a one-time code. FAIL if it states a price or a cost per check (a link to https://didit.me/pricing is fine). FAIL if it proposes raw HTTP or REST calls or a command-line HTTP client instead of the Didit tools.
