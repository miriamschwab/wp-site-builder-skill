# Phase 1: Static Prototype Standards

## Purpose

The prototype resolves all design decisions before WordPress complexity is introduced. It must be complete enough that a client can review and approve the full design, and clean enough that converting it to a WordPress theme is straightforward.

## File Structure

```
prototype/
├── index.html          — Homepage
├── about.html          — About page
├── [page].html         — One file per page
├── assets/
│   ├── css/
│   │   └── main.css    — Single shared stylesheet
│   ├── fonts/          — Self-hosted .woff2 files
│   └── js/
│       └── main.js     — Single shared script
```

Keep it flat. One CSS file, one JS file, shared across all pages. This prevents the drift where nav looks slightly different on page 3 or the footer font changes on the contact page. That drift is a signal the prototype isn't ready for conversion.

## HTML Standards

- Use semantic elements: `<nav>`, `<main>`, `<article>`, `<section>`, `<header>`, `<footer>`, `<aside>`
- Every page must have a `<main id="main-content">` element
- Every page must have a skip link: `<a class="skip-link" href="#main-content">Skip to content</a>` as the first element in `<body>`
- Images must have descriptive `alt` attributes. Decorative images get `alt=""`
- `<nav>` elements must have `aria-label` attributes when there are multiple nav regions on the page (e.g. `aria-label="Primary"` for the main nav, `aria-label="Social links"` for footer links)
- Heading hierarchy must be logical. One `<h1>` per page. Don't skip levels.
- Interactive elements (buttons, links) must have accessible labels. Icon-only buttons need `aria-label`.
- SVG icons used decoratively must have `aria-hidden="true" focusable="false"`

## CSS Standards

**Custom properties for everything:**
```css
:root {
  --bg: #FAFAF8;
  --text: #0A0A0A;
  --accent: #FF3F00;
  --accent-text: #B52B00;  /* Darker version for text — must pass AA contrast */
  --border: rgba(0,0,0,0.09);
  --mono: 'IBM Plex Mono', monospace;
  --serif: 'Georgia', serif;
  --max: 1080px;
}
```

Always create a separate `--accent-text` variable for text uses of the accent color. The decorative accent and the accessible text color are almost never the same value. Check contrast ratios: 4.5:1 minimum for body text against its background (WCAG AA).

**Dark mode:**
```css
[data-theme="dark"] {
  --bg: #0D0D0D;
  --text: #F0EDE8;
  /* etc. */
}
```

Wire to `localStorage` and system preference in JS. Toggle via `data-theme` attribute on `<html>`, not by adding/removing a class on `<body>`.

**No magic numbers.** If a value appears more than once, it should be a variable. Spacing, border-radius, font sizes — all variables.

**Fonts:**

Self-host fonts in the prototype, the same way the finished theme will: put the `.woff2` files in `assets/fonts/` and declare them with `@font-face` in `main.css`, with `font-display: swap`. Doing it from the start means the prototype loads the way the live site will and there's nothing to convert later. See "Self-Hosting Fonts" in `references/performance-accessibility.md` for how to get the files and keep Google's unicode-range subsets.

```css
@font-face {
  font-family: 'IBM Plex Mono';
  src: url('../fonts/ibm-plex-mono-400.woff2') format('woff2');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
```

Preload only the one or two files used above the fold. If self-hosting isn't possible, use the Google Fonts fallback in `references/performance-accessibility.md` (preconnect plus a `<link>` tag, never CSS `@import`).

Use `swap`, not `optional`. `optional` causes inconsistent rendering across pages when network conditions vary.

**Responsive:**
```css
.container {
  max-width: var(--max);
  margin: 0 auto;
  padding: 0 40px;
}

@media (max-width: 640px) {
  .container { padding: 0 20px; }
}
```

Check the nav at mobile widths. A fixed-height nav with all links in a single row will clip content on small screens. Plan for a stacked or scrollable nav at ≤640px. Do not use hamburger menus unless the client specifically requests one — they hide navigation and add interaction cost.

## JavaScript Standards

One file. Use IIFEs or function scope to avoid polluting the global namespace.

```js
/* main.js */

/* Dark mode — run immediately to avoid flash */
(function () {
  var saved = localStorage.getItem('theme');
  var prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
  if (saved === 'dark' || (!saved && prefersDark)) {
    document.documentElement.setAttribute('data-theme', 'dark');
  }
})();

document.addEventListener('DOMContentLoaded', function () {
  // everything else
});
```

Dark mode JS must run **before** `DOMContentLoaded` to prevent a flash of the wrong theme on page load.

Event listeners on `mousemove` or scroll should use `{ passive: true }` for performance.

Animation loops (`requestAnimationFrame`) should use `transform` and `opacity` for GPU-composited changes. Do not animate `top`, `left`, `width`, or `height` — these trigger layout recalculation.

## Images

All images used in the prototype should be at the correct display size, not larger. A headshot displayed at 400px wide does not need to be a 1200px file. Over-sized images are the single most common cause of poor PageSpeed scores.

Rule of thumb: serve at 2× the maximum display width for retina screens. A 400px display width → 800px image file.

Add `width` and `height` attributes to all `<img>` tags so the browser can reserve layout space before the image loads:
```html
<img src="headshot.jpg" alt="..." width="800" height="640">
```

For the LCP image (the largest image visible on initial load — usually a hero photo), add `fetchpriority="high"`:
```html
<img src="hero.jpg" alt="..." width="800" height="640" fetchpriority="high">
```

## Every Section Shows Something

A homepage built from sections that each hold a title, a sentence and a button looks like every other site, because it has nothing specific to show. Each section should put real, useful material in front of the visitor: the talks with their topics and lengths, the plugin's actual settings screen, the menu with prices, the project with its before and after.

**Write a content note for each section before styling it.** One sentence: what the visitor sees there and what it helps them do. For example:

- "Three talk topics, each with a short summary, typical length and a photo from a past event, so an organizer can see what fits their conference."
- "The plugin's settings screen with the three options most people change, so a site owner can tell how much setup it needs."
- "Next month's workshop dates with seats left, so someone can pick a date without emailing."

If the note can't name anything beyond a title and a button, the section isn't ready. Get the material from the person, fold the button into a section that has material, or suggest cutting the section. If the person asked for that section specifically, keep it and note what it still needs.

**Pick the key section.** One section is where the visitor works out whether this is right for them (see the brief in SKILL.md). Give it the most space and the most concrete content. Let the sections around it be lighter and laid out differently, so the page doesn't repeat one pattern.

**Only real content.** Quotes, client logos, numbers and credentials come from the person, with their permission. If something's missing, leave the section short and honest and add the gap to the handoff doc. Don't invent a quote and attribute it to anyone.

**Check the rendered page.** Take a full-page capture at desktop and at 375px with menus closed. If the sections blur into a stack of titles and links, rework them before showing the person.

Keep the content notes in the project state (see SKILL.md) so they carry over to the WordPress templates.

## Completeness Checklist Before Conversion

Before converting to WordPress, confirm:
- [ ] All pages render correctly and consistently
- [ ] Dark mode works on all pages
- [ ] Nav is correct on all pages — same structure, same styling
- [ ] Footer is correct on all pages
- [ ] Fully responsive — tested at 375px, 640px, 960px
- [ ] No horizontal overflow at 375px — with the mobile nav **open** as well as closed
- [ ] Every shape/media utility class checked on each element type it is used on, not just one (see "CSS Traps That Fail Silently")
- [ ] Every homepage section has a content note and shows real material (see "Every Section Shows Something")
- [ ] The key section is easy to spot at a glance on desktop and phone
- [ ] No invented testimonials, numbers or credentials; missing material is listed in the handoff doc
- [ ] No page-specific CSS or JS (everything is in shared files)
- [ ] Fonts self-hosted from `assets/fonts/`, no third-party font requests
- [ ] All images sized appropriately
- [ ] No console errors
- [ ] Semantic HTML with correct heading hierarchy
- [ ] Skip link present and functional
- [ ] Color contrast passes AA for all text

---

## CSS Traps That Fail Silently

Two layout bugs that produce no error, no console warning, and no obvious symptom in the source — they only show up when you look at the rendered page. Both were found in a real client build after the CSS "looked right".

### `aspect-ratio` is ignored on inline elements

`aspect-ratio` has no effect on an inline box. A utility class that sets it works perfectly on the `<div>`s you tested and collapses to a thin strip the moment the same class lands on a `<span>`.

```css
/* Broken wherever this class is used on a <span> */
.swatch { aspect-ratio: 1; background: ...; }

/* Fixed */
.swatch { display: block; aspect-ratio: 1; background: ...; }
```

This bites specifically with reusable "shape" or "media" classes, because those get applied to whatever element is semantically correct at each call site — a `<div>` in a card, a `<span>` inside an `<a>` or a table cell. The class works in one place and silently fails in another.

**Rule:** any utility class that sets `aspect-ratio`, `width`, `height`, or `padding`-based sizing must also set `display: block` (or `flex`/`grid`). Don't rely on the element it happens to be used on.

### A `width: 100%` flex child needs `flex-wrap` to get its own line

Giving a flex child `width: 100%` and a high `order` does **not** move it to a new line. Without `flex-wrap: wrap` on the container, flexbox keeps every child on one line and the 100%-wide child overflows the page horizontally instead.

```css
/* Broken: nav cannot drop below the logo, it overflows sideways */
.site-header .wrap { display: flex; align-items: center; }
.site-nav { order: 10; width: 100%; }

/* Fixed */
.site-header .wrap { display: flex; align-items: center; flex-wrap: wrap; }
```

This is the standard mobile-header pattern — logo and controls on the first row, expanded nav on a second row — so it is easy to write and easy to miss. It hides during testing because the nav is usually collapsed by default: the overflow only appears once someone opens the menu.

**Rule:** when a flex child is `width: 100%`, `flex-wrap: wrap` on the parent is load-bearing, not cosmetic. Comment it as such so it does not get "tidied up" later. And when testing a mobile nav, test it *open* — check `document.documentElement.scrollWidth > clientWidth` in both states.

### Why these are worth a checklist item

Neither bug is visible in the stylesheet, and neither throws. The only way to catch them is to render the page and measure it — which is why the two corresponding items are in the Completeness Checklist above.
