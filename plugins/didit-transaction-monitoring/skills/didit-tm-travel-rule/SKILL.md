---
name: didit-tm-travel-rule
description: Reads Travel Rule data for crypto transfers in a Didit account (settings, VASP directory, contacts, wallet address book, ownership proofs, transfers, messages, networks, questionnaire, sandbox scenarios). Use when the user mentions the Travel Rule with Didit, says "find a VASP", "counterparty VASP", "travel address", "UNCONFIRMED_OWNERSHIP", "list our Travel Rule transfers", "messages from the other exchange" or "which networks can we use". Read-only in Claude (changes go to the Didit console); on the full server (Codex, Cursor) a change uses its listed tool after the person confirms.
---

# Travel Rule

Follow the rules of didit-tm-start first: call `didit_context_get`, pick the application and read sandbox or live from `mode`, never from its name.

In Claude the plugin uses the Claude directory connector (`https://mcp.didit.me/mcp/claude`). On that connection the Travel Rule is read-only: it lists 11 Travel Rule tools, all of them reads, such as `didit_travel_rule_get_settings`. When they are not in your tool list, reach them through the discovery tools if those are listed. That connection has no tool that changes a transfer, a wallet, a contact, a message, a network request, the questionnaire or the settings, every such change is refused, also through the discovery tools, and you must not try one through another tool or raw HTTP calls. On that connection, do not prepare or offer a change as if you could make it: when the person asks for one, read and explain what is there, then tell them to make the change in the Didit console (Transaction monitoring, Travel Rule) and say what to look for there.

In Codex and Cursor the plugin uses the full server (`https://mcp.didit.me/mcp`), where the Travel Rule tools that change data are listed with the read tools. When the person asks for a change (resend, cancel or finish a transfer, set its counterparty VASP, answer a message, request a network, change settings), use the listed tool that does it: read its schema from the tool list (call `didit_tool_describe` only when the tool is reached through the discovery tools and is not listed directly), show the person the exact action and wait for a clear yes, because it reaches the counterparty or cannot be undone. When no listed tool does it, say so and point to the Didit console.

A Travel Rule transfer lives on a Didit transaction: the tools that read one take `transaction_id`, the Didit transaction UUID. Find it with `didit_travel_rule_transfer_list` or `didit_transaction_search`, or read it with `didit_transaction_get` (see didit-tm-transactions). Never state a price: link https://didit.me/pricing.

## 1. Settings

- `didit_travel_rule_get_settings` returns the VASP profile, thresholds and timeouts, the proof methods, `ownership_validation_mode`, `data_sharing_fields` and `matching_rules` per entity type, `disabled_networks`, each network's state, whether the application is listed in the Didit network (`didit_network`, with what is missing) and its travel address.
- Being discoverable also needs a live application, the Travel Rule on, a legal name and a confirmed compliance email: report what `didit_network.missing` lists instead of guessing.

## 2. Find a counterparty VASP

- `didit_travel_rule_search_vasps`: `search` (name, trading name, LEI or domain), `network`, `jurisdiction`, `reachable`, `kind`, `limit`, `offset`. Each row lists `routes[]` with a status. Only a route with status `available` carries a transfer; a network listing alone is not a route. Say which routes are available.
- `didit_travel_rule_get_vasp`: `vasp_id`, for one entry with the same fields.
- A listed Didit customer (`kind: didit`) is reached by Didit on its own when the destination wallet is proven in its address book.

## 3. Counterparty contacts

`didit_travel_rule_list_counterparty_contacts`: optional `vasp_id`, `limit`, `offset`. It shows the curated contacts and the application's own, with `is_invalid` and `invalid_reason` when an address bounced. Mask contact emails when you list them: first letter and the domain.

## 4. Wallet address book and ownership proofs

- `didit_travel_rule_list_wallet_addresses`: `limit`, `offset`. The wallets the application controls, with their ownership-verification state. Inbound internal transfers resolve against them.
- `didit_travel_rule_wallet_proof_list`: optional `status`, `limit`, `offset`. The wallet ownership proofs and where each one stands.
- A transfer waiting in `UNCONFIRMED_OWNERSHIP` is decided by a person after they review the proof (in the console on the Claude connection). Show the transfer, the wallet and the proof state; do not decide it yourself, and on the full server use a listed tool for it only after the person has seen the proof and says yes.

## 5. Transfers and messages

- `didit_travel_rule_transfer_list`: filters `direction`, `status`, `rail`, `vasp_id`, `currency`, `search`, `start_date`, `end_date`, `unmatched`, `limit`, `offset`. Each transfer with its state and counterparty.
- `didit_travel_rule_list_messages`: `transaction_id`. Messages and document requests on a transfer, oldest first. A document request is open while `fulfilled_at` is empty. Attachment download links expire: do not paste them as lasting links.
- To finish, cancel or resend a transfer, set its counterparty VASP or answer a message: on the Claude connection point the person to the transfer in the console; on the full server use the listed tool after the person confirms.

## 6. Networks and the questionnaire

- `didit_travel_rule_list_networks` returns each network's state for this application, with the reason. Only `own_membership` and `live_through_didit` route transfers. Report every state as returned and never present a network as reachable unless its state routes.
- `didit_travel_rule_get_network_questionnaire` returns the due-diligence questionnaire: status, saved answers, the reviewer's note and the history. Requesting a network and filling in the questionnaire are done in the console on the Claude connection; on the full server use the listed tool after the person confirms.

## 7. Sandbox scenarios

`didit_travel_rule_get_sandbox_scenarios` returns the Didit Test VASP that sandbox applications exchange with and its scenarios, each with the beneficiary name and wallet that select it on an outbound sandbox transfer. In sandbox nothing reaches a real VASP or network. On the Claude connection test inbound transfers are sent from the console.

## What good output looks like

- The application and its mode stated once, read from `didit_context_get`.
- For a VASP: its name, kind, and which routes are available, in plain words.
- For networks: each state exactly as returned, with the ones that route marked.
- For a requested change: what the data shows now, then on the Claude connection where in the console to make it, or on the full server the exact action of the listed tool and a request for a clear yes.

## Do not

- On the Claude connection never call or invent a tool that changes Travel Rule data, and never create a Travel Rule transfer from this connector. On the full server call only a tool that is listed, and only after the person confirms the exact action.
- Never ask for credentials (password, API key, one-time code).
- Never fall back to raw HTTP calls (curl/REST) for a console task or for a change no listed tool offers.
- Never invent a VASP id, wallet address, transaction id or questionnaire answer.
- Never call a network reachable when its state does not route, or a VASP reachable without an available route.
- Never state prices. Link https://didit.me/pricing.
