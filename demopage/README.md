# DemoPage plugin

Official [DemoPage](https://demopage.io) plugin and MCP server (`io.demopage/demopage`), operated by SaaS Labs US, Inc. ([Privacy Policy](https://demopage.io/privacy) · [Terms of Service](https://demopage.io/terms) · [MCP Docs](https://demopage.io/docs/mcp) · [Next.js Guide](https://demopage.io/docs/nextjs)).

[DemoPage](https://demopage.io) gives your website visitors a live, narrated demo inside your real product in an isolated read-only browser, with Q&A cited strictly from your approved docs. This plugin lets your AI coding tool build that demo from your code. It maps every screen from your routes, navigation, UI text, and end-to-end tests, writes what each page lets a customer do, and sends the pages to your DemoPage as candidates. You approve the ones buyers should see, and your demo link turns on.

It works in Cursor, Claude Code, Codex, VS Code, Windsurf, and ChatGPT.

## What's inside

- **The DemoPage vendor MCP server** at `https://app.demopage.io/mcp` (OAuth 2.1 + PKCE). It acts for your DemoPage account only, after you choose "Sign in with DemoPage" and allow the tool.
- **The zero-auth public MCP server** at `https://app.demopage.io/mcp/public` (no sign-in or API key). Audits any SaaS website live, looks up 450+ published SaaS grades, compares interactive demo tools, and generates Next.js/React/Webflow embed code.
- **`create-demopage` skill.** Maps the repo, imports the pages, asks you what to approve, then fixes pages that fail their check.
- **`demopage-embed` skill.** Wires `<script src="https://app.demopage.io/embed.js">` or `next/script`, configures CSP headers, and verifies the live embed with `@demopage/embed doctor`.
- **`demopage-website-audit` skill (zero-auth).** Audits any B2B SaaS website's buyer and demo experience via `demopage-public` or `npx @demopage/embed audit` with no login or API key.
- **`demopage-results` skill.** Summarizes demo visits, leads, and what buyers asked, and suggests which screens to add next.
- **`demopage-leads-to-crm` skill.** Copies your DemoPage leads into the CRM connected to the same AI tool, as contacts with a note of what each lead saw and asked, after you confirm which ones.
- **Problem-named skills (`skills.sh`).** `interactive-product-demo`, `ai-sales-engineer-demo-room`, `saas-demo-embed-widget`, `saas-conversion-demo-audit`, and `migrate-from-storylane-navattic`.

Install all 10 skills in one command with `npx skills add gaufire/demopage-plugins`. The vendor MCP server also offers the account guides as MCP prompts, so a tool connected without the plugin gets them too.

## What gets sent, and what doesn't

When this plugin runs in a coding client that can read your local repository, your source files stay in that client. The client sends DemoPage the candidate-page fields you review: a title, canonical query-free https address, short visible proof text, one or two sentence description, whether sign-in is needed, optional keywords or click path, and a short note naming the kinds of local sources used. It does not send source files, repository credentials, environment values, or secrets.

The MCP connection itself does not grant repository access. A client without a local filesystem or deliberately attached source files can manage your DemoPage account, but it cannot honestly map code. Once connected, it can read your DemoPage status, catalog, link, readiness results, and the last 30 days of results, including the latest leads. DemoPage stores the connected tool's registered name and connection/last-use times; standard server request times and errors may appear in operational logs. The [Privacy Policy](https://demopage.io/privacy) covers retention and recipients.

Nothing a tool sends goes into a demo by itself. Every page waits for your approval, then it's loaded in a demo browser. If the expected text isn't on the page, the page stays out. Demos never save, send, pay, or delete anything, and checkout, billing, API key, password, and sign-up screens are refused.

## Before you start

You need a DemoPage account. [Start free](https://app.demopage.io/signup) with your work email (no card), or [talk to us](https://demopage.io/early-access). Signed-in pages also need a demo login for your product, which you add in the [portal](https://app.demopage.io/portal), step 5. The [setup guide](https://demopage.io/docs) covers the rest.

## Install

### Cursor

Once DemoPage is listed in the Cursor Marketplace, install it from **Customize**. Until then, copy the `demopage` folder to `~/.cursor/plugins/local/demopage` and run **Developer: Reload Window**.

For the MCP server alone, open the portal's step 6 and choose **Add to Cursor**, or add this to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "demopage": { "url": "https://app.demopage.io/mcp" } } }
```

Then open **Settings → MCP** and choose **Connect** next to `demopage`.

### Claude Code

Add the DemoPage marketplace, then install the plugin:

```bash
claude plugin marketplace add gaufire/demopage-plugins
claude plugin install demopage@demopage
```

To try it from a local copy, run `claude --plugin-dir ./demopage`. Then run `/mcp`, pick `demopage`, and choose **Authenticate**.

For the MCP server alone: `claude mcp add --transport http demopage https://app.demopage.io/mcp`.

### Codex

Add the DemoPage marketplace, then install DemoPage from the Plugins directory:

```bash
codex plugin marketplace add gaufire/demopage-plugins
```

For the MCP server alone:

```bash
codex mcp add demopage --url https://app.demopage.io/mcp
codex mcp login demopage
```

### ChatGPT

Install the published [DemoPage plugin on ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6aba597c59a08191921381206d16486f), sign in with DemoPage, and choose **Allow**.

To connect the MCP server directly in Developer mode instead:

1. Open **Settings → Security and login** and turn on **Developer mode**.
2. Open **Plugins**, choose **+**, and enter `https://app.demopage.io/mcp` with OAuth.
3. Sign in with DemoPage and choose **Allow**.

## Use it

Open your product's repo and ask:

- "Build my DemoPage from this repo."
- "Which demo pages failed their check, and how do I fix them?"
- "What did buyers ask in DemoPage demos this month?"

You can see and disconnect every connected tool in the portal, step 6. Resetting your DemoPage password disconnects all of them.

## Tools

| Tool | What it does |
| --- | --- |
| `demopage_status` | Your website, whether the demo is live, page counts, the last page check, the demo link, and the next step. |
| `demopage_list_pages` | Every page, with its id, approval, and last check. |
| `demopage_import_pages` | Adds mapped pages as candidates, or corrects pages mapped earlier. Nothing goes live from this. |
| `demopage_approve_pages` | Approves or holds pages. Before go-live, this also turns the demo link on. |
| `demopage_check_pages` | Loads every approved page in a demo browser. |
| `demopage_read_site` | Reads your public website again (before go-live). |
| `demopage_verify_site` | When the link waits because the sign-up email is not on the website's domain: the one line to publish on the website, and a check for it. |
| `demopage_get_link` | Your demo link and the embed snippet for your website. |
| `demopage_results` | The last 30 days of visits, demos, questions, pages kept out, and leads. |
| `demopage_list_leads` | Leads as CRM-ready records, newest first, to copy into a CRM. Any paid plan. |
| `demopage_get_lead` | One lead in full: the record, their newest live demo, and colleagues from the same company. |
| `demopage_prepare_demo` | Records a demo tailored to a new lead before the first call. AI Demo Agent Pro and above, with the feature on in Demo settings. |

Every tool's input schema has examples. Import, approve, check, read the site, and prepare a demo accept an `idempotency_key`: retry with the same key and the first result comes back without running twice. A failed call returns JSON with `ok: false`, a `code`, a `message`, a `docs_url`, and `retryable`.

## Privacy and terms

[Privacy Policy](https://demopage.io/privacy) · [Terms of Service](https://demopage.io/terms)

## License

MIT
