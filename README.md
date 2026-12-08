<p align="center">
  <strong>didit-protocol/skills</strong><br>
  <em>Official AI Agent Skills for the Didit Identity Verification Platform</em>
</p>

<p align="center">
  <a href="https://didit.me">didit.me</a> · <a href="https://docs.didit.me">API Docs</a> · <a href="https://business.didit.me">Business Console</a> · <a href="https://agentskills.io">Agent Skills Standard</a>
</p>

---

20 skills that teach AI agents how to call the Didit REST API: account registration, identity verification, KYC workflows, AML screening, biometric checks, fraud checks, transaction and event monitoring, cases, fraud networks, SDK integration, billing and user management. Works with **Cursor**, **Claude Code**, **Codex**, **OpenCode**, and any agent that supports the [Agent Skills](https://agentskills.io/) standard.

To work in your Didit account from chat instead (no API key needed; you sign in with OAuth), install the [`didit` plugin](#use-didit-from-claude-codex-or-cursor-plugin): the hosted MCP server plus 9 skills.

## What's Inside

| Skill | v | What it does |
|---|---|---|
| [**didit-verification-management**](skills/didit-verification-management/) | 5.2.0 | **The hub**: account setup, API keys, sessions, bulk imports, workflows, questionnaires, users (KYC), businesses (KYB), billing, customization, lists (block/allow), webhook destinations and signatures. |
| [**didit-kyc-onboarding**](skills/didit-kyc-onboarding/) | 1.3.0 | **KYC recipe**: creates a KYC workflow and a session for full identity verification (ID scan, selfie, face match) and reads the decision. |
| [**didit-id-document-verification**](skills/didit-id-document-verification/) | 1.4.0 | Verifies passports, ID cards and driver's licenses (OCR, MRZ, document liveness) and runs digital ID wallet verifications. |
| [**didit-liveness-detection**](skills/didit-liveness-detection/) | 1.4.0 | Detects liveness from a single selfie. Anti-spoofing for print, screen and mask attacks. |
| [**didit-face-match**](skills/didit-face-match/) | 1.6.0 | Compares two faces and returns a similarity score (0-100). Selfie-to-document matching. |
| [**didit-face-search**](skills/didit-face-search/) | 1.4.0 | Searches a face against every face enrolled in your application. 1:N deduplication and blocklist checks. |
| [**didit-biometric-age-estimation**](skills/didit-biometric-age-estimation/) | 1.3.0 | Estimates age from a selfie with a built-in liveness check. Decline thresholds for age-gated services. |
| [**didit-email-verification**](skills/didit-email-verification/) | 1.4.0 | Verifies email addresses with a one-time code and scores email risk (breached, disposable, undeliverable). |
| [**didit-phone-verification**](skills/didit-phone-verification/) | 1.5.0 | Verifies phone numbers by SMS, WhatsApp, Telegram, RCS, Viber, Zalo or voice code and scores phone risk. |
| [**didit-aml-screening**](skills/didit-aml-screening/) | 1.4.0 | Screens people and companies against sanctions, PEP and adverse media lists. Match and risk scores, hit review, ongoing monitoring. |
| [**didit-proof-of-address**](skills/didit-proof-of-address/) | 1.4.0 | Verifies utility bills, bank statements and government letters. Address extraction, geocoding, name and age checks. |
| [**didit-database-validation**](skills/didit-database-validation/) | 1.4.0 | Validates identity data against government and official databases with 122 live services in 45 countries, plus a global group. |
| [**didit-document-ai**](skills/didit-document-ai/) | 1.1.0 | Extracts structured data from any document (invoices, contracts, certificates) with Document AI. |
| [**didit-transaction-monitoring**](skills/didit-transaction-monitoring/) | 1.2.0 | Transaction monitoring (KYT), rules, crypto wallet screening and the FATF and EU Travel Rule (TFR). |
| [**didit-event-monitoring**](skills/didit-event-monitoring/) | 1.1.0 | Sends account and device events (logins, sessions, bonuses, payments) from your backend or the user's device and scores them with rules. |
| [**didit-fraud-check**](skills/didit-fraud-check/) | 1.1.0 | Scores a person's email, phone, IP and documents in one call, shows links to other users and returns a recommendation. Also covers standalone IP risk. |
| [**didit-case-management**](skills/didit-case-management/) | 1.1.0 | Review cases: create, assign, resolve, 4-eyes approval, notes, blueprints, and regulatory reports (SAR, STR and others). |
| [**didit-fraud-networks**](skills/didit-fraud-networks/) | 1.1.0 | Fraud networks: clusters of users and businesses that share devices, IPs, faces, documents, phones, emails or addresses. |
| [**didit-sdk-integration**](skills/didit-sdk-integration/) | 1.2.0 | Three-product integration prompt covering Identity verification, Transaction monitoring and end-user Authentication, plus web and native verification, transactions and device events. |
| [**didit-mcp-server**](skills/didit-mcp-server/) | 1.2.1 | Connects AI assistants to Didit through the hosted MCP server (Claude, ChatGPT, Codex, Cursor, VS Code, Windsurf, Zed), with OAuth or an application API key. |

> **Naming convention:** skill names use the domain terms people actually search for (`face-match`, `proof-of-address`, `aml-screening`, `kyc-onboarding`), in lowercase kebab-case with a `didit-` prefix. Every skill that uses an API key includes a **Getting Started** section for account creation and credits.

If you are integrating more than one product, start with the [three-product integration prompt](skills/didit-sdk-integration/SKILL.md#three-product-integration-prompt). It keeps credentials and decisions separate and links the person across products through a `vendor_data` value that your own server controls. Some Authentication features (SDKs, JWT/JWKS, automatic auth events, step-ups) are still being released; check the current docs before you code against them. Skills for dedicated Authentication, electronic signatures and biometric consent are not in the 20-skill catalog yet; they will ship once those APIs are documented.

---

## Zero to Verifying (No Browser Needed)

Agents can go from nothing to a live verification link in **5 API calls**:

```
1. POST /programmatic/register/           → register with your email
2. POST /programmatic/verify-email/        → verify the emailed code, get application.api_key
3. POST /v3/workflows/                     → create a workflow (features array)
4. POST /v3/webhook/destinations/          → register a webhook URL and the events it receives
5. POST /v3/session/                       → create a session → get the verification URL
```

---

## Install

### Use Didit from Claude, Codex or Cursor (plugin)

The `didit` plugin connects your assistant to Didit's hosted MCP server and adds nine skills for working in your Didit account from chat: verification links and decisions, workflow building, the review queue and cases, one-off checks, KYB, transaction monitoring, reports and workspace admin. You sign in with your Didit account (OAuth); no API key is needed. See [plugins/didit](plugins/didit/).

Tool count: 206 tools for a signed-in person on the hosted server as of 2026-11-18 (97 read, 75 write, 34 destructive); 178 on an API key connection; the open-source build lists 167. `?toolsets=core` lists 29 and `read_only=true` lists 97.

Want only one Didit product? Install a focused plugin instead. All of them use the same `didit` server, so installing several keeps one connection.

| Plugin | What it covers | Install (Claude Code 2.1.275+) |
|---|---|---|
| [`didit`](plugins/didit/) | Everything in your Didit account | `/plugin install didit --marketplace didit-protocol/skills` |
| [`didit-transaction-monitoring`](plugins/didit-transaction-monitoring/) | Transactions, rules, wallet screening, Travel Rule, alerts, cases, AI Investigator | `/plugin install didit-transaction-monitoring --marketplace didit-protocol/skills` |
| [`didit-user-management`](plugins/didit-user-management/) | People and companies you verify, lists, team and API keys | `/plugin install didit-user-management --marketplace didit-protocol/skills` |
| [`didit-authentication`](plugins/didit-authentication/) | Add Didit end-user sign-in to your app and set up its sign-in methods with the MCP tools | `/plugin install didit-authentication --marketplace didit-protocol/skills` |
| `didit-api` | Developer skills for the REST API (below) | `/plugin install didit-api --marketplace didit-protocol/skills` |

After installing any of the four MCP plugins (`didit`, `didit-transaction-monitoring`, `didit-user-management`, `didit-authentication`), run `/mcp` to sign in to the `didit` server. `didit-api` uses no MCP server.

- **claude.ai and Cowork** (manual marketplace; directory listing pending): Customize > Plugins > Add marketplace `didit-protocol/skills`, install the plugin, then connect "didit" on the plugin's Connectors tab.
- **Codex:** `codex plugin marketplace add didit-protocol/skills` then `codex plugin add <name>@didit`, where `<name>` is one of the four MCP plugins. `didit-api` is listed for Claude only.
- **Cursor:** install the Cursor plugin from [github.com/didit-protocol/mcp](https://github.com/didit-protocol/mcp), or point Cursor at the `.cursor-plugin/plugin.json` file inside the plugin folder.

Already added the Didit server by hand (custom connector or `claude mcp add`)? In Claude the plugins use `https://mcp.didit.me/mcp/claude`, the server of Didit's Claude directory listing. If you added Didit by hand with the plain `https://mcp.didit.me/mcp` URL, remove that entry so Claude keeps one Didit server whose tools match the skills. If you added it on purpose with `read_only=true`, keep your entry and turn off the plugin's `didit` server in `/mcp` instead, so you keep read-only access. A toolset entry on the plain URL without `read_only=true` (`https://mcp.didit.me/mcp?toolsets=...`) only shortens the visible list on the full server, where every other tool stays reachable through discovery: remove it in Claude like the plain one. An entry that also has `read_only=true` is the read-only case above: keep it and turn off the plugin's `didit` server. In Codex and Cursor the plugins use `https://mcp.didit.me/mcp`: a hand-added entry with that URL can stay.

### Developer skills for the REST API

The 20 skills below teach agents to integrate the Didit REST API with an API key.

#### Claude Code plugin (recommended)

```
/plugin install didit-api --marketplace didit-protocol/skills
```

Or, with the marketplace already added: `/plugin install didit-api@didit`.

#### Other install options

##### Option 1: the skills CLI

If you use the open-source [skills CLI](https://skills.sh), add `didit-protocol/skills` as the source and pick all skills or a single one (for example `didit-face-match`). It auto-detects Cursor, Claude Code, Codex and OpenCode and installs to the right directory; see its documentation for the command.

##### Option 2: clone the repository

```bash
git clone https://github.com/didit-protocol/skills.git
```

Copy the skills you need from `skills/` into your agent's skill directory.

##### Option 3: copy the files manually

Copy the entire `skills/<name>/` folder, including `SKILL.md` and `scripts/`, into your agent's skill directory. If you copy a skill folder, copy its `scripts/` helpers with it, because the skill's instructions reference them.

---

## Setup

### Option A: Programmatic Registration (recommended for agents)

No console needed: agents can register themselves.

```bash
# 1. Register
curl -X POST https://apx.didit.me/auth/v2/programmatic/register/ \
  -H "Content-Type: application/json" \
  -d '{"email": "you@yourdomain.com", "password": "<your-password>"}'

# 2. Check your email for the 6-character code, then verify
curl -X POST https://apx.didit.me/auth/v2/programmatic/verify-email/ \
  -H "Content-Type: application/json" \
  -d '{"email": "you@yourdomain.com", "code": "A3K9F2"}'
# → the API key is in the response at application.api_key

export DIDIT_API_KEY="the_api_key_from_response"
```

### Option B: Business Console

1. **Get an API key** in the [Didit Business Console](https://business.didit.me) under **Developers > API keys**. Use the primary secret or create a named key with only the access the agent needs.
2. **Set the environment variable:**

```bash
export DIDIT_API_KEY="your_api_key"
```

3. **(Optional)** For webhook verification, keep the destination's signing secret (`secret_shared_key`, returned when you create the destination and by `GET /v3/webhook/destinations/{id}/`):

```bash
export DIDIT_WEBHOOK_SECRET="your_secret"
```

4. **Talk to your agent.** Once skills are installed, just ask naturally:

> "Register a Didit account for me"
> "Create a KYC workflow with ID scan and liveness"
> "Create a verification session for this user"
> "Check my credit balance"
> "Screen John Smith against AML databases"
> "Add the Didit web SDK to my checkout page"

### Option C: MCP server

To let an AI assistant work in your Didit account as you (no API key), connect the hosted MCP server at `https://mcp.didit.me/mcp`. See the [**didit-mcp-server**](skills/didit-mcp-server/) skill.

---

## API Endpoints Covered

| Category | Skill | Endpoints |
|---|---|---|
| Account Setup | `didit-verification-management` | `POST /programmatic/register/`, `POST /programmatic/verify-email/`, `POST /programmatic/resend-otp/`, `POST /programmatic/login/`, `GET /organizations/me/`, `GET`+`POST /organizations/me/{org_id}/applications/`, `GET`+`PATCH /organizations/me/{org_id}/applications/{app_id}/` |
| KYC Flow | `didit-kyc-onboarding` | `POST /v3/workflows/` (features array), `POST /v3/session/`, `GET /v3/session/{id}/decision/`, `PATCH /v3/session/{id}/update-status/` |
| Workflows | `didit-verification-management` | `GET`+`POST /v3/workflows/`, `GET`+`PATCH`+`DELETE /v3/workflows/{id}/` |
| Sessions | `didit-verification-management` | `POST /v3/session/`, `GET /v3/session/{id}/decision/`, `GET /v3/sessions/`, `DELETE /v3/session/{id}/delete/`, `POST /v3/sessions/delete/`, `GET /v3/sessions/delete/{job_id}/`, `PATCH /v3/session/{id}/update-status/`, `PATCH /v3/session/{id}/features/{node_id}/update-status/`, `POST /v3/session/{id}/resubmission-preview/`, `PATCH /v3/session/{id}/update-data/`, `PATCH /v3/session/{id}/update-poa-data/`, `PATCH /v3/session/{id}/update-aml-hit-status/`, `PATCH /v3/session/{id}/bulk-update-aml-hit-status/`, `GET /v3/session/{id}/generate-pdf/`, `POST /v3/session/{id}/share/`, `POST /v3/session/import-shared/`, `GET`+`POST /v3/sessions/{id}/reviews/` |
| Bulk Import | `didit-verification-management` | `POST /v3/session/imports/`, `GET /v3/session/imports/template/`, `GET /v3/session/imports/{id}/`, `GET /v3/session/imports/{id}/errors/` |
| Lists (block/allow/custom) | `didit-verification-management` | `GET`+`POST /v3/lists/`, `GET`+`PATCH`+`DELETE /v3/lists/{id}/`, `GET`+`POST /v3/lists/{id}/entries/`, `POST /v3/lists/{id}/entries/face-upload/`, `DELETE /v3/lists/{id}/entries/{entry}/` |
| Questionnaires | `didit-verification-management` | `GET`+`POST /v3/questionnaires/`, `GET`+`PATCH`+`DELETE /v3/questionnaires/{id}/` |
| Users (KYC) | `didit-verification-management` | `GET /v3/users/`, `POST /v3/users/create/`, `GET`+`PATCH /v3/users/{vendor_data}/`, `PATCH /v3/users/{vendor_data}/update-status/`, `GET /v3/users/{vendor_data}/generate-pdf/`, `POST /v3/users/delete/`, `POST /v3/users/aml-monitoring/`, `GET /v3/aml-monitoring/jobs/{job_id}/`, `/v3/biometric-templates/` |
| Businesses (KYB) | `didit-verification-management` | `GET /v3/businesses/`, `POST /v3/businesses/create/`, `GET`+`PATCH /v3/businesses/{vendor_data}/`, `PATCH /v3/businesses/{vendor_data}/update-status/`, `POST /v3/businesses/delete/`, `POST /v3/businesses/aml-monitoring/`, `POST /v3/kyb/search/`, `POST /v3/kyb/select/`, `POST /v3/kyb/shareholders/`, `POST /v3/kyb/ubo/` |
| Billing | `didit-verification-management` | `GET /v3/billing/balance/`, `POST /v3/billing/top-up/` |
| Customization | `didit-verification-management` | `GET`+`PATCH /v3/customization/` |
| Webhook Destinations | `didit-verification-management` | `GET`+`POST /v3/webhook/destinations/`, `GET`+`PATCH`+`DELETE /v3/webhook/destinations/{id}/` |
| ID Verification | `didit-id-document-verification` | `POST /v3/id-verification/`, `GET /v3/id-verification/wallets/`, `POST /v3/id-verification/wallets/{slug}/`, `GET /v3/id-verification/wallets/verifications/{request_id}/` (+ `poll/`, `cancel/`) |
| Liveness | `didit-liveness-detection` | `POST /v3/passive-liveness/` |
| Face Match | `didit-face-match` | `POST /v3/face-match/` |
| Face Search | `didit-face-search` | `POST /v3/face-search/` |
| Age Estimation | `didit-biometric-age-estimation` | `POST /v3/age-estimation/` |
| Email | `didit-email-verification` | `POST /v3/email/send/`, `POST /v3/email/check/`, `POST /v3/email/risk/` |
| Phone | `didit-phone-verification` | `POST /v3/phone/send/`, `POST /v3/phone/check/`, `POST /v3/phone/risk/` |
| AML | `didit-aml-screening` | `POST /v3/aml/`, `PATCH /v3/session/{id}/update-aml-hit-status/`, `PATCH /v3/session/{id}/bulk-update-aml-hit-status/` |
| Proof of Address | `didit-proof-of-address` | `POST /v3/poa/` |
| Database Validation | `didit-database-validation` | `POST /v3/database-validation/` |
| Document AI | `didit-document-ai` | `POST /v3/document-ai/` |
| Transactions | `didit-transaction-monitoring` | `GET`+`POST /v3/transactions/`, `GET /v3/transactions/{uuid}/`, `POST /v3/transactions/sdk-token/`, `/v3/transactions/rules/` (CRUD, `library/`, `install/`, `backtest/`), `POST /v3/wallet-screening/`, `POST /v3/wallet-screening/pdf/`, `PATCH /v3/transactions/{uuid}/travel-rule/` (+ `ownership/`), `/v3/travel-rule/` (settings, wallet addresses, VASPs, widget, inbound) |
| Events | `didit-event-monitoring` | `GET`+`POST /v3/events/`, `POST /v3/events/batch/`, `GET /v3/events/{uuid}/`, `GET /v3/events/subjects/{vendor_data}/`, `DELETE /v3/events/{uuid}/delete/`, `POST /v3/events/sdk-token/`, `POST /v1/events/`, `POST /v1/events/batch/` |
| Fraud Check | `didit-fraud-check` | `POST /v3/fraud/checks/`, `POST /v3/fraud/checks/plan/`, `GET /v3/fraud/checks/{check_id}/`, `POST /v3/ip/risk/` |
| Cases | `didit-case-management` | `/v3/organization/{org}/application/{app}/cases/` (list, create, update, assign, transfer, escalate, resolve, reopen, approvals, notes, links, checklist, bulk, statistics), `.../cases/blueprints/`, `.../report-templates/`, `.../regulatory-reports/` |
| Fraud Networks | `didit-fraud-networks` | `/v3/organization/{org}/application/{app}/networks/` (list, get, graph, members, signals, timeline, map, report) and `.../{sessions,users,businesses,transactions}/{id}/networks/` |
| SDK clients | `didit-sdk-integration` | `POST /v1/transactions/` (`X-Transaction-Token`), `POST /v1/events/` (`X-Monitoring-Token`) |

**130 endpoint paths** across the platform, most with several methods.

---

## Testing

Offline checks (format, README, scripts, publication filters, code examples, webhook signatures). Python and Git are required; no key is needed:

```bash
python3 tests/test_skill_structure.py
```

Live checks against the real API (a sandbox application key is recommended; some calls are billed on live applications):

```bash
export DIDIT_API_KEY="your_key"
export DIDIT_WORKFLOW_ID="your_workflow_id"     # optional
export DIDIT_ORG_ID="your_organization_id"      # optional, enables case and network checks
export DIDIT_APP_ID="your_application_id"       # optional, enables case and network checks
python3 tests/test_all_skills.py
```

Each live check passes only when the endpoint answers with the documented status code and JSON fields.

---

## Repo Structure

```
.claude-plugin/marketplace.json      ← Claude marketplace "didit": didit, the three focused plugins, didit-api
.agents/plugins/marketplace.json     ← Codex marketplace "didit": didit and the three focused plugins
plugins/didit-transaction-monitoring/ ← focused plugin: 7 skills (didit-tm-*), same MCP server
plugins/didit-user-management/       ← focused plugin: 5 skills (didit-users-*), same MCP server
plugins/didit-authentication/        ← focused plugin: 4 guidance skills (didit-auth-*), same MCP server
plugins/didit/                       ← the didit plugin: hosted MCP server + 9 skills
├── .claude-plugin/plugin.json        (also .codex-plugin/ and .cursor-plugin/)
├── .mcp.json                         https://mcp.didit.me/mcp/claude (Claude)
├── .mcp.full.json                    https://mcp.didit.me/mcp (Codex, Cursor)
├── skills/                           didit-connect, didit-verify-people, didit-review-queue, didit-run-checks,
│                                     didit-verify-businesses, didit-monitor-transactions, didit-reports, didit-workspace-admin
└── tests/                            tool-catalog.json (MCP tool snapshot) + prompts.md; every plugin also has evals/
skills/                              ← 20 skills (1 hub + 1 KYC recipe + 18 product skills)
├── didit-verification-management/    SKILL.md + scripts/{setup_account,manage_workflows,create_session}.py
├── didit-kyc-onboarding/             SKILL.md + scripts/run_kyc.py
├── didit-id-document-verification/   SKILL.md + scripts/verify_id.py
├── didit-liveness-detection/         SKILL.md + scripts/check_liveness.py
├── didit-face-match/                 SKILL.md + scripts/match_faces.py
├── didit-face-search/                SKILL.md + scripts/search_faces.py
├── didit-biometric-age-estimation/   SKILL.md + scripts/estimate_age.py
├── didit-email-verification/         SKILL.md + scripts/verify_email.py
├── didit-phone-verification/         SKILL.md + scripts/verify_phone.py
├── didit-aml-screening/              SKILL.md + scripts/screen_aml.py
├── didit-proof-of-address/           SKILL.md + scripts/verify_address.py
├── didit-database-validation/        SKILL.md + scripts/validate_database.py
├── didit-document-ai/                SKILL.md + scripts/extract_document.py
├── didit-transaction-monitoring/     SKILL.md + scripts/submit_transaction.py
├── didit-event-monitoring/           SKILL.md + scripts/send_event.py
├── didit-fraud-check/                SKILL.md + scripts/run_fraud_check.py
├── didit-case-management/            SKILL.md + scripts/manage_cases.py
├── didit-fraud-networks/             SKILL.md + scripts/list_networks.py
├── didit-sdk-integration/            SKILL.md + scripts/mint_sdk_tokens.py
└── didit-mcp-server/                 SKILL.md
tests/test_skill_structure.py        ← offline checks
tests/test_plugin_bundle.py          ← offline checks of every plugin under plugins/
tests/test_all_skills.py             ← live endpoint checks
```

Each `SKILL.md` follows the **three-tier information architecture**:

1. **Metadata (always loaded):** Domain-term name + trigger-based description in YAML frontmatter (~100 tokens)
2. **Skill body (loaded on invocation):** Full API documentation, examples, and workflows
3. **Scripts (lazy loaded):** Python CLI utilities referenced by the skill body

```yaml
---
name: didit-verification-management
description: >
  Full Didit identity verification platform management...
version: 5.2.0
metadata:
  openclaw:
    requires:
      env: []
    primaryEnv: DIDIT_API_KEY
    emoji: "🛡️"
    homepage: https://docs.didit.me
---
```

---

## Contributing

1. Fork the repo
2. Update or add a skill in `skills/`
3. Run `python3 tests/test_skill_structure.py`, and `python3 tests/test_all_skills.py` with a sandbox key
4. Open a PR

The `name-guard` check does not run on a pull request from a fork and shows as failed there.
A maintainer reads the change and pushes it from a branch of this repository, where the check runs.

---

## ClawHub publication handoff

Publication is a human step. The seven SK1 additions below still need ClawHub publication; this repository change prepares their bundles and does not publish them.

| Skill | Prepared version | Required helper |
|---|---|---|
| `didit-case-management` | 1.0.0 | `scripts/manage_cases.py` |
| `didit-document-ai` | 1.0.0 | `scripts/extract_document.py` |
| `didit-event-monitoring` | 1.0.0 | `scripts/send_event.py` |
| `didit-fraud-check` | 1.0.0 | `scripts/run_fraud_check.py` |
| `didit-fraud-networks` | 1.0.0 | `scripts/list_networks.py` |
| `didit-mcp-server` | 1.0.0 | None |
| `didit-sdk-integration` | 1.1.0 | `scripts/mint_sdk_tokens.py` |

Before publishing, check the registry's existing version for each skill and choose an unused version if necessary. Previously published skills affected by the script exclusion also need corrected bundles.

Stage each complete skill folder in a clean temporary directory. Include the repository `.gitignore` and `.clawhubignore` at that folder's root, appending any skill-local rules to the matching policy file. ClawHub reads these files from the publication folder; it does not inherit the repository's filters when publishing a nested skill directly. Keep `scripts/` included and exclude credentials, caches and development files. See the [ClawHub skill format](https://github.com/openclaw/clawhub/blob/main/docs/skill-format.md).

Run the offline checks above, inspect the staged file list and confirm every referenced helper is present. Publish each staged skill folder individually, using its name and reviewed version, only when the human publisher is ready. After publication, install into an empty directory and verify `SKILL.md`, the helper files and their `--help` commands before announcing availability.

---

## License

MIT, see [LICENSE](LICENSE).
