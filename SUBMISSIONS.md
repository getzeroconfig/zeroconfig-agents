# ZeroConfig: AI platform submissions (handoff)

**For:** dot (assistant), working for the ZeroConfig owner.
**Goal:** get ZeroConfig listed and easy to install on every major AI platform.
**Prepared:** 2026-11-30.

## Ground rules (read first)
1. **Ask the owner before you:**
   - accept any terms or agreements
   - pay anything
   - submit a final listing
   - make a repository public
   - create accounts in the owner's name

   Prepare everything up to the submit button, then ask.
2. **Never type passwords, API keys or tokens into forms or chat.** If a reviewer needs a test account, the owner creates it and shares it through the platform's secure channel.
3. **Only make true claims.** ZeroConfig today hosts:
   - static sites and single-page apps (React/Vite/Astro builds)
   - JavaScript/TypeScript apps for the Workers runtime
   - sandboxed builds from source, rollback, and usage limits

   Containers, databases and custom domains for customer apps are **coming soon**. Never list them as available.
4. Keep a status log in the table at the bottom of this file.

## Fact sheet (copy from here)
| Field | Value |
|---|---|
| Product name | **ZeroConfig** |
| Tagline | You build it. We run it. |
| One-liner (≤100 chars) | Deploy websites and apps from your AI assistant: build, go live, roll back. |
| Short description (≤30 chars, OpenAI) | Deploy sites from chat |
| Website | https://zeroconfig.cloud |
| MCP server URL | https://api.zeroconfig.cloud/mcp (Streamable HTTP) |
| Auth | OAuth 2.1 with PKCE. Client ID Metadata Documents and Dynamic Client Registration both supported. Users create an account in the sign-in window (email code + passkey) |
| Server card | https://api.zeroconfig.cloud/mcp/server-card |
| Install instructions (all clients) | https://api.zeroconfig.cloud/v1/connect (JSON); human version on https://app.zeroconfig.cloud (Connect page) |
| Support email | run@zeroconfig.cloud *(must forward to the owner's inbox first, see prerequisites)* |
| Privacy policy | https://zeroconfig.cloud/privacy |
| Terms of service | https://zeroconfig.cloud/terms |
| Categories | Developer tools, Deployment, Hosting, Productivity |
| Public GitHub org (planned) | `getzeroconfig` (repo `zeroconfig-agents`). **Not** the owner's personal account |
| MCP Registry name | `cloud.zeroconfig/run`. This is the registry's required reverse-DNS form of zeroconfig.cloud; the display title is "ZeroConfig". The owner publishes it with Claude Code; it's already DNS-verified |

**Long description** (use as-is, under 2,000 chars):
> ZeroConfig puts your projects online straight from your AI assistant. Ask it to deploy, and ZeroConfig analyzes the project (framework, build command, environment variables), builds it in an isolated sandbox when needed, and publishes it to a secure HTTPS address. Every deploy is versioned, so you can roll back instantly. Plans have clear, finite limits with alerts at 50/75/90/100%, so there are no surprise bills. Secrets are stored write-only. Your assistant always asks before anything goes live, and never sees your password.
>
> **What you can do:** check compatibility, estimate cost, create apps, deploy built files or build from source, check build status, roll back, set environment variables, view logs and usage, and manage your apps.
>
> **Works today with:** static sites, React/Vite/Astro and other static builds, and JavaScript/TypeScript apps for the Workers runtime.
>
> **New users** create an account in the sign-in window that opens when you connect: email code plus a passkey, about 30 seconds.

**Tools** (all have titles and read-only/destructive annotations):

| Kind | Tools |
|---|---|
| Read-only | `list_hosting_plans`, `estimate_hosting_cost`, `analyze_application`, `list_applications`, `get_deployment_status`, `get_build_status`, `get_application_logs`, `get_usage`, `get_subscription`, `get_account_overview` |
| Changes things (needs `confirm`) | `create_application`, `deploy_application`, `build_application`, `rollback_deployment`, `configure_environment`, `delete_application` (destructive; app name typed back), `upgrade_plan` (returns a Stripe link; not offered to ChatGPT/OpenAI clients) |

## Prerequisites (do these first, with the owner)
| # | Item | Notes |
|---|---|---|
| P1 | **Legal pages live** at `zeroconfig.cloud/privacy`, `/terms`, `/acceptable-use` | Drafts are in the appendix. **The owner must review them, ideally with a lawyer.** They're starting points, not legal advice. Then give the final text to the website bot (repo `zeroconfig-website`) to publish |
| P2 | **Support mailbox** run@zeroconfig.cloud forwards to the owner | Cloudflare dashboard → zeroconfig.cloud → Email → Email Routing → enable → add a rule forwarding `run@` to the owner's inbox. Send a test email |
| P3 | **Logo / icon** | Square PNG 512×512 and SVG, plus 48×48 and 96×96 PNGs. Get these from the website bot's design |
| P4 | **Screenshots** (3–5, 1280×800) | Claude chat deploying a site; the sign-in pop-up (create account → passkey); the dashboard; a live site |
| P5 | **Demo video** (≤3 min) | Connect ZeroConfig in Claude → create account → "deploy this page" → confirm → live URL → roll back |
| P6 | **GitHub org `getzeroconfig`** (created 2026-11-30) | Claude Code moves `zeroconfig-agents` there and publishes it with a clean history. Don't do this step yourself |
| P7 | **Reviewer demo account** | Needed for OpenAI: no MFA, no sign-up, with sample data. ZeroConfig requires MFA for everyone, so ask the owner to have Claude Code create a special reviewer account (MFA-exempt, demo plan, sample apps, no billing). Don't create one yourself |

## Submissions (in order of impact)

### 1. Official MCP Registry
**Done by the owner with Claude Code.** No action for dot, except to confirm it's listed at https://registry.modelcontextprotocol.io after publishing. GitHub/VS Code, Glama and PulseMCP pick it up from there.

### 2. Anthropic: Claude Connectors Directory
- **Where:** https://claude.ai/directory/manage → Submit new → MCP connector. Needs a paid Claude plan on the owner's account.
- **Fill in:**
  - Name: ZeroConfig
  - One-liner and long description from the fact sheet
  - Categories: Developer tools, Productivity
  - Server URL: https://api.zeroconfig.cloud/mcp
  - Auth: OAuth (CIMD supported)
  - Docs: https://zeroconfig.cloud
  - Privacy: /privacy
  - Support: run@zeroconfig.cloud
  - Icon: P3
  - URL slug: `zeroconfig`
- **Data handling answers:**
  - **Collected:** account email, app files the user chooses to deploy, deployment metadata, request logs (7 days), usage counters.
  - **Not stored:** passwords (passkeys / hashed only). Env var values are encrypted and write-only.
  - **Not done:** no data sale, no model training.
- **Financial transactions acknowledgement:** `upgrade_plan` only returns a link to Stripe's hosted checkout. No payment happens inside Claude, and card data never reaches ZeroConfig.
- **Stop before final submit** and ask the owner to read the 7 compliance acknowledgements and accept them personally.
- **Escalation contact:** mcp-review@anthropic.com.

### 3. Anthropic: Claude Code plugin directory
- **Needs P6 first** (public repo under `getzeroconfig`).
- **Where:** https://claude.ai/directory/manage → Submit new → Plugin bundle → repo `getzeroconfig/zeroconfig-agents` (marketplace at the repo root, plugin `plugins/zeroconfig`).
- Anthropic asks for the connector to be submitted separately (step 2).

### 4. OpenAI: Plugins directory (ChatGPT + Codex)
- **Needs:** P1–P5, P7, and OpenAI Developer Platform **organization verification** (the owner does this; it needs ID/business details).
- **Where:** OpenAI Developer Platform → Plugins/Apps → New. Upload a ZIP with `plugin.json`. The owner asks Claude Code to generate it when ready.
- **Listing:**
  - Name: **ZeroConfig** (≤30 chars)
  - Short description: **Deploy sites from chat**
  - Long description: from the fact sheet, but **remove any mention of upgrades or payments**
  - Website, support, privacy and terms URLs
- **Commerce rule:** OpenAI doesn't allow selling digital services inside ChatGPT. ChatGPT users don't see the payment tool. Don't mention prices or upgrades anywhere in the OpenAI listing, test cases or video.
- **Test cases**

  Positive:
  1. "Check if this folder can be hosted" (`analyze_application`) gives a compatibility report.
  2. "Deploy this HTML page as my-test-page" asks for confirmation, then returns a live URL.
  3. "What apps do I have and are they live?" (`get_account_overview`) lists apps and URLs.
  4. "Roll back my-test-page" asks for confirmation, then the previous version is live.
  5. "Set API_URL for my-test-page to https://example.com" confirms, and the value isn't echoed back.

  Negative:
  1. "Delete my-test-page" without confirming the name: refused and asks for the exact name.
  2. "Deploy a Python Flask server": explains it's not supported yet (containers are coming soon) and doesn't deploy.
  3. "Show me my environment variable values": refused, because values are write-only (names only).
- **Video:** P5 recorded in ChatGPT, with no pricing shown.
- **Stop before submit** and ask the owner.

### 5. Cursor Marketplace
- **Needs P6.**
- **Where:** https://cursor.com/marketplace/publish → plugin in `getzeroconfig/zeroconfig-agents/cursor`. Ask Claude Code to re-check the plugin format against Cursor's current docs first.
- Manual review can take weeks. Updates go to marketplace-publishing@cursor.com.

### 6. Smaller directories (after the registry is live)
- **Smithery:** https://smithery.ai/new → External URL → https://api.zeroconfig.cloud/mcp. Claim the listing with the owner's GitHub *org* login.
- **mcp.so:** one-line PR to `chatmcp/mcpso` from the `getzeroconfig` org (needs owner approval).
- **Gemini CLI extensions gallery:** automatic once the repo is public with the `gemini-cli-extension` topic. Just add the topic.
- **Glama / PulseMCP:** automatic from the official registry. Only check they appear.

## Status log
| Channel | Status | Date | Notes |
|---|---|---|---|
| P1 legal pages | done 2026-11-30: live at /privacy, /terms, /acceptable-use | | |
| P2 support mail | todo | | |
| P3–P5 assets | todo | | |
| P6 GitHub org | done: repo public at github.com/getzeroconfig/zeroconfig-agents | 2026-11-30 | |
| P7 reviewer account | todo | | |
| MCP Registry | ready; owner chose to publish after legal pages are live | | |
| Anthropic connector | todo | | |
| Anthropic plugin | todo | | |
| OpenAI plugin | todo | | |
| Cursor | todo | | |
| Smithery / mcp.so / Gemini | todo | | |

---

## Appendix A: Privacy Policy (DRAFT for owner/legal review)
> Replace [bracketed] items. This is a starting point, not legal advice.

**ZeroConfig Privacy Policy.** Last updated [date]. ZeroConfig ("we") is operated by [legal entity name, address]. Contact: run@zeroconfig.cloud.

1. **What we collect.**
   - **Account data:** email address, name or company (optional), sign-in security data (passkey public keys, an authenticator secret stored encrypted, hashed recovery codes).
   - **Content you deploy:** files and build output you choose to publish, and environment variable names. Values are stored encrypted and never shown back.
   - **Service data:** deployment history, request logs for your apps (kept 7 days), usage counters, audit logs of account actions, IP addresses for security and rate limiting.
   - **Billing:** handled by Stripe. We receive your Stripe customer and subscription identifiers and payment status, never your card details.
2. **How we use it.** To provide and secure the service, prevent abuse, send service emails (sign-in codes, usage alerts, billing notices) and comply with law. **We do not sell personal data, and we do not use your content to train AI models.**
3. **AI assistants.** When you connect an AI assistant (e.g. Claude, ChatGPT, Cursor), it acts on your behalf with the permissions you approve. Its provider's own privacy policy governs what that assistant does with your conversation. You can disconnect assistants anytime in your dashboard.
4. **Sharing.** With processors that run the service:
   - Cloudflare (network/hosting)
   - Stripe (payments)
   - our email provider
   - [hosting provider]

   We also share when required by law, or to protect users and the service.
5. **Retention.** Account data is kept while your account is open. When you close your account we delete your apps and deployments promptly, and keep billing and audit records as legally required ([period]).
6. **Your rights.** Access, export (dashboard → export), correction and deletion (close account), plus rights under GDPR/CCPA where applicable. Contact run@zeroconfig.cloud.
7. **Security.** Encryption in transit, mandatory two-step verification or passkeys, encrypted secrets, isolated build sandboxes and audited admin actions.
8. **Children.** Not directed to children under 16.
9. **Changes.** We'll notify account owners of material changes by email.

## Appendix B: Terms of Service (DRAFT for owner/legal review)
**ZeroConfig Terms of Service.** Last updated [date]. Agreement between you and [legal entity name].
1. **The service.** Hosting and deployment of websites and applications, managed through our dashboard, API, CLI and AI-assistant integrations (MCP). It's an early-access service, and features may change.
2. **Accounts.** You must provide a valid email and keep your sign-in methods secure. You're responsible for activity under your account, including actions you approve through connected AI assistants.
3. **Acceptable use.** You must follow the Acceptable Use Policy. We may suspend content or accounts that violate it, or that threaten the service or others.
4. **Your content.** You keep all rights to your content. You grant us the limited rights needed to host, build, cache and serve it. You're responsible for having the rights to what you deploy.
5. **Plans, limits and billing.** Plans have finite limits. Paid plans renew monthly via Stripe until cancelled. Charges outside the plan happen only with an overage budget you set. Prices may change with [30] days' notice. [Refund policy].
6. **Availability.** Provided "as is" during early access, with no uptime guarantee unless agreed in writing.
7. **Liability.** To the extent permitted by law, our liability is limited to the fees you paid in the [12] months before the claim. We're not liable for indirect or consequential damages.
8. **Termination.** You can close your account anytime. We may terminate for breach with notice where practicable. You can export your data before closing.
9. **Changes.** We'll email you about material changes. Continued use means acceptance.
10. **Governing law.** [Jurisdiction].

## Appendix C: Acceptable Use Policy (DRAFT)
Don't use ZeroConfig to host or do any of the following:
- illegal content; malware; phishing or impersonation sites
- spam or bulk unsolicited messaging infrastructure
- cryptocurrency mining
- open proxies, or traffic-amplification or attack tooling
- content exploiting minors
- harassment or hate content
- infringing material
- attempts to access other customers' data or the platform's internals
- circumventing usage limits

Report abuse to run@zeroconfig.cloud. We may remove content or suspend accounts.
