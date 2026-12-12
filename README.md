<p align="center">
  <a href="https://designway.md">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/readme/cover-dark.webp">
      <img alt="Designway, the design way for agents. Works with Claude Code, Codex and Gemini CLI." src=".github/readme/cover-light.webp" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://designway.md"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://designway.md/gallery"><b>Gallery</b></a> &nbsp;·&nbsp;
  <a href="https://designway.md/connect"><b>Other editors</b></a> &nbsp;·&nbsp;
  <a href="https://designway.md/pricing"><b>Pricing</b></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/designway-mcp"><img alt="npm" src="https://img.shields.io/npm/v/designway-mcp?label=npm&color=0a0a0a"></a>
  <a href="https://designway.md/connect"><img alt="Works with Claude Code, Codex and Gemini CLI" src="https://img.shields.io/badge/works_with-Claude_Code_·_Codex_·_Gemini_CLI-0a0a0a"></a>
  <a href="LICENSE"><img alt="Apache 2.0" src="https://img.shields.io/badge/license-Apache_2.0-0a0a0a"></a>
</p>

Ask a coding agent for a page and you tend to get the same one: a purple gradient, rounded cards, gray text you can barely read. The agent is fine. It just has nothing to look at.

Designway gives it something to look at: design systems measured from real websites, decks, emails, dashboards and docs, with colors, type, spacing, radii and contrast read from the live page. With this plugin your agent picks one before it writes any UI, fits it to your brand color, makes the pictures the page needs, then opens the result in a real browser and fixes what the critique finds.

## What your agent makes

<table>
  <tr>
    <td width="33%" align="center"><a href="https://designway.md/gallery/brinehouse"><img src=".github/readme/out-brinehouse.webp" alt="Brinehouse home page"></a><br><b>Brinehouse</b><br><sub>Website · kimchi and hot sauce shop</sub></td>
    <td width="33%" align="center"><a href="https://designway.md/gallery/slowweb"><img src=".github/readme/out-slowweb.webp" alt="Designing for slow internet, a talk deck"></a><br><b>Designing for slow internet</b><br><sub>Deck · conference talk</sub></td>
    <td width="33%" align="center"><a href="https://designway.md/gallery/adtrail"><img src=".github/readme/out-adtrail.webp" alt="Adtrail dashboard"></a><br><b>Adtrail</b><br><sub>Dashboard · ad campaign analytics</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><a href="https://designway.md/gallery/portavelin"><img src=".github/readme/out-portavelin.webp" alt="City of Port Avelin report"></a><br><b>City of Port Avelin</b><br><sub>Report · active travel</sub></td>
    <td width="33%" align="center"><a href="https://designway.md/gallery/crateful"><img src=".github/readme/out-crateful.webp" alt="Crateful iPhone app"></a><br><b>Crateful</b><br><sub>iPhone app · grocery delivery</sub></td>
    <td width="33%" align="center"><a href="https://designway.md/gallery/loomstack"><img src=".github/readme/out-loomstack.webp" alt="Loomstack home page"></a><br><b>Loomstack</b><br><sub>Website · background jobs for developers</sub></td>
  </tr>
</table>

Each one came from a one-paragraph brief. The style is from the library, and every picture was made by `generate_image`. Open any of them to see the brief, the style it picked and the file it wrote, or [browse the whole gallery](https://designway.md/gallery).

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/how-dark.webp">
  <img alt="A coding agent calls search_styles, get_style, page_patterns, generate_image and critique, and writes the Brinehouse home page. Critique: 92/100." src=".github/readme/how-light.webp" width="100%">
</picture>

1. **Find a style.** `search_styles` turns the brief into a short list of measured styles, each with a thumbnail of the real page.
2. **Read it.** `get_style` returns screenshots of the reference and its measured rules. `adapt_style` puts in your brand color and checks every button, link and tint against WCAG AA.
3. **Borrow structure, not looks.** `page_patterns` shows how real pages of the same type are built, section by section.
4. **Make the pictures.** `generate_image` makes heroes, product shots and portraits sized for their slots.
5. **Check the work.** `critique` opens the page in a real browser and scores contrast, AI-default looks, overlapping text, empty charts and drift from the style. The agent fixes what it finds and runs it again.

## Install

**Claude Code**

```
/plugin marketplace add designwaymd/designway-plugin
/plugin install designway@designway
```

Then run `/mcp`, pick **designway** and choose **Authenticate**.

**Codex**

```
codex plugin marketplace add designwaymd/designway-plugin
codex plugin add designway@designway
```

**Gemini CLI**

```
gemini extensions install https://github.com/designwaymd/designway-plugin
```

Then run `/mcp auth designway` inside Gemini CLI.

Each one opens designway.md in your browser the first time: sign in and click **Allow**. There is no API key to copy.

Cursor, VS Code, Windsurf, Cline, Kiro and other MCP clients: see [designway.md/connect](https://designway.md/connect).

## What's inside

**MCP server:** the hosted Designway MCP at `https://api.designway.md/mcp`, with eight tools.

| Tool | What it does |
| --- | --- |
| `search_styles` | Finds measured styles that fit a brief: websites, page types, dashboards, docs, emails, decks, reports and iOS apps |
| `get_style` | One style as a brief with screenshots, DESIGN.md, CSS tokens, Tailwind, W3C design tokens, motion, slides or email |
| `adapt_style` | Puts your brand color into a style, with every button, link and tint checked against WCAG AA |
| `page_patterns` | How real pages of one type (pricing, about, careers, sign-up…) are built: shared sections in order, with crops to study |
| `similar_styles` | Alternatives to a pick, or the matching deck, email or docs style for the same brand |
| `compare_styles` | Candidates side by side |
| `generate_image` | A picture the page needs (hero, product, portrait), sized for its slot, with a download link |
| `critique` | Renders a page in a real browser and scores contrast, AI-default looks, layout bugs and drift from the style |

**Skill:** `designway` (`GEMINI.md` for Gemini CLI). It covers the whole workflow: find a style, read it, fit it to the brand, build, critique, fix.

**SessionStart hook (Claude Code):** one line of context reminding Claude to use the skill whenever it builds UI. Without it, agents often skip the tools.

## Plans

Browsing the library and downloading any DESIGN.md is free with an account. The agent tools need **Pro** ($9/month, 300 pictures) or **Studio** ($19/month, 1,500 pictures). See [designway.md/pricing](https://designway.md/pricing).

## License

Apache 2.0. [Privacy policy](https://designway.md/privacy) · [Terms](https://designway.md/terms) · [Designway on X](https://x.com/designwaymd)
