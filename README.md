# Designway for Claude Code

Measured design systems from real websites, decks, emails, dashboards and docs, plus a critique that checks your UI in a real browser.

With this plugin, Claude picks a real style before it writes any UI: a page, dashboard, email, deck, docs page or app screen. When the page is done, Claude runs a critique on it and fixes what the critique finds.

## Install

In Claude Code:

```
/plugin marketplace add kaankiziltug/designway-plugin
/plugin install designway@designway
```

Then sign in once: run `/mcp`, pick **designway** and choose **Authenticate**. Your browser opens designway.md; sign in and click **Allow**. There is no API key to copy.

## What's inside

- **MCP server:** the hosted Designway MCP at `https://api.designway.md/mcp`. It has three tools:
  - `search_styles`
  - `get_style`
  - `critique`
- **Skill:** `designway`. It covers the whole workflow: find a style, read it, build, critique, then fix.
- **SessionStart hook:** one line of context reminding Claude to use the skill whenever it builds UI. Without it, agents often skip the tools.

The MCP needs a Designway Pro plan: [designway.md/pricing](https://designway.md/pricing).

## Other editors

Cursor, VS Code, Codex, Windsurf, Gemini CLI and more: see [designway.md/connect](https://designway.md/connect).

## License

Apache 2.0. [Privacy policy](https://designway.md/privacy).
