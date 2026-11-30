---
name: deploy-with-zeroconfig
description: Deploy the current project to ZeroConfig hosting (live URL, rollback, usage limits). Use when the user asks to deploy, publish, host, put online, or share a website or web app.
---

# Deploy with ZeroConfig

Use the `zeroconfig` MCP tools. The first call opens a browser window where the user signs in or creates an account (email code + passkey, about 30 seconds). Never ask for passwords or codes in chat.

1. **Check compatibility first**: `analyze_application` with the project files (or a zip). It reports the framework, build command, output folder, env vars and anything unsupported, with fixes.
2. **Pick the path:**
   - Already built (a folder with `index.html`, or a `_worker.js` app): call `deploy_application`.
   - Needs a build (Vite, Astro, React, a package.json `build` script): call `build_application`, then poll `get_build_status` until it reports `succeeded` or `failed`. On failure, show the last log lines.
3. **Always confirm before going live.** Tell the user the app name and what will be published, and pass `confirm: true` only after they agree.
4. Report the live URL (`https://<app>.zeroconfig.cloud`). Mention that `rollback_deployment` restores the previous version.
5. **Secrets go in environment variables**, set with `configure_environment` (values are write-only). Never commit `.env` files or put secrets in the deployed files.
6. Check plan and limits with `get_account_overview`. If the user needs more, explain the suggested plan. If an `upgrade_plan` tool is available, offer its secure Stripe link; the user pays on Stripe's page.

**What runs today:** static sites, SPA builds, and JavaScript/TypeScript apps for the Workers runtime. Long-running Node servers, Docker containers and databases are coming. If `analyze_application` says "container", tell the user it isn't available yet rather than forcing a deploy.
