# DemoPage plugins & MCP server

Official DemoPage plugins and Model Context Protocol (MCP) server packaging for **Cursor**, **Claude Code**, **Codex**, and **ChatGPT**.

| Plugin | What it does |
| --- | --- |
| [DemoPage](demopage/README.md) | Maps your codebase into a live, read-only AI product demo with docs-cited Q&A, embeds behind your Book a demo button, and syncs leads to CRM. |

- **Docs:** [DemoPage MCP Server](https://demopage.io/docs/mcp) · [Next.js & React Embed Guide](https://demopage.io/docs/nextjs) · [Security](https://demopage.io/security)
- **Official MCP Registry:** `io.demopage/demopage`
- **Official npm package & CLI:** [`@demopage/embed`](https://www.npmjs.com/package/@demopage/embed) (`npx @demopage/embed init --demo your-link` · `npx @demopage/embed mcp --write-cursor`)
- **Next.js App Router starter:** [gaufire/demopage-nextjs-starter](https://github.com/gaufire/demopage-nextjs-starter)
- **Vendor MCP server (OAuth 2.1 + PKCE + CIMD):** `https://app.demopage.io/mcp`
- **Zero-auth public MCP server (no sign-in):** `https://app.demopage.io/mcp/public`

## Install

### Agent Skills (`skills.sh`)

```bash
npx skills add gaufire/demopage-plugins
```

Includes 10 focused skills (5 branded + 5 problem-named): `create-demopage`, `demopage-embed`, `demopage-website-audit` (zero-auth), `demopage-results`, `demopage-leads-to-crm`, `interactive-product-demo`, `ai-sales-engineer-demo-room`, `saas-demo-embed-widget`, `saas-conversion-demo-audit`, and `migrate-from-storylane-navattic`.

### Claude Code

```bash
claude plugin marketplace add gaufire/demopage-plugins
claude plugin install demopage@demopage
```

Or connect the MCP servers directly:

```bash
claude mcp add --transport http demopage https://app.demopage.io/mcp
claude mcp add --transport http demopage-public https://app.demopage.io/mcp/public
```

### Codex

```bash
codex plugin marketplace add gaufire/demopage-plugins
```

Or connect the MCP server directly:

```bash
codex mcp add demopage --url https://app.demopage.io/mcp
codex mcp login demopage
```

### Cursor

Write `.cursor/mcp.json` automatically with the official CLI:

```bash
npx @demopage/embed mcp --write-cursor
```

Or install DemoPage from the Cursor Marketplace, copy the `demopage` folder to `~/.cursor/plugins/local/demopage` and reload, or add `https://app.demopage.io/mcp` to `.cursor/mcp.json`.

See the [DemoPage plugin README](demopage/README.md) for ChatGPT, VS Code, Windsurf, and full tool documentation.

## Layout

- `.cursor-plugin/marketplace.json` is read by Cursor.
- `.claude-plugin/marketplace.json` is read by Claude Code.
- `.agents/plugins/marketplace.json` is read by Codex and ChatGPT.
- Each plugin carries a portable `plugin.json` and `mcp.json` ([Agent Plugins 1.0](https://agent-plugins.org), read by Codex and ChatGPT), `.cursor-plugin/plugin.json` and `.cursor-plugin/mcp.json` for Cursor (Cursor's own MCP format), and `.claude-plugin/plugin.json` and `.mcp.json` for Claude Code.

## License

MIT. See [LICENSE](LICENSE).
