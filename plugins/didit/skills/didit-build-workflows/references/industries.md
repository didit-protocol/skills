# Industry starting points

Starting points to discuss with the person, by industry. They are not legal advice and not a list of what a regulation requires: for that, use the compliance tools (didit-build-workflows section 5) and the customer's compliance team. Build only the steps the person agrees to. Never state a price: link https://didit.me/pricing.

| Industry | Usual steps to discuss | Also consider |
|---|---|---|
| Fintech and banking | `OCR`, `LIVENESS`, `FACE_MATCH`, `AML`, `PROOF_OF_ADDRESS`, `IP_ANALYSIS`; `DATABASE_VALIDATION` where the country is covered | Ongoing AML monitoring of approved users (didit-run-checks), transaction monitoring rules (didit-monitor-transactions), KYB for business accounts (didit-verify-businesses) |
| Crypto | The fintech steps, often with `PHONE_VERIFICATION` or `EMAIL_VERIFICATION` | Wallet screening and transaction rules (didit-monitor-transactions). On this connector the Travel Rule is read-only: changes are made in the Didit console |
| iGaming | `OCR`, `LIVENESS`, `FACE_MATCH`, `AML`, an age limit on the document, often `PROOF_OF_ADDRESS` | The gambling transaction categories and rules (didit-monitor-transactions), a blocklist for self-excluded players (didit-workspace-admin) |
| Marketplaces | Sellers: `OCR`, `LIVENESS`, `FACE_MATCH`, `AML`; business sellers: `KYB_REGISTRY`, `KYB_KEY_PEOPLE`. Buyers: often `PHONE_VERIFICATION` or `EMAIL_VERIFICATION` only | Blocklists of faces, documents or emails for banned users, face search against earlier users (didit-run-checks) |
| HR and hiring | `OCR`, `LIVENESS`, `FACE_MATCH`; `DATABASE_VALIDATION` where covered; a `QUESTIONNAIRE` for the candidate's declarations | `DOCUMENT_AI` for supporting documents such as certificates |
| Healthcare | `OCR`, `LIVENESS`, `FACE_MATCH`, often `PHONE_VERIFICATION`; Authentication with passkeys or selfie sign-in for returning patients (the `didit-authentication` plugin) | Data protection and contract questions go to Didit's team; do not answer them from memory |
| Telcos | `OCR`, `LIVENESS`, `FACE_MATCH`, `NFC` where the document has a chip, `DATABASE_VALIDATION` where covered, `PHONE_VERIFICATION` | Blocklists of documents used too often |
| Age and adult content | `AGE_ESTIMATION` alone for a low-friction check, with an ID document as the fallback for people near the limit | A one-off age estimate from a selfie the person already has (`didit_verify_age`, see didit-run-checks) |

How to use it:

1. Ask what the product is, which countries it serves and whether users are people, companies or both.
2. Propose the steps from the row and the "Also consider" column, say which are optional, and let the person choose. Do not name laws, regulators or their rules from memory (see didit-build-workflows).
3. Build with `didit_workflow_build_graph` (only the chosen steps), or, when the organization has a compliance profile, preview `didit_compliance_generate_workflow` and check the result with `didit_compliance_check_workflow`.
4. Keep it a draft in a sandbox application first, run a test session (didit-verify-people), then publish after a clear yes.
