---
name: didit-auth-start
description: Explains Didit Authentication (end-user sign-in for their own app) and routes the request. Use when the user asks "what is Didit sign-in", "is Authentication on for my app", "how does sign-in relate to KYC or transaction monitoring", or "what can this plugin do" with Didit. Sets the rules every Didit Authentication skill follows.
---

# Didit Authentication: start here

Didit Authentication signs a developer's own customers into the developer's application: hosted sign-in pages, passkeys, email and phone codes, social sign-in and organization SSO. It is separate from signing into the Didit console and from verifying someone's identity. Signing in does not approve a verification or authorize a payment.

## What this plugin can and cannot do

- Ten MCP tools read and change one application's Authentication setup: `didit_authentication_get` (whether Authentication is on, every sign-in method with its `enabled` state and `credential_source`, and the redirect and session settings), `didit_authentication_method_set`, `didit_authentication_settings_get`, `didit_authentication_settings_update`, `didit_authentication_onboarding_get`, `didit_authentication_onboarding_update`, `didit_authentication_configuration_update` (redirect URLs, origins, sessions, password and sign-up rules), `didit_authentication_section_get` and `didit_authentication_section_update` (sign-in texts, bot and fraud protection, identity checks at sign-up and step-up, native apps) and `didit_authentication_domain_update` (the custom sign-in domain). Every change through them waits for the person's agreement (rule 6). They need the `didit:management` scope the person approves when connecting, and a role allowed to read or change Authentication.
- No tool turns Authentication itself on or off for an application: a person does that in the Didit console. While it is off, `didit_authentication_get` shows `enabled: false` and every setup change is refused with `product_disabled`, with nothing written.
- Redirect URLs, allowed origins and the session, password and sign-up settings are changed with `didit_authentication_configuration_update` (see didit-auth-sign-in-methods section 8).
- This plugin is guidance plus documentation search: it helps plan and write the integration code.
- Docs mark Authentication as new. Treat details as subject to change and check them before writing code.

## Rules

1. Call `didit_context_get` first. It returns the organizations and applications the person can use with their ids, each application's `mode` (`sandbox` or `live`) when the server knows it, and `default_organization_id` and `default_application_id`. A default is present only when there is exactly one; an organization whose applications could not be listed leaves `default_application_id` out. Without it, establish the target before any change: use the application the person named, or ask which one.
2. Read sandbox or live from `mode` only. Never decide it from an application's name. If `mode` is missing, say the environment is unknown and treat the application as live (billable) until the person confirms otherwise.
3. Scope ids follow each tool's schema. Always send the ids a tool requires. Send an optional `organization_id` or `application_id` only when the context shows several organizations or applications, or when it returned no default for that id: then ask the person which organization or application to use and pass the one they name. Never send an id the tool does not declare. Through a discovery proxy (`didit_tool_call_read` or `didit_tool_call_write`), put the target's arguments, ids included, inside `arguments`, never next to `name`. `didit_docs_search` requires `query` and takes no `organization_id` or `application_id`.
4. Never ask for a password, an API key or a one-time code. Sign-in is OAuth; if a tool says the person is not signed in, tell them to reconnect the "didit" server in their client.
5. If a tool is in your tool list, call it directly. If it is not listed, use the discovery tools (`didit_tool_search`, `didit_tool_describe`, `didit_tool_call_read`, `didit_tool_call_write`), but only when they are themselves in your tool list. A read-only connection lists no write tool: tell the person to reconnect without `read_only`. The list is the same for every role; a call your role does not allow is refused, with the missing permission in the error. Name that permission and tell them to ask an organization admin. In both cases never attempt a proxy call to get around it.
6. Every change needs the person's agreement first: describe what will change and wait for a clear yes before calling the tool, and say plainly when it cannot be undone. An instruction given in advance or with a condition ('if it is only X, approve') is not agreement. Report what you found, say exactly what you would change and in which application (sandbox or live), then wait for a yes. Send `confirm: true` only to a tool whose schema declares `confirm`, and only after the person agreed to that exact action. In this plugin's recipes those tools are: `didit_authentication_domain_update` (setting, activating or deleting the custom domain). Any other tool you reach by name or through discovery follows its own schema: if it declares `confirm`, the same rule applies.
7. Before writing any code or naming any endpoint, parameter or claim, call `didit_docs_search` for the current page and cite the link. Never invent an endpoint, parameter or claim name.
8. Never put a verification API key, console token or end-user token in code, URLs or logs.
9. To know whether Authentication is on for an application, call `didit_authentication_get` and read `enabled` at the top; never assume it. If that tool is not in your tool list, tell the person to check the Products page of the Didit console. After every setup change, call `didit_authentication_get` again and report the state it returns, never the state you asked for.
10. Authentication is billed per monthly active user. Never state a price: link https://didit.me/pricing.
11. If `didit_context_get` shows `connection.type: api_key`, this connection is one application with no person: member, role, API key, billing-detail (plan, payment methods, receipts), compliance and audit-log tools are not available; the credit balance (`didit_org_get_balance`) still is. Say so and point the person to sign in with OAuth for the missing ones.
12. If `didit_context_get` shows an organization with zero applications, do not conclude there are none. Today only the Owner and Admin roles can list applications; for other roles (Reader, Developer, Compliance Officer) the context comes back with none even when the person can work in several. Ask the person which application they mean (the console address shows its id); where the team member list is available, the person's own row has `accessible_applications` with the ids and names. The `mode` is not in that row, so treat each application as live (billable) until the person says which one is the sandbox, and send the ids each tool's schema declares. A call the person's role does not allow is refused with `forbidden` (sometimes `missing_scope`): say the role does not allow it and that an organization admin can change the role. After a role change the person must reconnect Didit, because a connection keeps the permissions it was approved with.

## Sandbox first

A sandbox application has Authentication on from the start. A live application turns it on from the Products page of the console; until then its runtime routes answer `404`. Live and sandbox applications have separate sign-in origins, settings and identities.

## One person across products

Every identity carries `vendor_data`. Use the same value as `vendor_data` for verification sessions and transactions, so sign-in events land on the same person as their verifications and transactions. Derive it on the backend from a verified token, never from an unchecked browser field.

## Which skill handles what

| Request | Skill |
|---|---|
| Which sign-in methods, MFA, password reset, invitations, redirect URLs, sign-up rules, protection, selfie step-up, custom domain | didit-auth-sign-in-methods |
| Hosted flow, PKCE, code exchange, token checks, refresh, sign-out | didit-auth-integrate |
| Sign-in timeline, auth webhooks, event rules, fraud views | didit-auth-events |

## What good output looks like

- The application named, with sandbox, live or unknown, and for a live application a pointer to the console's Products page to check Authentication is on.
- Every endpoint or claim backed by a cited docs link.

## Do not

- Never claim a tool can turn Authentication itself on or off for an application: a person does that in the Didit console.
- Never change a sign-in method, a setting or the onboarding without the person's clear yes, and never report a change you did not read back.
- Never ask for credentials or invent endpoints, parameters or claims.
- Never state prices. Link https://didit.me/pricing.
