---
name: demopage-embed
description: Embed a live, read-only DemoPage interactive product demo button, custom CTA trigger, or inline room on a Next.js, React, Astro, Webflow, WordPress, or HTML website, configure CSP headers, and verify the live embed with @demopage/embed. Use when the user asks to add, wire, or troubleshoot a DemoPage embed on their marketing site.
---

# Embed a DemoPage live product demo

Use this skill to wire DemoPage's live AI product demo into a marketing website cleanly, configure strict Content-Security-Policy (CSP) headers, and verify the embed after deploy.

## Steps

### 1. Identify the demo slug and framework

- If the vendor MCP server (`demopage`) is connected, call `demopage_get_link` to get the exact `slug` and live status. Otherwise ask the user for their DemoPage slug (shown in Portal -> Demo settings -> Embed on your site) or generate starter code with `demopage_embed_guide` on the zero-auth `demopage-public` server.
- Inspect `package.json` and the root layout file (`app/layout.tsx`, `pages/_document.tsx`, `index.html`, `Layout.astro`) before proposing edits.
- Ask the user which placement they want:
  - **Existing CTA button (recommended)**: load with `data-button="none"` and add `data-demopage-open` to existing `Book a demo` links or buttons.
  - **Inline section**: place `<div data-demopage-inline></div>` on a pricing or product page and load with `data-mode="inline" data-height="720px"`.
  - **Floating launcher**: omit `data-button="none"` so the launcher appears on every page.

### 2. Add the script once in the shared marketing layout

For Next.js App Router (`app/layout.tsx`):

```tsx
import Script from "next/script";

<Script
  src="https://app.demopage.io/embed.js"
  data-demo="your-link"
  data-button="none"
  strategy="afterInteractive"
/>
```

Then mark any existing demo CTA (works in Server or Client Components):

```html
<a href="https://app.demopage.io/d/your-link" data-demopage-open>Book a demo</a>
```

For plain HTML, React (`index.html`), Astro (`is:inline`), Webflow (Footer Code), or WordPress (`footer.php`):

```html
<script src="https://app.demopage.io/embed.js" data-demo="your-link" data-button="none" async></script>
```

You can also scaffold the snippet automatically with `npx @demopage/embed init --demo your-link`.

### 3. Update Content-Security-Policy (CSP) if present

If `next.config.ts`, `middleware.ts`, `vercel.json`, or `_headers` sets a `Content-Security-Policy`, allow DemoPage's origin in both directives:

```http
script-src 'self' https://app.demopage.io;
frame-src 'self' https://app.demopage.io;
```

DemoPage runs the live product browser on isolated DemoPage workers, so your app's cookies and auth tokens stay off the marketing site.

### 4. Verify live readiness and host allowlist

- Only edit the repository after the user approves the diff. Never commit or deploy without explicit permission.
- After deploy, verify with `npx @demopage/embed doctor --demo <slug> --url https://<customer-domain> --json`.
- If the demo opens on a staging, preview, or alternate domain, remind the user to add that host under **Shows on** in Portal -> Demo settings -> Embed on your site.

Full reference: https://demopage.io/docs/nextjs and https://demopage.io/setup.md.
