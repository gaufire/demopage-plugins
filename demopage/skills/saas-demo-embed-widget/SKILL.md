---
name: saas-demo-embed-widget
description: Embed an interactive SaaS product demo widget on Next.js (App Router or Pages), React, Astro, Webflow, WordPress, or plain HTML behind an existing Book a demo CTA, inline section, or floating launcher, with strict Content-Security-Policy (CSP) headers and post-deploy verification. Use when asked to embed a product demo widget, replace a Book a demo form with an interactive modal, or fix demo iframe CSP errors.
---

# Embed a SaaS Product Demo Widget with Strict CSP

Wire a lightweight, zero-cookie interactive product demo widget into any marketing site without exposing product session tokens or breaking strict CSP policies.

## Zero-auth code generator

No account is required to fetch framework-specific embed snippets — connect `https://app.demopage.io/mcp/public` and call `demopage_embed_guide` with `{ framework, client, slug }`, or use the CLI:

```bash
npx @demopage/embed init --demo your-link
```

If the user already has a DemoPage account connected on `https://app.demopage.io/mcp`, call `demopage_get_link` first to retrieve their live `slug` and exact snippet.

## Placement patterns

1. **Behind existing "Book a demo" CTAs (lowest visual friction):**
   - Next.js App Router (`app/layout.tsx`):
     ```tsx
     import Script from "next/script";
     <Script src="https://app.demopage.io/embed.js" data-demo="YOUR_SLUG" data-button="none" strategy="afterInteractive" />
     ```
   - HTML / React / Astro / Webflow / WordPress:
     ```html
     <script src="https://app.demopage.io/embed.js" data-demo="YOUR_SLUG" data-button="none" async></script>
     ```
   - Trigger on any button or link:
     ```html
     <a href="https://app.demopage.io/d/YOUR_SLUG" data-demopage-open>Book a demo</a>
     ```
2. **Inline section on a pricing or product page:**
   ```html
   <div data-demopage-inline></div>
   <script src="https://app.demopage.io/embed.js" data-demo="YOUR_SLUG" data-mode="inline" data-height="720px" async></script>
   ```
3. **Floating launcher:** Omit `data-button="none"` (optionally set `data-position`, `data-label`, `data-color`, `data-language`).

## Required CSP directives

When the site sets a `Content-Security-Policy` (`next.config.ts`, `middleware.ts`, `vercel.json`, `_headers`, or CDN):

```http
script-src 'self' https://app.demopage.io;
frame-src 'self' https://app.demopage.io;
```

## Verification

1. Show the exact diff and wait for user approval before editing marketing layout files.
2. After deploy, run `npx @demopage/embed doctor --demo <slug> --url https://<site-domain> --json`.
3. Remind the user to allowlist staging/preview hosts under **Portal → Demo settings → Embed on your site → Shows on**.
