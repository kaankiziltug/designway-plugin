---
name: designway
description: "Required first step for any UI you write: a website, landing page, pricing page, dashboard, admin panel, docs page, HTML email, slide deck, report or app screen, in HTML, CSS, JSX or Tailwind, even when the request never says \"design\". Invoke it before writing markup: it picks a measured design system from a real product with the Designway tools (search_styles, get_style), then checks the finished page with critique and fixes contrast, AI-default looks and type or radius sprawl."
---

# Designway: pick a real system, build, then check

The Designway MCP server holds measured design systems: colors, type scale, spacing, radii and rules taken from real websites, decks, emails, dashboards and docs. Use it so the UI comes from a proven system instead of default AI styling.

If the Designway tools are not loaded yet, search your tools for "designway" first. If they need sign-in, tell the user to run `/mcp`, pick designway, and choose Authenticate.

## 0. Read the brief (one line, before any tool call)

Write one line for yourself: **"Reading this as: <page kind> for <audience>, with a <tone> feel; constraints: <quiet constraints>."** Quiet constraints are things like a regulated or trust-first market, older or non-technical users, a local business, a kids' product, or a brand color. The audience and these constraints decide the look, not your default taste and not the most striking reference.

## 1. Find a style (before writing any markup)

Call `search_styles` with that read in plain words: the product, its audience, the feel and the constraints. Set `kind` to match the deliverable:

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

Add a filter (`theme`, `accent`, `corners`, `font`, `mood`) only when the user asked for it. Each hit comes with a thumbnail of its first screen: look at them. Pick by fit first, looks second: the hit whose product, audience and mood are closest to your read. You will follow its look closely, so a furniture shop should follow a calm retail page, not a gadget launch, and an operations tool for enterprises should follow a sober B2B product, not a playful consumer brand. If no hit's product and audience are close, search again (other words, `exclude` the ids shown) before settling. If two hits are close, `compare_styles` shows them side by side; if the pick is near but not right, `similar_styles` gives alternatives.

## 1b. Every page: one system, many references

- **Identity from one style.** Colors, type, spacing and radii come from the single style you picked (or `adapt_style` with the brand color). Never mix tokens from several styles: that reads as a patchwork, not as original.
- **Structure from many.** Before you write any page, the home or landing page too (`page_type: "Home page"`), call `page_patterns` with its page type and your style id. It returns the outline real pages of that type share and, for each section, crops of how two real pages close to your style built it; pass `sections` to see the ones your brief needs (for example `["hero", "plans", "testimonials", "faq"]`). Use them: give each section the composition of one of its references (layout, hierarchy, how content is grouped and shown), so the page draws on several real sites, while type, colors, density and surfaces stay your one style. Never take their words, names or images.
- **Matching deck, email or docs.** Call `similar_styles` with your style id and `kind` set to `slides`, `email` or `docs`, so every deliverable reads as one brand.
- **More options.** Results are spread across different directions on purpose: pick the one that fits the brief, not automatically the first. To see others, search again with `exclude` set to the ids already shown.

## 2. Read it

- `get_style` with `format: "brief"`: it returns screenshots of the reference page plus its measured rules. Look at the screenshots closely; they are the target look.
- Then the format you will build with:
  - `tokens_css` for plain CSS
  - `tailwind` for a Tailwind project
  - `design_tokens` when the user wants tokens for Figma or Style Dictionary
  - `motion` before adding transitions or animation
  - `email` for an email
  - `slides` for a deck
- If the user has a brand color, call `adapt_style` with it (`format: "tailwind"` for Tailwind) and build with those tokens instead of swapping the accent by hand. It keeps the brand AA-accessible and tells you which tokens to use for buttons, links and tints.

## 3. Build

The style gives you the system. The brief still deserves a page with character and full content.

- **Deliver the whole brief.** Build every section and state the brief lists, with specific, believable copy for that product and audience. Never cut content to keep a page tidy.
- **Use the system as given.** Take the style's neutrals, type scale, spacing and radii. Use its typefaces, or the free alternatives it names. Don't fall back to Inter or the system font unless the style uses them.
- **Give the page a point of view.** Use at least one bold, memorable moment that fits the brand: a striking hero, a confident type size, a color band, an unusual layout. Vary layouts from section to section. A measured system is not a reason to play safe or center everything in cards.
- **Look like the reference, serve the brief.** Take the reference's headline treatment, density, section rhythm, surfaces and signature moves through the whole page, so someone who knows it sees the family resemblance. Where the reference and the brief conflict, the brief wins: build everything the brief asks for, and leave behind what belongs to the reference's own product (its photos, device mockups, promo banners).
- **Brand color.** If the user gave a brand color, it takes the accent role. Otherwise keep the reference's accent only if it suits the user's product and tone; if not, pick one that does, in the same role.
- **Skip the AI defaults.** These make a page read as generated, whatever the style:
  - a small uppercase label above every section heading (use one on at most a third of the sections);
  - a hero headline that wraps to 4+ lines, or a hero so tall the main button is below the first screen;
  - the same row of 3–4 equal cards for section after section (vary the composition);
  - sections that flip between light and dark grounds (keep one theme; one deliberate band at most);
  - several unrelated tinted blocks (one tint family unless the brief wants a multi-color look);
  - long testimonials (1–3 lines, with name, role and company) and invented precise metrics.
- **Visible by default.** No scroll-triggered reveals that start at opacity 0 or scale 0: screenshots, print and previews would show blanks. Charts must draw their data on load.
- **Nothing borrowed.** Never copy the reference site's name, logo, imagery or copy.
- **Accessible charts and labels.** Give a chart `role="img"` and an `aria-label` that states what it shows; put `aria-label` only on elements that have a role (a button, a link, an svg with `role="img"`), never on a plain div or span.

## 4. Critique, then fix without flattening

When the page exists, call `critique` with `style` set to the id you used.

- **Page is served** (localhost or deployed): pass `url`.
- **Local file, with the npx (local) server:** pass `file`.
- **Otherwise:** pass the **complete** HTML document in `html`. Never shorten or summarize it: critique measures only what it receives, so a trimmed page gives a wrong score.
- **Several pages:** run critique once per important page.
- **Responsive work:** run again with `width: 390`.

Critique checks rules, not taste: contrast, AI-default fingerprints (including the defaults listed above), layout bugs (text on text, sideways scroll, empty charts, a lone item on a grid row, content hidden until scroll) and consistency.

- **Fix narrowly.** Fix every high and medium finding by changing only what it names: darken that text, give those elements room, fix that chart.
- **Never flatten.** Never delete sections, shorten copy, or swap a bold layout for a centered-card template to raise the score. A 90 with character beats a 100 that looks like a template.
- **Re-check once.** Run critique once more.
- **Last look.** Read your page top to bottom once: every item from the brief is there, nothing overlaps or is cut off.

Tell the user the style you used and the final score.
