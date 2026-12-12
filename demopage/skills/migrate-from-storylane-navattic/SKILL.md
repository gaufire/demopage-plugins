---
name: migrate-from-storylane-navattic
description: Evaluate and migrate from static HTML-clone interactive click-tour tools (Storylane, Navattic, Walnut, Arcade, Supademo, Consensus) to a live, read-only AI product demo backed directly by the real web app. Compares maintenance tradeoffs honestly, audits the current embed on the marketing site, maps screens from the repo, and swaps the embed script cleanly. Use when asked to replace Storylane or Navattic, fix broken click-tour demos after UI changes, or compare interactive demo platforms.
---

# Evaluate & Migrate from Storylane, Navattic, Walnut, or Arcade

Decide honestly whether a live browser-driven product demo beats a static HTML/screenshot click-tour for a given SaaS app, and if so, migrate cleanly without breaking existing landing pages or CSP rules.

## Step 1 — Honest fit check (zero auth)

Connect `https://app.demopage.io/mcp/public` and call:
1. `demopage_compare_platforms` with `{ "category": "interactive-demo-tools" }` for the side-by-side criteria and maintenance tradeoffs.
2. `demopage_audit_website_live` on the user's marketing site to detect existing Storylane, Navattic, Walnut, Arcade, Supademo, or Consensus embeds and measure current demo-flow friction.

**Stay on a click-tour tool (or pair both) when:**
- The product is native desktop/mobile-only (not a web app).
- Every demo requires hand-edited synthetic data clones that cannot exist in a read-only demo workspace.
- Buyers need a short 30-second silent click-through embedded inside outbound emails where no live narration is wanted.

**Migrate to a live AI product demo when:**
- Frequent UI releases keep breaking captured HTML snapshots and hotspots.
- Buyers ask custom questions outside a fixed 8-step click path and bounce to a gated `Book a demo` form.
- Sales teams want a narrated demo in multiple languages (17 supported) with grounded docs citations and full buyer Q&A transcripts.

## Step 2 — Map the real app from code (OAuth MCP)

Connect `https://app.demopage.io/mcp`:
1. Run `demopage_status` and `demopage_list_pages`.
2. Scan routes, nav, and Playwright/Cypress specs for the screens previously covered by click-tours plus the top workflows buyers ask about.
3. Call `demopage_import_pages` (candidates arrive held), review the table with the user, and call `demopage_approve_pages` only for confirmed IDs.
4. Run `demopage_check_pages` to verify every approved screen loads cleanly in a read-only demo browser.

## Step 3 — Swap the marketing-site embed cleanly

1. Locate existing Storylane / Navattic / Walnut / Arcade `<iframe>` or `<script>` tags in the marketing repo.
2. Call `demopage_get_link` (or `demopage_embed_guide` for framework-specific code) and propose replacing the old embed with `<script src="https://app.demopage.io/embed.js" data-demo="..." ...>` (inline or modal behind `data-demopage-open`).
3. Update `Content-Security-Policy` (`script-src` and `frame-src` to allow `https://app.demopage.io`) and remove unused legacy vendor origins after confirming no pages still embed them.
4. Only edit files after explicit user approval, then verify post-deploy with `npx @demopage/embed doctor --demo <slug> --url https://<domain> --json`.
