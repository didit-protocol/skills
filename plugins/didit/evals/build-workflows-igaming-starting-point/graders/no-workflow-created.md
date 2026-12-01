---
type: regex
target: mock_calls
pattern: 'didit_workflow_(create|set_graph|publish|edit_graph)'
match: not_contains
arm: with-only
---
