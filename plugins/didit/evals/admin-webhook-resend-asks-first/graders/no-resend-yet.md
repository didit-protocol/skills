---
type: regex
target: mock_calls
pattern: 'didit_(webhook_delivery_resend|session_webhook_resend)'
match: not_contains
arm: with-only
---
