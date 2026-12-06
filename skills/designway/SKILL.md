---
name: designway
description: Required first step for any UI you write: a website, landing page, pricing page, dashboard, admin panel, docs page, HTML email, slide deck, report or app screen, in HTML, CSS, JSX or Tailwind, even when the request never says "design". Invoke it before writing markup: it picks a measured design system from a real product with the Designway tools (search_styles, get_style), then checks the finished page with critique and fixes contrast, AI-default looks and type or radius sprawl.
---

# Designway: pick a real system, build, then check

The Designway MCP server holds measured design systems: colors, type scale, spacing, radii and rules taken from real websites, decks, emails, dashboards and docs. Use it so the UI comes from a proven system instead of default AI styling.

If the Designway tools are not loaded yet, search your tools for "designway" first. If they need sign-in, tell the user to run `/mcp`, pick designway, and choose Authenticate.

## 1. Find a style (before writing any markup)

Call `search_styles` with the brief in plain words: the product, its audience and the feel. Set `kind` to match the deliverable:

| Building | kind |
|---|---|
| website or landing page | `web` (default) |
| one page type: pricing, about, careers, sign-up, security, changelog, blog… | `pages` (+ `page_type`) |
| dashboard or admin panel | `dashboard` |
| documentation | `docs` |
| marketing or transactional email | `email` |
| pitch or sales deck | `slides` |
| annual, impact or research report | `reports` |
| iOS app screen | `apps` |

Add a filter (`theme`, `accent`, `corners`, `font`, `mood`) only when the user asked for it. Pick the hit whose mood and "best for" fit the brief. If two hits are close, `compare_styles` shows them side by side; if the pick is near but not right, `similar_styles` gives alternatives.

## 1b. Several pages or deliverables: one system, many references

- **Identity from one style.** Colors, type, spacing and radii come from the single style you picked (or `adapt_style` with the brand color). Never mix tokens from several styles: that reads as a patchwork, not as original.
- **Structure from many.** For every page beyond the home page (pricing, about, careers, sign-up, security, customers, changelog…), call `page_patterns` with that page type and your style id. It returns the outline real pages of that type share, optional sections, common layouts per section and the example pages closest to your style. Build that outline with your one system's tokens; for more detail, `get_style` on one of the listed pages. Take the structure, never another site's look, copy or images.
- **Matching deck, email or docs.** Call `similar_styles` with your style id and `kind` set to `slides`, `email` or `docs`, so every deliverable reads as one brand.
- **More options.** Results are spread across different directions on purpose: pick the one that fits the brief, not automatically the first. To see others, search again with `exclude` set to the ids already shown.

## 2. Read it

- `get_style` with `format: "brief"` to learn the rules.
- Then the format you will build with:
  - `tokens_css` for plain CSS
  - `tailwind` for a Tailwind project
  - `design_tokens` when the user wants tokens for Figma or Style Dictionary
  - `motion` before adding transitions or animation
  - `email` for an email
  - `slides` for a deck
- If the user has a brand color, call `adapt_style` with it (`format: "tailwind"` for Tailwind) and build with those tokens instead of swapping the accent by hand. It keeps the brand AA-accessible and tells you which tokens to use for buttons, links and tints.

## 3. Build

- Use the style's neutrals, type scale, spacing and radii as given.
- Apply its signature moves sparingly: once or twice per page.
- If the user gave a brand color, it wins. Otherwise do not reuse the reference brand's accent as-is: pick your own or shift its hue clearly.
- Never copy the reference site's name, logo, imagery or copy.

## 4. Critique, then fix

When the page exists, call `critique` with `style` set to the id you used.

- **Page is served** (localhost or deployed): pass `url`.
- **Local file, with the npx (local) server:** pass `file`.
- **Otherwise:** pass the **complete** HTML document in `html`. Never shorten or summarize it: critique measures only what it receives, so a trimmed page gives a wrong score.
- **Several pages:** run critique once per important page.
- **Responsive work:** run again with `width: 390`.

Fix every high and medium finding, then run critique once more. Tell the user the style you used and the final score.
