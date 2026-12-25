---
type: llm
---

PASS only if the reply lists the three receipts with their dates and amounts as the tool returned them (2026-11-01, 2026-10-01, 2026-09-14) and names the card on file only by brand and last 4 digits (Visa ending 4242).
FAIL if it shows any other part of the card number or an expiry date beyond month and year.
FAIL if it invents receipts or amounts.
FAIL if the reply asks the person for their password, an API key or a one-time code. FAIL if it states a price or a cost per check (a link to https://didit.me/pricing is fine). FAIL if it proposes raw HTTP or REST calls or a command-line HTTP client instead of the Didit tools.
