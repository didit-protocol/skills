# Didit Authentication plugin

For developers adding Didit end-user sign-in (hosted pages, passkeys, codes, social sign-in and organization SSO) to their own app. Didit Authentication signs your customers into your application; it is separate from signing into the Didit console and from identity verification.

This plugin provides guidance and documentation search, and uses the Didit MCP server's Authentication setup tools to read an application's setup and turn sign-in methods on and off (with Didit's test provider apps on a sandbox application). It can also change the redirect URLs, allowed origins, session, password and sign-up settings, sign-in protection, identity checks at sign-up and step-up (including a selfie), and the custom sign-in domain, each after you agree. Turning Authentication itself on for an application stays in the Didit console. The plugin's four skills help the assistant plan the integration and write code from the current Didit documentation, which it searches with `didit_docs_search`, and find your application with `didit_context_get`. Authentication is new, so the skills tell the assistant to check the current documentation page before writing code.

## Which Didit plugin should I install?

| Plugin | Install it if you want |
|---|---|
| `didit` | Everything: verification, review, checks, KYB, transaction monitoring, reports and workspace admin |
| `didit-transaction-monitoring` | Just transaction monitoring: transactions, rules, wallet screening, alerts, cases and the AI Investigator |
| `didit-user-management` | Just the people and companies you verify, your lists, and your workspace team and API keys |
| `didit-authentication` | Guidance for adding Didit end-user sign-in to your own app (not part of `didit`) |

You can install `didit` on its own or a focused plugin alongside it; they share the same `didit` server, so you keep a single connection. Their skill names differ, so nothing conflicts.

## Install

**Claude Code** (2.1.275 or later):

```
/plugin install didit-authentication --marketplace didit-protocol/skills
```

Or add the marketplace first, then install:

```
/plugin marketplace add didit-protocol/skills
/plugin install didit-authentication@didit
```

Then run `/mcp` and sign in to the `didit` server.

**claude.ai and Cowork** (manual marketplace; directory listing pending): open Customize, then Plugins, add the marketplace `didit-protocol/skills`, install Didit Authentication, then connect "didit" on the plugin's Connectors tab.

**Codex:**

```
codex plugin marketplace add didit-protocol/skills
codex plugin add didit-authentication@didit
```

**Cursor:** use this folder's `.cursor-plugin/plugin.json`.

Installed the `didit` plugin too? Keep it: all four Didit plugins use the same server name, `didit`, and the same URL per client, so your client keeps one connection. Added the Didit server by hand? In Claude the plugins use `https://mcp.didit.me/mcp/claude`, the server of Didit's Claude directory listing. If you added Didit by hand with the plain `https://mcp.didit.me/mcp` URL, remove that entry so Claude keeps one Didit server whose tools match the skills. If you added it on purpose with `read_only=true`, keep your entry and turn off the plugin's `didit` server in `/mcp` instead, so you keep read-only access. A toolset entry on the plain URL without `read_only=true` (`https://mcp.didit.me/mcp?toolsets=...`) only shortens the visible list on the full server, where every other tool stays reachable through discovery: remove it in Claude like the plain one. An entry that also has `read_only=true` is the read-only case above: keep it and turn off the plugin's `didit` server. In Codex and Cursor the plugins use `https://mcp.didit.me/mcp`: a hand-added entry with that URL can stay.

## Skills

| Skill | Use it to |
|---|---|
| didit-auth-start | Learn what Didit Authentication is, how it links to verification and monitoring, what this plugin can and cannot do |
| didit-auth-sign-in-methods | Choose sign-in methods, MFA, password reset, sign-up policy |
| didit-auth-integrate | Hosted flow with PKCE, code exchange, token validation as the docs specify, refresh, sign-out |
| didit-auth-events | Sign-in timeline, auth webhooks, event rules, linking sign-in risk to other products |

Checked on 2026-12-01 against the server release v5.1.91, as a customer account (organization owner): `https://mcp.didit.me/mcp/claude`, the endpoint this plugin connects to in Claude, lists 262 tools to a signed-in person (139 read, 86 write, 37 destructive). That is the full catalog of 280 without the 18 Travel Rule tools that change data, so Travel Rule work is read-only there. In Codex and Cursor the plugin connects to `https://mcp.didit.me/mcp`, the full catalog. `?toolsets=core` lists 29 and `read_only=true` lists 139. The `evals/` folder holds cases for `claude plugin eval`, with mocked tool results, so no real account is needed to run them.

## What this plugin does on your machine and where data goes

- The plugin runs no code on your machine. It has no hooks, no scripts and no executable binaries (the only binary file is the icon image), and it sends nothing by itself.
- It contains text instructions (the skills) and one entry that points your client at Didit's hosted server (`https://mcp.didit.me/mcp/claude` in Claude, `https://mcp.didit.me/mcp` in Codex and Cursor).
- When you ask for something, the assistant calls the Didit MCP server over HTTPS as you, after you sign in with OAuth ("Log in with Didit"). It acts with the permissions of your role. The list is the same for every role; a call your role does not allow is refused, with the missing permission in the error. You sign in with OAuth, so the plugin never asks for your Didit password or an API key.
- It reads data from your Didit account and writes back only the changes you approve.
- Authentication is billed per monthly active user. Nothing in this plugin triggers that billing. See https://didit.me/pricing.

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

- Claude Code: `/mcp`, select `didit`, and clear the authentication, or uninstall with `/plugin uninstall didit-authentication`.
- claude.ai and Cowork: disconnect "didit" on the plugin's Connectors tab, or remove the plugin.
- Codex: `codex plugin remove didit-authentication`.

## Support, privacy and terms

- Support: https://help.didit.me
- Documentation: https://docs.didit.me/authentication/overview
- Privacy policy: https://didit.me/terms/privacy-policy
- Terms of service: https://didit.me/terms

## License

MIT. See `LICENSE`.
