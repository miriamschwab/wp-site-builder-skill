---
name: wp-site-builder
description: >
  Use this skill whenever someone wants to build a website that will run on WordPress, whether they're starting from scratch, have a design brief, or want to convert an existing static site. Triggers on any request involving: building a WordPress theme, creating a personal site, building a portfolio or professional site, converting a design to WordPress, or building any content-managed website. This skill covers the full process from static HTML/CSS prototype through to a production-ready WordPress theme, with explicit standards for content management architecture, performance, and accessibility. Use it even if the user just says "build me a site" or "I need a WordPress theme" — do not skip phases or abbreviate the process.
---

# WordPress Site Builder

A complete process for building production-quality WordPress sites, from initial prototype through to a live, maintainable theme. Covers both the design/prototyping phase and the WordPress conversion phase, with detailed standards for each.

## Overview

The process has two phases:

1. **Static prototype** — Build the complete design in HTML/CSS/vanilla JS first. No WordPress, no frameworks.
2. **WordPress theme** — Convert the prototype to a fully functional WP theme using native WordPress patterns throughout.

Do not skip the prototype phase. It produces better themes because design decisions are resolved before the complexity of WordPress is introduced. It also gives the client something tangible to review before any CMS work begins.

Read the reference files when you reach each phase:
- `references/phase1-prototype.md` — Detailed standards for the static prototype
- `references/design-guidance.md` — What to decide before the CSS: the brief, planning the homepage, references, images and type
- `references/phase2-wordpress.md` — Complete WordPress theme architecture
- `references/content-management.md` — **Content management patterns — read this before writing any template**
- `references/performance-accessibility.md` — Performance, accessibility, and agent-readiness standards

---

## Phase 1: Static Prototype

**Before writing any code**, gather:
- Who the site is for, what a visitor is trying to work out, and the one action you want them to take next
- Site structure (pages, sections, content types)
- Aesthetic direction (color palette, typography preferences, vibe/mood)
- A photo or headshot if it's a personal/portfolio site, and any other real photography or material the site will use
- Any reference sites the person likes, and what specifically they like about each

What the visitor is trying to work out shapes the whole page: the headline, the section order and the main action. One section, the key section, is where they work it out, so it gets the most space and the most concrete content (talk topics with lengths, a plugin's real settings, workshop dates with seats left). See `references/design-guidance.md`.

**Decide the design by comparison.** For a new site, don't iterate on one direction from a verbal description. Render the options side by side in one labelled HTML file and let the person pick:

1. **Direction** — 2-3 visually distinct homepage openings (palette, type, layout). Skip this round if the direction is already settled.
2. **Hero** — 3-5 layouts of the chosen direction with the same image, words and fonts, varying only placement, framing and grouping.
3. **Header** — 3-4 header structures over the chosen hero, using the real destinations and primary action.

Change one thing per round and hold everything else fixed, so each choice is easy. Record each answer in the project state (below) before building the next round. Keep the rounds short: their job is to settle the opening quickly, then build the full prototype from it.

For scope or requirements that are ambiguous, ask one question at a time rather than a long upfront questionnaire — prioritize whichever answer would change the site structure or template architecture, not cosmetic details.

Build the prototype as a set of HTML files with a shared CSS file and a single JS file. See `references/phase1-prototype.md` for full standards.

**Non-negotiables at prototype stage:**
- Vanilla JS only. No React, Vue, or JS frameworks of any kind.
- No CSS frameworks (no Tailwind, Bootstrap). Write the CSS from scratch.
- Semantic HTML throughout. Use `<nav>`, `<main>`, `<article>`, `<section>`, `<header>`, `<footer>` correctly.
- All pages must share the same nav, footer, fonts, and color palette.
- Dark mode toggle if the design calls for it — wire it to `localStorage` and `data-theme` attribute on `<html>`.
- CSS custom properties (`--variable-name`) for all colors, fonts, and spacing values. No magic numbers scattered through the stylesheet.
- Mobile-first or at minimum fully responsive. Check at 375px, 640px, 960px, and 1280px.
- Every section shows real material the visitor can use, not just a title, a sentence and a button. See "Every Section Shows Something" in `references/phase1-prototype.md`.

---

## Phase 2: WordPress Theme

After the prototype is approved, convert it to a WordPress theme. See `references/phase2-wordpress.md` for the full file structure and template patterns.

**Read `references/content-management.md` before writing a single template file.** Content management architecture is the decision that determines whether the theme is maintainable or not. Get it wrong and every piece of content requires a developer to change.

**Non-negotiables at WordPress stage:**
- Every piece of editable text must be editable from the WordPress admin without touching code.
- Use the correct WordPress mechanism for each type of content (see content management reference).
- Register ACF fields in code (`acf_add_local_field_group()`), not via the ACF UI. Fields registered in code are part of the theme and travel with it.
- Custom post types registered in `functions.php`, not via plugins.
- All assets enqueued via `wp_enqueue_style()` and `wp_enqueue_script()`, never hardcoded in templates.
- The theme must include `wp_head()` and `wp_body_open()` and `wp_footer()` in the correct locations.
- Featured images used as the native mechanism for page/post photography wherever possible.
- When building into a site that already exists (through an MCP connection, REST or the editor), follow "Building Into an Existing Site" in `references/phase2-wordpress.md`: inspect first, reuse IDs, check blocks reopen cleanly in the editor, and keep the site's visibility until an explicit launch decision.
- Add the agent-readiness fundamentals (feed discovery, theme-color/color-scheme meta, prefers-reduced-motion) — see "Agent Readiness" in `references/performance-accessibility.md`. Do this by default on every build, not just when a client asks.
- Add the full favicon/app-icon set and web app manifest (ico linked first for older Safari, a real PNG apple-touch-icon, core's `wp_site_icon()` removed, and the `favicon.ico`-at-docroot nginx gotcha) — see "Favicons, App Icons, and Web App Manifest" in `references/performance-accessibility.md`. Do this by default on every build.
- Keep CLS at 0: render conditional UI server-side instead of revealing it with JS, load third-party widgets on first interaction with a fallback link and reserved space, and leave speculative loading to WordPress core (tune it with `wp_speculation_rules_configuration`) — see "Layout Shift After Load", "Third-Party Widgets and Buttons" and "Page Speed: Speculative Loading" in `references/performance-accessibility.md`.
- Self-host fonts by default rather than loading from Google Fonts' CDN; use `scrollbar-gutter: stable`, `dvh`/`svh` for full-viewport layouts, `text-wrap: balance`/`pretty`, and `font-size: 16px`+ on mobile form inputs — see "Performance" and "Accessibility" in `references/performance-accessibility.md`.
- Build post pagination as a labelled `<nav>` with screen-reader text for the page numbers and prev/next arrows, keep self-referencing canonicals on paginated pages, and 404 the phantom `/page/N/` URLs WordPress answers on singular content — see "Pagination: SEO and accessibility" in `references/performance-accessibility.md`.

---

## Project State

Keep one record of every decision the build depends on, so a new session or a retry picks up where things stopped instead of redoing choices or creating duplicates. For a real project it lives in the handoff doc (the five pillar docs); for a quick build, a `project-state.json` in the project folder is enough.

Record:
- The brief: audience, what the visitor is trying to work out, primary action, language
- Each design choice and what it was chosen from (direction, hero, header), with the file it came from
- Palette and type as exact values and font files
- Homepage sections in order, each with its one-line content note
- Asset paths and, once in WordPress, page, media, menu and term IDs with their permalinks
- Approvals: what was approved and which version of the prototype it was
- The target site and its visibility (local, staging, private, live)
- The last thing verified and how

Read it before acting at the start of any session, and on any retry reuse the IDs it holds before creating anything new.

---

## Delivering the Theme

Deliver as a `.zip` file containing only the theme folder. The zip should install directly via Appearance → Themes → Add New → Upload.

Also deliver any WordPress XML import files (WXR format) as separate files for initial content population. These go to Tools → Import, not into the theme zip. Clearly document which file goes where.

---

## Reference Files

| File | When to read |
|------|-------------|
| `references/phase1-prototype.md` | Before writing prototype HTML/CSS |
| `references/design-guidance.md` | At the start of Phase 1, before the first comparison round, and again when planning the homepage sections |
| `references/phase2-wordpress.md` | Before converting to WordPress theme |
| `references/content-management.md` | Before writing any template — read this first |
| `references/performance-accessibility.md` | Before finalizing either phase — also covers favicons/app icons/web app manifest, agent-readiness (feed discovery, theme-color, reduced-motion, and when to reach for the standard plugins vs. hand-rolling), self-hosted fonts, layout details (scrollbar-gutter, dvh/svh, text-wrap, rem type), layout shift after load, third-party widgets loaded on first interaction, core speculative loading, and pagination (SEO + accessible markup) |

---

## Updating This Skill

**At the end of every working session, always ask:** did we discover anything that should be added to this skill?

This skill is only valuable if it stays current. Information discovered in the course of a real build — bugs, workarounds, patterns that worked, patterns that didn't — is exactly what makes it useful for future projects. If that information isn't captured here, it's lost.

**What belongs in the skill (add it to the relevant reference file):**
- Hosting-specific constraints or gotchas (e.g. CDN caching behaviour on managed hosts)
- WordPress patterns that worked well or caused unexpected problems
- Performance or accessibility techniques discovered in practice
- CSS/JS patterns for specific UI challenges (mobile nav, modals, scroll animations)
- Security patterns and escaping rules
- Any "I wish I'd known this at the start" discoveries

**What does NOT belong in the skill:**
- Client-specific content (post copy, image URLs, specific page titles)
- One-off decisions that are unlikely to recur on other sites
- Version numbers of specific theme deliveries

**How to update:** Append new findings to the appropriate reference file under a clear `## Heading`. Don't edit existing content unless it's wrong — add new sections. Then repackage the skill zip and deliver it alongside the project docs.

The goal is that a future session building a different WordPress site should benefit from everything learned in every previous session.

## Keeping a public copy in sync

If you keep a private copy of this skill and publish a public one (as this repo is), update the public copy in the same session as every change to the private one, so it keeps getting better as lessons are learned.

1. **Write the public version without private details.** When bringing the change over to the public copy, leave out:
   - client, site or project names that aren't already public
   - internal details of your employer or clients (plans, people, internal tools or docs)
   - emails, API keys, tokens, URLs of private or staging sites
   - local file paths and machine-specific setup

   Bring over the lesson itself, in general terms, not the story of the project it came from.

   Skip a lesson that only matters for one product's quirk (a bug in one specific tool, for example). Making it generic doesn't make it useful.
2. **Check the diff, then get approval before pushing.** Read the full diff once more for anything private that slipped through, then show it to the skill's owner and push only after they say yes.
3. **Commit and push** with a message that says what was learned (e.g. "Anchor token regexes with \A and \z").

If the public copy can't be updated in that session, say so at the end of the session so it isn't forgotten.

---

