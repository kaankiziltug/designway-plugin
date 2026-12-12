# Designway for Claude Code, Codex and Gemini CLI

Measured design systems from real websites, decks, emails, dashboards and docs, fitted to your brand color, plus a critique that checks your UI in a real browser.

With this plugin, your agent picks a real style before it writes any UI: a page, dashboard, email, deck, docs page or app screen. When the page is done, it runs a critique and fixes what the critique finds.

## Install

**Claude Code**

```
/plugin marketplace add kaankiziltug/designway-plugin
/plugin install designway@designway
```

Then run `/mcp`, pick **designway** and choose **Authenticate**.

**Codex**

```
codex plugin marketplace add kaankiziltug/designway-plugin
codex plugin add designway@designway
```

**Gemini CLI**

```
gemini extensions install https://github.com/kaankiziltug/designway-plugin
```

Then run `/mcp auth designway` inside Gemini CLI.

Each one opens designway.md in your browser the first time: sign in and click **Allow**. There is no API key to copy.

## What's inside

- **MCP server:** the hosted Designway MCP at `https://api.designway.md/mcp`, with eight tools:
  - `search_styles`: find measured styles that fit a brief
  - `page_patterns`: how real pages of one type (pricing, about, careers, sign-up…) are built: shared sections in order, layouts, pages to study
  - `get_style`: one style as a brief, DESIGN.md, CSS tokens, Tailwind, W3C design tokens, motion, slides or email
  - `adapt_style`: put your brand color into a style, with every button, link and tint checked against WCAG AA
  - `similar_styles` and `compare_styles`: alternatives to a pick, and candidates side by side
  - `generate_image`: make a picture the page needs (hero, product, portrait), sized for its slot, and hand back a download link
  - `critique`: render a page in a real browser and score contrast, AI-default patterns and drift from the style
- **Skill:** `designway` (`GEMINI.md` for Gemini CLI). It covers the whole workflow: find a style, read it, fit it to the brand, build, critique, fix.
- **SessionStart hook (Claude Code):** one line of context reminding Claude to use the skill whenever it builds UI. Without it, agents often skip the tools.

The MCP needs a Designway Pro plan: [designway.md/pricing](https://designway.md/pricing).

## Other editors

Cursor, VS Code, Windsurf, Cline, Kiro and more: see [designway.md/connect](https://designway.md/connect).

## License

Apache 2.0. [Privacy policy](https://designway.md/privacy) · [Terms](https://designway.md/terms).
