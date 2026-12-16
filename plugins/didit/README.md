# Didit plugin

Use your Didit account from Claude, Codex or Cursor. After you sign in with your Didit account, you can ask in plain words to create verification links, read decisions and the reasons behind them, work the review queue and cases, screen names against sanctions and PEP lists, verify businesses, monitor transactions, and read analytics, balance and exports.

The plugin connects your client to Didit's hosted MCP server: in Claude it uses `https://mcp.didit.me/mcp/claude`, the same server as Didit's listing in the Claude directory (Travel Rule tools are read-only there); Codex and Cursor use `https://mcp.didit.me/mcp`. It adds nine skills that teach the assistant how to use the Didit tools safely: which application to act in, when to ask before a change, and when an action uses credits.

## Install

**Claude Code** (2.1.275 or later):

```
/plugin install didit --marketplace didit-protocol/skills
```

Or add the marketplace first, then install:

```
/plugin marketplace add didit-protocol/skills
/plugin install didit@didit
```

Then run `/mcp` and sign in to the `didit` server.

**claude.ai and Cowork** (manual marketplace; directory listing pending): open Customize, then Plugins, add the marketplace `didit-protocol/skills`, install Didit, then connect "didit" on the plugin's Connectors tab.

**Codex:**

```
codex plugin marketplace add didit-protocol/skills
codex plugin add didit@didit
```

**Cursor:** install the Didit plugin from [github.com/didit-protocol/mcp](https://github.com/didit-protocol/mcp), or use this folder's `.cursor-plugin/plugin.json`.

Already connected Didit from the Claude directory? The plugin uses the same server, `https://mcp.didit.me/mcp/claude`. Added the Didit server by hand? In Claude the plugins use `https://mcp.didit.me/mcp/claude`, the server of Didit's Claude directory listing. If you added Didit by hand with the plain `https://mcp.didit.me/mcp` URL, remove that entry so Claude keeps one Didit server whose tools match the skills. If you added it on purpose with `read_only=true`, keep your entry and turn off the plugin's `didit` server in `/mcp` instead, so you keep read-only access. A toolset entry on the plain URL without `read_only=true` (`https://mcp.didit.me/mcp?toolsets=...`) only shortens the visible list on the full server, where every other tool stays reachable through discovery: remove it in Claude like the plain one. An entry that also has `read_only=true` is the read-only case above: keep it and turn off the plugin's `didit` server. In Codex and Cursor the plugins use `https://mcp.didit.me/mcp`: a hand-added entry with that URL can stay.

## Which Didit plugin should I install?

| Plugin | Install it if you want |
|---|---|
| `didit` | Everything: verification, review, checks, KYB, transaction monitoring, reports and workspace admin |
| `didit-transaction-monitoring` | Just transaction monitoring: transactions, rules, wallet screening, alerts, cases and the AI Investigator |
| `didit-user-management` | Just the people and companies you verify, your lists, and your workspace team and API keys |
| `didit-authentication` | Guidance for adding Didit end-user sign-in to your own app (not part of `didit`) |

You can install `didit` on its own or a focused plugin alongside it; they share the same `didit` server, so you keep a single connection. Their skill names differ, so nothing conflicts.

## Skills

| Skill | Use it to |
|---|---|
| didit-connect | Sign in, pick the organization and application, learn the rules every other skill follows |
| didit-verify-people | Create KYC workflows and verification links, read decisions and why, test in sandbox |
| didit-review-queue | Work sessions in review, approve or decline, add notes, manage cases |
| didit-run-checks | Run a single check (AML, ID document, proof of address, database, face, liveness, age, phone code); email verification requires a session |
| didit-verify-businesses | Look companies up in official registries and run full KYB |
| didit-monitor-transactions | Read flagged transactions, back-test and create rules, screen wallets |
| didit-build-workflows | Edit workflows (branches, document rules), build them from the organization's regulations, publish, and industry starting points |
| didit-reports | Analytics, credit balance, plan, billing details and receipts, and exports |
| didit-workspace-admin | Members and roles, webhooks and resending missed deliveries, lists, branding, questionnaires |

Checked on 2026-12-01 against the server release v5.1.91, as a customer account (organization owner): `https://mcp.didit.me/mcp/claude`, the endpoint this plugin connects to in Claude, lists 262 tools to a signed-in person (139 read, 86 write, 37 destructive). That is the full catalog of 280 without the 18 Travel Rule tools that change data, so Travel Rule work is read-only there. In Codex and Cursor the plugin connects to `https://mcp.didit.me/mcp`, the full catalog. `?toolsets=core` lists 29 and `read_only=true` lists 139. The `evals/` folder holds cases for `claude plugin eval`, with mocked tool results, so no real account is needed to run them.

## Tested

Run end to end on the live server on 2026-11-18 with this plugin in Claude Code, signed in to a test organization:

- Read the organizations and applications, listed sessions, read analytics and the credit balance, listed members, listed webhooks, rules and lists, and read the company registry catalog.
- Listing webhooks without an application when the organization has several: the server refused and named the applications, and the assistant asked which one.
- A full sandbox flow: created a workflow, created a session, simulated an Approved result and read the decision, with no tool errors.
- A read-only connection refused to create a session, as it should.
- An application named "Sandbox" turned out to be live. The skills read sandbox or live from the context result, never from the application's name.

## What this plugin does on your machine and where data goes

- The plugin runs no code on your machine. It has no hooks, no scripts and no executable binaries (the only binary file is the icon image), and it sends nothing by itself.
- It contains text instructions (the skills) and one entry that points your client at Didit's hosted server (`https://mcp.didit.me/mcp/claude` in Claude, `https://mcp.didit.me/mcp` in Codex and Cursor).
- When you ask for something, the assistant calls the Didit MCP server over HTTPS as you, after you sign in with OAuth ("Log in with Didit"). It acts with the permissions of your role. The list is the same for every role; a call your role does not allow is refused, with the missing permission in the error. You sign in with OAuth, so the plugin never asks for your Didit password or an API key.
- It reads data from your Didit account and writes back only the changes you approve.
- Verification sessions, standalone checks, transactions and wallet screening: in a live application this can use your Didit credits. Sandbox applications are free to test in. The skills tell the assistant to say so and wait for your agreement before running anything billable in a live application. See https://didit.me/pricing.

## Requirements

- A Didit account. Create one at https://business.didit.me.
- A client that supports remote MCP servers with OAuth (Claude Code, claude.ai, Cowork, Codex or Cursor).

## Shorter tool list (optional)

The plugins share one connection with any other Didit plugin or connector. For a shorter tool list, connect the `didit` server yourself to the URL for your plugin. These URLs are on the Claude directory endpoint, so they also leave out the Travel Rule tools that change data: in Codex and Cursor, add the same `?toolsets=` to `https://mcp.didit.me/mcp` instead when you need those.

| Plugin | Shorter connection |
|---|---|
| `didit` | `https://mcp.didit.me/mcp/claude?toolsets=core` |
| `didit-transaction-monitoring` | `https://mcp.didit.me/mcp/claude?toolsets=core,transactions,cases,investigator,webhooks` |
| `didit-user-management` | `https://mcp.didit.me/mcp/claude?toolsets=core,vendors,lists,account` |
| `didit-authentication` | `https://mcp.didit.me/mcp/claude?toolsets=core,docs` |

`core` includes `didit_context_get` and `didit_docs_search`. When a shorter list leaves tools out, the discovery tools can still reach them. Add `read_only=true` to restrict the connection to read-only tools. The skills tell the assistant what changes on such a connection.

## Disconnect

- Claude Code: `/mcp`, select `didit`, and clear the authentication, or uninstall with `/plugin uninstall didit`.
- claude.ai and Cowork: disconnect "didit" on the plugin's Connectors tab, or remove the plugin.
- Codex: `codex plugin remove didit`.

## Support, privacy and terms

- Support: https://help.didit.me
- Documentation: https://docs.didit.me/integration/mcp/overview
- Privacy policy: https://didit.me/terms/privacy-policy
- Terms of service: https://didit.me/terms

## Building an integration instead?

This plugin is for working in your Didit account from chat. Developers who write backend code against the Didit REST API with an API key should use the `didit-api` plugin from the same marketplace, or the skills in the `skills/` folder of github.com/didit-protocol/skills.

## License

MIT. See `LICENSE`.
