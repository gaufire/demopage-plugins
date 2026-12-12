---
name: interactive-product-demo
description: Turn a B2B SaaS web application repository into a live, read-only interactive product demo for website visitors without recording static click-tours or cloning HTML. Maps routes, navigation, and Playwright/Cypress specs into approved screens and generates the website embed snippet. Use when asked to build an interactive product demo, add a self-serve product tour, or let visitors try a SaaS app before booking a sales call.
---

# Build a Live Interactive Product Demo from Code

Create a self-serve interactive product demo that runs inside the real web application (read-only) rather than brittle screenshot clones or static click-through tours.

## When to use this approach (and when not to)

- **Best fit:** B2B SaaS web applications with a browser UI where buyers want to explore workflows, dashboards, integrations, and pricing before talking to sales.
- **Skip / use another tool:** Native desktop or mobile-only apps, apps that require live destructive writes during a demo, or teams that specifically want hand-edited fake-data HTML snapshots (use a click-tour tool or recorded video instead).

## Architecture & MCP setup

Connect the DemoPage MCP server (`https://app.demopage.io/mcp`, OAuth 2.1 + PKCE + CIMD) for account actions, or start with zero sign-in at `https://app.demopage.io/mcp/public` (`demopage_get_started`, `demopage_embed_guide`, `demopage_compare_platforms`).

```bash
# Cursor / Claude Code / Codex quick setup
npx @demopage/embed mcp --write-cursor
# or: claude mcp add --transport http demopage https://app.demopage.io/mcp
```

## Workflow

1. **Check workspace & account status:** Confirm local repository access, then call `demopage_status` and `demopage_list_pages`.
2. **Identify production URLs:** Read routing config (`app/**/page.tsx`, React/TanStack Router, Vue/Nuxt, Rails, Django, Laravel), sidebar navigation, and Playwright/Cypress specs to collect 15–60 high-value read-only screens.
3. **Exclude sensitive surfaces:** Never map checkout, billing, payment methods, API keys, tokens, passwords, 2FA, sign-up, login, logout, or account deletion screens. Strip query strings and fragments.
4. **Import candidates safely:** Call `demopage_import_pages` with canonical `https://` URLs, static visible proof text (`expect`), and 1–2 sentence buyer-facing narration (`say`). All pages arrive held (`approved: false`).
5. **Human approval gate:** Show the candidate table to the user and only call `demopage_approve_pages` with the exact page IDs the user confirms.
6. **Verify in a real browser:** Run `demopage_check_pages`, inspect failures via `demopage_list_pages` (`status: "failed"`), and fix brittle `expect` proof strings from static UI labels.
7. **Embed on the marketing site:** Call `demopage_get_link` to obtain the demo URL and `<script src="https://app.demopage.io/embed.js" data-demo="..." async></script>` snippet.

Reference: https://demopage.io/setup.md and https://demopage.io/docs/mcp.
