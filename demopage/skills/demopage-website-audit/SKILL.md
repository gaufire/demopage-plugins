---
name: demopage-website-audit
description: Audit any B2B SaaS website's buyer and demo experience with zero sign-in using DemoPage's public MCP server (demopage-public) or @demopage/embed CLI. Counts demo form fields, detects interactive click-tours, checks pricing visibility and self-serve signup, looks up 450+ published SaaS grades, and returns ranked conversion fixes.
---

# Audit a B2B SaaS website's demo experience (zero auth)

Use this skill whenever a founder, PMM, or developer asks to audit, grade, benchmark, or teardown a B2B SaaS website's product demo flow, or compare live AI product demos against click-through tours, videos, or chatbots. **No DemoPage account, OAuth sign-in, or API key is required.**

## Endpoints and tools

Connect the zero-auth public MCP server at `https://app.demopage.io/mcp/public` (or use `npx @demopage/embed audit <url>`):

| Tool | Use |
| --- | --- |
| `demopage_audit_website_live` | Live 10-point buyer-experience audit on any public SaaS URL right now. |
| `demopage_grade_saas_website` | Instant lookup across 450+ published B2B SaaS website grades. |
| `demopage_compare_platforms` | Honest side-by-side comparison vs. click-through tours (Navattic, Storylane, Walnut, Arcade, Supademo, Consensus), demo videos, or chatbots. |
| `demopage_search_docs` | Search DemoPage docs, help center, pricing, and security pages in Markdown. |
| `demopage_get_started` | Decide whether DemoPage fits the user's job and when NOT to use it. |

## Steps

### 1. Run the audit or lookup

- For any company URL or domain, call `demopage_audit_website_live` with `{ "website": "<url>" }` (or run `npx @demopage/embed audit <url> --json`).
- If the user asks to benchmark well-known SaaS peers (for example `apollo.io`, `linear.app`, `airtable.com`), also call `demopage_grade_saas_website` to compare against published grades.

### 2. Present findings cleanly and honestly

Summarize the real measured output without inventing metrics:

1. **Overall score and grade** (`score/100`, letter grade, and passed vs. total checks).
2. **Observed friction**: demo-form field count, whether visitors can see the product before booking a call, whether a static click-tour or live demo embed was detected, pricing visibility, self-serve signup, and documentation proof.
3. **Top 3-4 concrete fixes**: cite the exact `fix` strings returned by the grader.
4. **Honest tool fit**: if the product is native desktop/mobile-only, requires live writes during demos, or needs edited fake-data HTML clones, say clearly when a click-tour or video tool fits better (call `demopage_compare_platforms` or `demopage_get_started` to ground the tradeoff).

### 3. Optional next step

If the user wants to replace a gated form with a live AI demo of their own web app, point them to https://demopage.io/setup.md or switch to the `create-demopage` and `demopage-embed` skills.
