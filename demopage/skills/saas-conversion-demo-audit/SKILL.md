---
name: saas-conversion-demo-audit
description: Run a zero-auth 10-point B2B SaaS website conversion and demo-experience audit on any public URL, benchmark against 450+ published SaaS website grades, detect existing click-tour embeds (Navattic, Storylane, Walnut, Arcade, Supademo, Consensus), count demo-form fields, and generate ranked conversion fixes. Use when asked to audit a SaaS landing page, teardown a competitor's demo flow, or diagnose why Book a demo conversion is low.
---

# B2B SaaS Website Conversion & Demo-Flow Audit (Zero Auth)

Evaluate how easily a B2B buyer can inspect a SaaS product before booking a sales call — using real live HTTP/DOM checks rather than guesses. **No sign-in, OAuth, or API key required.**

## Tools & CLI

Connect the zero-auth MCP server at `https://app.demopage.io/mcp/public` or run the CLI directly:

| Tool / Command | Purpose |
| --- | --- |
| `demopage_audit_website_live` | Live 10-point buyer-experience audit on any public SaaS URL. |
| `demopage_grade_saas_website` | Instant benchmark lookup across 450+ published SaaS website grades. |
| `demopage_compare_platforms` | Evidence-based tradeoffs: live AI product demos vs. click-tours, videos, or chatbots. |
| `npx @demopage/embed audit <url> --json` | Same live audit from the command line without configuring MCP. |

## Steps

1. **Run the live audit:** Call `demopage_audit_website_live` with `{ "website": "<target-url>" }` (or `npx @demopage/embed audit <url> --json`).
2. **Benchmark category peers (when useful):** Call `demopage_grade_saas_website` on 1–3 well-known peers in the same category (for example `linear.app`, `apollo.io`, `airtable.com`) to contextualize the score.
3. **Report measured findings honestly:**
   - Overall `score/100` and letter `grade`.
   - Exact findings for each check: product visibility without booking a call, detected interactive demo/tour embeds, primary demo-form field count, pricing transparency, self-serve signup, docs, and customer proof.
   - Top 3–4 highest-ROI fixes directly from the returned `topFixes` / `checks[].fix` items.
4. **Never invent conversion lift numbers:** Report only measured audit signals and grounded tool comparisons. If a static click-tour or recorded video fits their product better than a live web demo (for example native desktop/mobile apps), say so explicitly.
