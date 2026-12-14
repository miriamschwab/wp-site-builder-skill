# Performance and Accessibility Standards

Both phases. These standards apply to the prototype and carry forward into the WordPress theme. Many of the biggest performance and accessibility problems in finished sites are introduced in the prototype and never fixed because they become invisible once the design is working.

---

## Performance

### Images — The Highest-Impact Optimization

Images are almost always the single biggest cause of poor PageSpeed scores. The most common mistake is including images at full original resolution without compression or resizing.

**Rules:**
- Serve images at 2× the maximum display width (for retina screens). A photo displayed at 400px wide → 800px image file.
- Compress JPEGs to quality 75-80. This is imperceptible to the human eye at normal viewing sizes and typically reduces file size by 60-80%.
- Add `width` and `height` attributes to every `<img>` tag. This lets the browser reserve layout space before the image loads, preventing Cumulative Layout Shift (CLS).
- For the LCP element (the largest image visible on initial page load), add `fetchpriority="high"`.
- For images below the fold, add `loading="lazy"`.

```html
<!-- Hero image — LCP element, above fold -->
<img src="hero.jpg" alt="..." width="800" height="600" fetchpriority="high">

<!-- Images below fold -->
<img src="card.jpg" alt="..." width="400" height="300" loading="lazy">
```

**What not to do:** Never bundle a raw original image from a camera into a theme. Camera photos are typically 4-12MB. A 1.2MB headshot will cause an LCP of 9+ seconds on a slow mobile connection.

**Block editor images and `$content_width`:**
WordPress generates `srcset` and `sizes` attributes automatically for images attached to posts via the media library. But without a `$content_width` declaration, it doesn't know how wide your content column is and may serve oversized images. Set it in `functions.php`:
```php
add_action( 'after_setup_theme', function() {
    $GLOBALS['content_width'] = 700; // match your .post-body max-width
}, 0 );
```
This only helps images properly inserted via the media library. Images added as raw URLs (by pasting a URL into the block editor rather than uploading) have no attachment ID — WordPress generates no `srcset` for them at all. The fix is content-side: delete and re-insert via the media library.

**First image in a loop:**
When rendering a grid of cards in a loop, the first card's image is likely the LCP element. Pass a flag to the template part and add `fetchpriority="high"` and `loading="eager"` to it:
```php
$i = 0;
while ( $query->have_posts() ) {
    $query->the_post();
    get_template_part( 'template-parts/card', null, [ 'is_first' => $i === 0 ] );
    $i++;
}
```
```php
// Inside template-parts/card.php
$is_first = $args['is_first'] ?? false;
the_post_thumbnail( 'medium_large', [
    'fetchpriority' => $is_first ? 'high' : 'auto',
    'loading'       => $is_first ? 'eager' : 'lazy',
] );
```

**Hero images on page templates:**
For page-specific hero images (About page photo, Contact page photo), output a `<link rel="preload" as="image">` via `wp_head` — not placed in the template body. A preload hint placed in the `<body>` is invalid HTML and browsers deprioritize or ignore it, which can actively worsen LCP scores.

```php
// In functions.php — preload hero images for pages that have them
add_action( 'wp_head', function() {
    if ( is_page( 'about' ) ) {
        $page    = get_page_by_path( 'about' );
        $img_url = $page ? get_the_post_thumbnail_url( $page->ID, 'large' ) : '';
        if ( $img_url ) {
            echo '<link rel="preload" as="image" href="' . esc_url( $img_url ) . '">' . "\n";
        }
    }
    if ( is_page( 'contact' ) ) {
        $page    = get_page_by_path( 'contact' );
        $img_url = $page ? get_the_post_thumbnail_url( $page->ID, 'large' ) : '';
        if ( $img_url ) {
            echo '<link rel="preload" as="image" href="' . esc_url( $img_url ) . '">' . "\n";
        }
    }
}, 2 );
```

In the template itself, add `fetchpriority="high"` and `loading="eager"` to the hero `<img>` tag directly — the preload hint and the fetch attributes work together:

```php
// In page-about.php
<img src="<?php echo esc_url( get_the_post_thumbnail_url( get_the_ID(), 'large' ) ); ?>"
     alt="<?php the_title(); ?>"
     fetchpriority="high"
     loading="eager">
```

**Critical:** Never place `<link rel="preload">` tags in the `<body>` of a template file. Even if it appears to work in testing, it is invalid HTML and browsers may ignore or deprioritize it. Confirmed regression: body-placed preload made About page LCP go from 3.6s to 4.7s. The correct location is always `wp_head`.

### CSS Delivery

CSS blocks rendering by default. Minimize the impact:

1. **Minify the CSS file before shipping.** Strip all comments, whitespace, and blank lines. A 34KB unminified stylesheet becomes ~25KB minified — a 26% reduction.
2. **Remove unused WordPress stylesheets.** WordPress loads the block library CSS on every page by default. Custom themes that don't use Gutenberg blocks don't need it:
```php
add_action( 'wp_enqueue_scripts', function() {
    wp_dequeue_style( 'wp-block-library' );
    wp_dequeue_style( 'wp-block-library-theme' );
    wp_dequeue_style( 'global-styles' );
}, 100 );
```

**Dequeuing `global-styles` silently disables every block-editor preset — plan for it.** `global-styles` is
what defines the `--wp--preset--*` custom properties and the `.has-*-color` / `.has-*-font-size` utility
classes. Drop it and those classes still get written into `post_content` by the editor, but resolve to
nothing. The content looks right in the editor and renders unstyled on the front end.

This is not a reason to keep the stylesheet — it is a reason to **style the element, not the class**, for
anything the client will author with the editor's colour, size or highlight controls:

```php
/* Highlight button writes <mark ... style="background-color:rgba(0,0,0,0)" class="has-x-color">.
   !important is required: it beats the transparent background the editor inlines.
   color:inherit is required: the colour class is undefined once global-styles is gone. */
.post-body mark { background: rgba(255,63,0,0.18) !important; color: inherit; padding: 1px 3px; }
```

Two traps worth knowing before you debug this:

- **The editor writes a literal transparent inline `background-color`** on `<mark>`. An inline style beats any
  stylesheet rule, so `!important` here is structural, not sloppy.
- **It presents as "the editor is broken."** The client picks a colour, saves, and sees nothing. Check whether
  `global-styles` is dequeued *before* investigating the editor. The fix is an element-level rule scoped to the
  new container — never re-enqueue `global-styles` to rescue one sentence, which undoes the performance win
  site-wide.

Scope every such rule to the containers that actually render authored content (`.post-body`, a hero bio, and
so on). A rule added for post bodies will not reach a `<mark>` anywhere else on the site.

### JavaScript Delivery

JavaScript blocks rendering if loaded synchronously in the `<head>`. Use `defer`:
```php
wp_enqueue_script( 'theme-main', $url, [], $ver, [
    'in_footer' => true,
    'strategy'  => 'defer',
] );
```

Deferred scripts run after HTML parsing is complete, in document order, without blocking paint.

### Self-Hosting Fonts (preferred over Google Fonts CDN)

Self-host fonts by default instead of loading from Google Fonts' CDN — it removes a third-party request entirely and gives full control over subsetting.

- Fetch the actual CSS from `fonts.googleapis.com/css2?family=...` with a modern browser user-agent to get the real `.woff2` URLs (Google splits by unicode-range per subset — preserve that structure, just point `src` at local files).
- Trim to the subsets actually needed (usually `latin` + `latin-ext` for English-language sites — drop Cyrillic/Vietnamese/Greek unless genuinely needed). This typically cuts the self-hosted payload roughly in half.
- Preload only the 1-2 font files needed for above-the-fold text (body copy + primary heading).

If self-hosting isn't feasible on a given project (tight timeline, a font license that requires CDN delivery), fall back to the async-loading pattern below — it's still far better than a blocking `@import`.

### Google Fonts (fallback — when self-hosting isn't feasible)

Never load Google Fonts via CSS `@import`. This creates a blocking chain: the browser downloads CSS → parses it → discovers the import → then starts fetching fonts.

**Best approach — async loading (non-render-blocking):**
```php
function theme_fonts() {
    $url = 'https://fonts.googleapis.com/css2?family=...&display=swap';
    echo '<link rel="preconnect" href="https://fonts.googleapis.com">' . "\n";
    echo '<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>' . "\n";
    echo '<link rel="preload" as="style" href="' . esc_url( $url ) . '">' . "\n";
    // IMPORTANT: Use PHP close tag (not echo) for the link with onload
    // — single quotes in onload="this.media='all'" cause PHP fatal errors inside echo strings
    ?>
    <link rel="stylesheet" href="<?php echo esc_url( $url ); ?>" media="print" onload="this.media='all'">
    <noscript><link rel="stylesheet" href="<?php echo esc_url( $url ); ?>"></noscript>
    <?php
}
add_action( 'wp_head', 'theme_fonts', 1 );
```

The `media="print"` trick: browser fetches the stylesheet without blocking render. `onload` switches it to `media="all"` once downloaded. `<noscript>` covers JS-disabled browsers.

**Fallback approach — still better than @import:**
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=...&display=swap">
```

Use `display=swap` (not `display=optional`). `optional` causes the browser to skip web fonts when the network is slow, producing inconsistent rendering across pages and sessions.

**The LCP trap on sparse pages:** On a page with minimal content and no images, the LCP element is often a heading in a web font. LCP is timestamped when the element becomes visible — which on a font-dependent element means waiting for the font chain to complete. This can make a nearly-empty page score worse than a content-rich page. Fix: add a hero image with `fetchpriority="high"` and `<link rel="preload">` to give the browser a fast LCP target independent of font loading.

### Animation Performance

All CSS animations and JS-driven motion should use only `transform` and `opacity`. These run on the GPU compositor thread and do not trigger layout recalculation.

**Do not animate:** `top`, `left`, `width`, `height`, `margin`, `padding`, `font-size` — these all trigger layout and are expensive.

For `requestAnimationFrame` cursor effects or scroll animations:
- Use `transform: translate()` for positioning instead of `left`/`top`
- Add `will-change: transform, opacity` on elements you'll animate
- Add `{ passive: true }` to `mousemove` and `scroll` event listeners

### Layout and Rendering Details

Small, low-risk CSS additions worth including by default on every build:

- `scrollbar-gutter: stable` on `html` — prevents layout shift when a page's content height crosses the scrollbar-appearance threshold.
- Prefer `dvh`/`svh` over `vh` for any full-viewport-height layout (`min-height: 100vh`) — fixes the mobile Safari address-bar jump. Always pair with a plain `vh` fallback declared first (unsupported browsers ignore the invalid `dvh` line and keep the `vh` one).
- `text-wrap: balance` on headings, `text-wrap: pretty` on paragraphs — pure progressive enhancement, safe to apply globally, unsupported browsers just ignore it.
- `overflow-wrap: break-word` on any container that holds user-entered prose — post content, CPT text fields, ACF textareas. A single unbreakable token (a long URL, a code identifier) is wider than a phone viewport and cannot wrap without it. Pair it with `min-width: 0` on **flex children that hold text**: flex items default to `min-width: auto`, which refuses to shrink below the widest unbreakable word, so the text pushes its container open no matter what `max-width` says.
- If `body` has `overflow-x: hidden` (common, and often added to hide exactly this kind of bug), overflowing content is **clipped, not scrollable**. "The page doesn't scroll sideways" is then not evidence the layout is fine — it's evidence the symptom is hidden. Verify by measuring element widths against their container at mobile widths, not by looking for a scrollbar.
- **Size text in `rem`, not `px`.** Besides respecting the browser's default font size, it makes the 2026 `<meta name="text-scale" content="scale">` tag usable: it tells mobile browsers to apply the OS large-text setting to the page through the root font size. Only add that tag when the theme's typography is rem/em-based. On a px-based theme it can make text respond *less* to large-text settings, not more. Test with the OS large-text setting on, at 390px wide, with a layout probe for overflow.

### Layout Shift After Load

CLS target is 0 (see PageSpeed Targets). Most shifts on a custom theme come from a few patterns:

- **Don't put an element in a row whose contents JavaScript changes after load.** A button that JS reveals (`hidden` removed once a feature check or fetch completes) pushes or wraps every sibling in its row. Real case: a hero link row where an "ask me anything" button appeared about 0.3s after load moved the buttons after it and scored CLS 0.058. Decide conditional UI in PHP and render it server-side, visible or absent. If JS truly has to decide, give the slot a fixed size from the start, or put it on its own line where nothing follows it.
- **Reserve space for anything a script fills in later:** `min-height` on the container (measure the rendered height; don't guess), and `width: fit-content` if the injected widget centers itself inside its parent. A `min-height` that's even a few pixels off produces its own shift, so check after adding it.
- **Webfonts in plugin UI shift too.** A cookie-consent banner loading its own webfont (Noto Sans in one case) swapped fonts on the first visit and moved the banner's text: CLS 0.0166 on every page, only for new visitors. Preloading that font fixed the shift but cost two Lighthouse points of LCP. Forcing the banner onto `font-family: system-ui` (a small inline script that sets it inside the banner's shadow root once the element exists) removed the shift and the font request. Prefer that to preloading a font you don't otherwise use.
- **Preload only above-the-fold font files**, but include every weight used above the fold: a missing preload for a 500 or 600 weight used in the hero shows up as a small shift when it swaps in.
- **Find the culprit by measuring, not guessing.** Log `layout-shift` entries with a `PerformanceObserver` (`buffered: true`) and print each entry's `sources[].node`, plus `previousRect` / `currentRect`, in headless Chrome at mobile and desktop widths. Run it on a first visit (fresh profile, no consent cookie) as well as a repeat one. PageSpeed's lab CLS is from a single load and can miss a shift that the field data (CrUX) shows.

### PageSpeed Targets

After launch, run PageSpeed Insights on the homepage. Targets for a custom WordPress theme with analytics and at least one third-party plugin:

| Metric | Target |
|--------|--------|
| Performance (mobile) | ≥ 85 |
| Accessibility | ≥ 95 |
| Best Practices | 100 |
| SEO | 100 |
| LCP (mobile) | < 4.0s |
| CLS | 0 |
| Total Blocking Time | < 200ms |

Scores fluctuate between runs (5-10 points is normal variance). Run 2-3 times and average.

**The most common causes of low scores in order of impact:**
1. Oversized images (featured images from cameras are often 2000+ pixels wide and 200KB+)
2. Google Fonts loaded synchronously (render-blocking)
3. Unnecessary WordPress stylesheets (block library)
4. Fourth-party analytics/GTM scripts (often unavoidable)
5. Unminified CSS/JS

**How to test correctly:**
- Always test anonymously — logged-in users bypass page cache, scores will be artificially lower
- Warm the cache first: visit each page once in a browser tab, then scan
- Run 3× and look at the range — 5-10 point variance between runs is normal
- Use PageSpeed Insights (pagespeed.web.dev) as the reference source — it always runs anonymously from Google's infrastructure
- Local/admin scanner tools show cold-cache results which may be significantly lower than real visitor experience

**Server-side caching:**
Enable Redis object caching if available on your host (e.g. Elementor Hosting → Advanced → Performance). This caches database query results in memory — critical for pages that run loops (post listings, media grids). Immediate impact: pages with heavy DB queries can jump 15+ points.

---

## Accessibility

### Minimum Requirements (WCAG 2.1 AA)

**Color contrast:**
- Body text against background: minimum 4.5:1
- Large text (18pt+ or 14pt bold): minimum 3:1
- UI components (form inputs, focus indicators): minimum 3:1

**Always check:** The accent/brand color used for links, labels, and interactive elements. Vivid colors often fail contrast requirements when used as text. Create a separate, darker variable specifically for text uses:
```css
:root {
  --accent: #FF3F00;       /* decorative — buttons, borders, highlights */
  --accent-text: #B52B00;  /* text only — must pass 4.5:1 against background */
}
```

Use a contrast checker to verify. `#FF3F00` on white is 3.52:1 (fails). `#B52B00` on white is 5.1:1 (passes).

**Keyboard navigation:**
- All interactive elements reachable and operable by keyboard
- Focus indicator visible: `:focus-visible { outline: 2px solid var(--accent-text); outline-offset: 3px; }`
- Do not use `:focus { outline: none }` — this removes all keyboard navigation feedback
- Modal/lightbox: trap focus inside while open, return focus to trigger when closed

**Skip link:**
Every page must have a skip link as the first focusable element:
```html
<a class="skip-link" href="#main-content">Skip to content</a>
```
Style it to be visually hidden until focused:
```css
.skip-link {
  position: absolute;
  top: -100px;
  left: 16px;
  background: var(--accent);
  color: #fff;
  padding: 10px 20px;
  z-index: 10000;
  text-decoration: none;
  transition: top 0.2s;
}
.skip-link:focus { top: 16px; }
```

**Landmarks:**
- Use `<main id="main-content">` on every page — this is where the skip link targets
- **Both the opening `<main>` and closing `</main>` tags must be present.** A common mistake is having `</main>` in a template but forgetting the opening tag — Lighthouse flags "document does not have a main landmark" and "skip links are not focusable" when this happens.
- Use `<nav aria-label="Primary">` for the main navigation
- Use `<nav aria-label="Social links">` or similar for secondary nav regions
- When there are multiple `<nav>` elements, every one needs a distinct `aria-label`

**Images:**
- All content images: descriptive `alt` text
- Decorative images: `alt=""`
- SVG icons: `aria-hidden="true" focusable="false"` when decorative
- Icon-only buttons: `aria-label="Description of action"`

**Forms:**
- Every input must have a `<label>` element with a matching `for` attribute
- Required fields should be indicated visually and with `aria-required="true"` or `required`
- Error messages should be associated with the relevant field via `aria-describedby`
- `input`, `textarea`, and `select` need `font-size: 16px` or higher at mobile breakpoints — anything smaller triggers iOS Safari's auto-zoom on focus. If a third-party embed (payment form, newsletter signup) ships its own smaller font via injected CSS, override it with a scoped `!important` rule targeting its specific selector.

**Interactive elements:**
- Buttons that toggle state (dark mode toggle, accordion headers) should use `aria-pressed` or `aria-expanded` updated dynamically:
```js
button.setAttribute( 'aria-pressed', isActive ? 'true' : 'false' );
```

### The `display=optional` Warning

`font-display: optional` causes fonts to be skipped on slow connections, which means some users see the correct fonts and others see a system font. This inconsistency often means screen reader users and users with accessibility settings enabled (which can slow rendering) get a different visual experience. Use `display=swap` instead.

### Accessibility Scanning

After launch, run an accessibility scan. When reviewing scan results:

- **Look for genuine issues** (contrast failures, missing labels, missing landmarks) and fix them in the theme files
- **Distinguish false positives** — browser extensions inject DOM elements into pages, and some scanners flag extension-injected content as site accessibility issues. If an `<iframe>` with a `chrome-extension://` URL is flagged as missing a title, it is not a theme problem
- **Background images cause contrast false positives.** If your design uses a CSS `background-image` (dot grids, patterns, gradients) on `<body>`, accessibility scanners may evaluate the image layer as the background color and report contrast failures on text that actually passes. The fix is to add `background-color: var(--bg)` explicitly to the element containing the text — this gives the scanner a direct value to evaluate rather than computing through the image layers.
- **`aria-labelledby` on hidden dialogs is a real issue, not a false positive.** When a modal uses `hidden` attribute, its entire subtree is removed from the accessibility tree. `aria-labelledby` pointing to an element inside the hidden subtree resolves to nothing. Use `aria-label` directly on the dialog element instead.
- **Prioritize by impact** — missing form labels and poor contrast affect real users every day; some ARIA warnings are advisory only

**Interactive element contrast:**
The accent/brand color used for decorative purposes (borders, backgrounds, highlights) often fails contrast when used as text or as a button background with white text. Always test interactive elements separately:
```css
/* Decorative — borders, glows, highlights */
background: var(--accent);       /* #FF3F00 — 3.5:1, OK decoratively */

/* Interactive button with white text — must pass 4.5:1 */
background: var(--accent-text);  /* #B52B00 — 6.4:1 against white, passes */
```
Active/selected state buttons are particularly easy to miss — the active state often inverts to a solid background, which then needs to pass contrast with the button text color.

---

## Page Speed: Speculative Loading (WordPress core)

WordPress 6.8+ prints a speculation rules block on every front-end page by itself: `prefetch` with `conservative` eagerness, plus sensible exclusions (`/wp-admin/*`, `/wp-*.php`, `/wp-content/*`, query strings, `rel~=nofollow`, and the `.no-prefetch` / `.no-prerender` classes). It also turns itself off for logged-in visitors and for sites without pretty permalinks. **Don't print your own `<script type="speculationrules">`.** A theme-printed block sits alongside core's (two blocks on every page) and prerenders for logged-in users too, which core deliberately avoids.

To get faster navigation, change core's settings with its filter instead:

```php
add_filter( 'wp_speculation_rules_configuration', function( $config ) {
    // null = core has switched speculative loading off (logged-in user,
    // no pretty permalinks). Keep it off.
    if ( ! is_array( $config ) ) {
        return $config;
    }
    $config['mode']      = 'prerender'; // prefetch | prerender
    $config['eagerness'] = 'moderate';  // conservative | moderate | eager
    return $config;
} );
```

`moderate` prerenders on hover (about 200ms) or on pointer-down; `conservative` only on pointer-down; `eager` as soon as possible. Add the `no-prerender` class to links whose target page has side effects on load (logout, add-to-cart, counters).

**Skip instant.page and similar hover-prefetch scripts.** Chromium browsers already get prerendering from core's rules, Safari has link prefetch off by default (`document.createElement('link').relList.supports('prefetch')` returns `false`, so the script exits at its first check), and that leaves only Firefox. Not worth a script on every page. If a site already bundles one, check it actually works: an old hand-copied instant.page on one site never prefetched in any browser for over a year, because its same-site check compared the absolute `a.href` against a leading `/`.

**To verify:** logged out, each page should have exactly one `<script type="speculationrules">` with your mode and eagerness; logged in, none. Re-run Chrome's back/forward cache test after any change here (see "bfcache Compatibility").

**Don't combine with View Transitions** if the theme has its own scroll-triggered fade-in animations: both try to animate the page transition at once, causing double-fade jitter.

---

## Third-Party Widgets and Buttons

Third-party buttons and widgets (a "follow" or "add to favorites" button, social embeds, chat launchers, booking widgets) are usually a script tag the vendor tells you to put in the `<head>`. Don't. Load them so they cost nothing until a visitor shows intent:

- **Load on first interaction.** Inject the vendor script on the first `scroll`, `pointerdown`, `pointermove`, `keydown` or `touchstart` (`{ once: true, passive: true }`), and only on pages that have the widget's element. Lighthouse never interacts, so the lab score is unaffected; visitors who bounce never download it; anyone who scrolls gets it long before they reach the widget.
- **Put a working fallback inside the element**: a plain link to the same destination (the vendor's deeplink URL, opened with `target="_blank" rel="noopener"`). It works with no JavaScript and before the script arrives, and most vendor scripts replace the element's contents when they render.
- **Reserve its space** (`min-height`, `width: fit-content`; see "Layout Shift After Load"), and pass the theme's light/dark state to the widget if it supports one, read at load time from the same source the theme uses.
- **Widgets that render in a shadow root can't be restyled.** If the vendor's look doesn't fit a spot (a row of the site's own link buttons, for example), use a site-styled link to the vendor's deeplink there instead, and keep the vendor's own button where recognition matters.
- **Measure the post-interaction cost separately**, since Lighthouse won't see it: in headless Chrome, trigger a scroll, then record the requests and bytes the widget adds, long tasks (`PerformanceObserver` for `longtask`) at 4× CPU throttle, and layout shifts. Real case: Google's favorites button added about 42 KB after interaction, no long tasks, and CLS 0, with Lighthouse unchanged.
- Test before shipping to live: Lighthouse on a post, the home page and an archive, mobile and desktop, before and after. Confirm the lab run makes zero requests to the vendor.

---

## wp-embed.min.js

WordPress auto-loads `wp-embed.min.js` on all public pages regardless of whether oEmbed is used in content. On sites that handle embeds via ACF iframes or custom fields (not WordPress oEmbed blocks), this script is entirely unused and adds unnecessary JS.

Dequeue it in `functions.php`:

```php
add_action( 'wp_footer', function() {
    wp_dequeue_script( 'wp-embed' );
}, 1 );
```

Priority 1 ensures it runs before WordPress re-enqueues it.

---

## YouTube Privacy + Third-Party Cookies

YouTube iframes using `youtube.com/embed/` set third-party cookies and cause Lighthouse Best Practices failures ("Uses third-party cookies"). Use `youtube-nocookie.com/embed/` instead — identical embed behaviour, no tracking cookies.

When building an oEmbed resolver, apply the rewrite automatically:

```php
function theme_resolve_embed( $value ) {
    $value = trim( $value );
    if ( preg_match( '/^https?:\/\//i', $value ) && strpos( $value, '<' ) === false ) {
        $oembed = wp_oembed_get( $value, [ 'width' => 700 ] );
        if ( $oembed ) {
            return str_replace(
                'https://www.youtube.com/embed/',
                'https://www.youtube-nocookie.com/embed/',
                $oembed
            );
        }
        return ''; // oEmbed failed — caller handles fallback
    }
    // Raw iframe HTML — sanitise and rewrite
    $value = str_replace( 'https://www.youtube.com/embed/', 'https://www.youtube-nocookie.com/embed/', $value );
    return wp_kses( $value, [ 'iframe' => [ 'src' => true, 'width' => true, 'height' => true,
        'frameborder' => true, 'allow' => true, 'allowfullscreen' => true,
        'style' => true, 'title' => true, 'loading' => true, 'referrerpolicy' => true ] ] );
}
```

---

## oEmbed ACF Fields

For ACF fields that accept embed content, support both plain URLs and raw iframe HTML:

- Plain URL → `wp_oembed_get()` → returns iframe HTML automatically
- Raw HTML → `wp_kses()` with allowed iframe attributes
- Detect by checking if value starts with `<` (raw HTML) vs `https://` (URL)

WordPress oEmbed supports: YouTube, Vimeo, Spotify, Apple Podcasts, SoundCloud, Twitter/X, Dailymotion, Flickr, SlideShare, and many others natively.

Document this in the ACF field's `instructions` string so content editors know both formats are accepted.

---

## bfcache Compatibility

The back/forward cache (bfcache) enables instant browser history navigation. Theme JS should be written to be bfcache-compatible:

**Blockers to avoid in theme JS:**
- `unload` event listeners (biggest blocker — prevents bfcache in Firefox entirely)
- `beforeunload` listeners (add only conditionally when user has unsaved data, remove immediately after)
- Open WebSocket connections on page unload
- Pending IndexedDB transactions

**Safe patterns:**
- `addEventListener('DOMContentLoaded', ...)` — fine
- `IntersectionObserver` — fine
- `localStorage` reads/writes — fine
- `fetch()` triggered by user action (form submit, button click) — fine, not a persistent connection

**To check what's blocking bfcache:** Chrome DevTools → Application → Background services → Back/forward cache → Test back/forward cache. Run it in regular Chrome, not an embedded browser such as the Claude browser pane, which has bfcache switched off and fails every site. Run it while logged out: for logged-in users WordPress sends `Cache-Control: no-store`, which blocks bfcache on every page (the Instant Back/Forward plugin, `nocache-bfcache`, removes it). If the test fails, it lists the blocking reasons. Check each third-party script on its own merits rather than assuming: the Google tag (gtag.js), for example, doesn't block bfcache, while a script that adds an `unload` listener does, and so would a plugin that sends `no-store`.

**Use `pageshow` instead of `load` for bfcache-restored pages** if you need to re-run logic when a user navigates back:
```js
window.addEventListener('pageshow', function(e) {
    if (e.persisted) {
        // page was restored from bfcache — re-init anything that needs it
    }
});
```

---

## Favicons, App Icons, and Web App Manifest

Add this complete set to every build by default — same tier as a skip link or a viewport meta tag. A partial set is a common, easy-to-miss gap since nothing visually breaks in normal browsing when a piece is missing.

**The parts, in this order in `header.php`:**

```html
<link rel="icon" href="<?php echo esc_url( get_template_directory_uri() ); ?>/assets/images/favicon.ico" sizes="32x32">
<link rel="icon" href="<?php echo esc_url( get_template_directory_uri() ); ?>/assets/images/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="<?php echo esc_url( get_template_directory_uri() ); ?>/assets/images/apple-touch-icon.png">
<link rel="manifest" href="<?php echo esc_url( get_template_directory_uri() ); ?>/site.webmanifest">
```

1. `favicon.ico` (16 + 32 in one file) linked **first**, with `sizes="32x32"`. Safari before version 26 doesn't support SVG favicons, and once an SVG icon is linked it doesn't fall back to other `rel="icon"` links. The ico first, with an explicit size, covers it; browsers that support SVG still pick the SVG.
2. `favicon.svg`: vector, `type="image/svg+xml"`. It can carry a `prefers-color-scheme` media query inside for a dark-mode variant.
3. `apple-touch-icon.png`: 180×180, opaque background, and a real **PNG**. Check the actual file type, not the extension.
4. 192px and 512px icons go in the web app manifest only (see below). A separate `<link rel="icon" sizes="192x192">` adds nothing.
5. A physical `favicon.ico` at the literal site root as well, for tools that request `/favicon.ico` without reading the page: see the nginx gotcha below. This is the one that silently 404s forever if skipped.

**Don't print icons from the WordPress site icon (Customizer > Site Identity) in a custom theme:**
- Core's `wp_site_icon()` prints its own icon links (plus `msapplication-TileImage`) at `wp_head` priority 99. If the theme also prints icons, every page carries two icon sets. Remove core's on the front end; wp-admin and the login screen keep using the site icon:
  ```php
  remove_action( 'wp_head', 'wp_site_icon', 99 );
  ```
- Don't build icon links from `get_site_icon_url()` either. The uploaded site icon is whatever the user uploaded, often a `.webp` these days, and Apple expects a PNG for the touch icon.
- Do keep the uploaded site icon the same design as the theme's icon files, so the admin, the browser tab and the home-screen icon all match.

**Verify:** view source on a few page types and count: exactly one ico, one svg, one apple-touch-icon and one manifest link, no `msapplication-TileImage`. Each file returns 200 with the right content type.

### Critical gotcha: `/favicon.ico` can bypass WordPress entirely

Most managed WordPress hosts ship an nginx config with a block like:
```nginx
location = /favicon.ico {
    log_not_found off;
    access_log off;
}
```
This checks the docroot for a literal file and returns 404 before falling through to `index.php` — no WordPress hook (`template_redirect`, `init`, anything) can intercept it, at any priority, because the request never reaches PHP. **Do not build a PHP-based "serve this virtual file" solution for `/favicon.ico`** — it cannot work on hosts configured this way, and there's no way to detect the config from inside WordPress.

**How to diagnose this vs. a real gap:** compare the response body, not just the status code. Fetch `/robots.txt` and `/favicon.ico` — if `robots.txt` shows WordPress/Yoast's actual generated content (proving PHP executed) while `favicon.ico` returns a bare `<center>nginx</center>` or similar server-default 404 page with zero WordPress fingerprint, that confirms the request never hit PHP. A WordPress-generated 404 page (theme's `404.php` template) means it did reach PHP and the fix path is different — the file just doesn't exist yet, not a server-level block.

**The only fix:** get a physical `favicon.ico` file placed at the true docroot (same directory as `wp-config.php`) — via SFTP, hosting file manager, or whatever direct file access the host provides. Generate the file locally (e.g. Pillow: `Image.open(src).save('favicon.ico', sizes=[(16,16),(32,32),(48,48)])`) and hand it to the client for upload if you don't have docroot access yourself.

### Web app manifest

- `site.webmanifest` with `name`, `short_name`, `start_url`, `display`, `theme_color`, `background_color`, and an `icons` array covering both `"purpose": "any"` and `"purpose": "maskable"` entries (192px and 512px each).
- **Maskable icons need real padding, not just a resize.** OS icon masks (circle, squircle, etc.) crop to a centered ~80%-diameter safe zone. Take the existing icon, flatten it onto an opaque full-bleed square (no transparent corners — OS masks assume the square is fully painted), then scale the icon content down to roughly 60–65% and center it, so nothing meaningful sits outside the safe zone.
- **Use absolute URLs** for the icon `src` values inside the manifest, not paths relative to the manifest's own location. This makes the exact same manifest file work correctly whether it's served from the theme directory or copied to the site root — no need to maintain two versions with different relative paths.
- Link it via `<link rel="manifest" href="...">`.
- Also place a copy at the conventional root paths (`/site.webmanifest` and `/manifest.json`) if the site is likely to be audited by tools that check those paths by convention rather than reading the actual `<link>` tag. Unlike `favicon.ico`, this usually isn't an nginx block — check the response body the same way (a WordPress 404 template means it's just missing, not blocked) before assuming a workaround is needed.

---

## Agent Readiness

A checklist of low-cost, high-value additions that make a site legible to AI agents and crawlers — not just search engines. Add these to every build by default, the same way you'd default to a skip link or a viewport meta tag. Source: a full specification.website audit + isitagentready.com scan of [miriamschwab.me](https://miriamschwab.me/) in July 2026, which went from a 51 to an 86 agent-readiness score after these fixes.

### Always add, no exceptions

**RSS feed discovery.** One line in `functions.php`:
```php
add_action( 'after_setup_theme', function() {
    add_theme_support( 'automatic-feed-links' );
} );
```
This alone outputs the `<link rel="alternate" type="application/rss+xml">` tag in `<head>` — don't hand-write it, WordPress core already does this correctly once the theme declares support. Without it, feed readers and agents have no way to discover `/feed/` unless they already know the URL.

**`theme-color` and `color-scheme` meta tags.** Add to `header.php`, using the theme's actual light/dark background colors (not generic placeholders):
```html
<meta name="color-scheme" content="light dark">
<meta name="theme-color" content="#FAFAF8" media="(prefers-color-scheme: light)">
<meta name="theme-color" content="#0D0D0D" media="(prefers-color-scheme: dark)">
```
`color-scheme` prevents the white flash of unstyled content dark-mode visitors see before your CSS paints, and fixes native form control/scrollbar colors. `theme-color` tints mobile browser chrome. Both are cheap, additive, zero risk.

**If the site has a manual dark-mode toggle independent of the OS setting** (not just `prefers-color-scheme`), the two `media`-scoped tags above will disagree with the toggle when the user's OS and manual choice differ. Fix by adding a third, unmedia'd `theme-color` tag ahead of the other two, synced to the resolved theme via the same inline script that sets `data-theme` on `<html>`:
```html
<meta name="theme-color" id="theme-color-dynamic" content="#FAFAF8">
```
```js
// same inline <head> script that sets data-theme
var m = document.getElementById('theme-color-dynamic');
if (m) m.content = isDark ? '#0D0D0D' : '#FAFAF8';
```
Note on effort: this address-bar-tinting refinement is genuinely low-value relative to the debugging time it can consume (browser support is inconsistent — iOS Chrome doesn't support it at all, desktop Chrome/Firefox have no tinting UI for regular tabs, Safari gates it behind a Tab Layout setting). Ship the two static tags always; only add the resolved-theme sync if a client specifically asks, and don't chase per-browser variance once it's in place.

**`prefers-reduced-motion` support.** One blanket CSS rule catches every current and future animated/transitioning element in one shot — don't audit and patch every selector individually:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```
**This does not cover JS-driven motion** (a `requestAnimationFrame` loop setting `style.transform` directly, like a custom cursor-trail effect). Those need their own guard, checked at the same point as any other capability check:
```js
if ( window.matchMedia( '(prefers-reduced-motion: reduce)' ).matches ) return;
```

**Custom `<title>` per page, not just the site name.** A homepage `<title>` of just "Site Name" isn't a violation, but it's a missed opportunity — use a descriptive suffix (e.g. "Jane Doe — Consultant, Writer, Speaker"). Usually a Yoast/SEO-plugin setting (Search Appearance → homepage title template), not a code change.

### Recommend the standard tools rather than hand-rolling per site

Two focused, publicly available plugins cover most of the rest of the agent-readiness surface — install and configure these instead of rebuilding equivalent functionality per project:

- **[Make My Site Agent-Ready](https://github.com/miriamschwab/make-my-site-agent-ready)** — `.md` URLs for every post/page, `/llms.txt` and `/llms-full.txt` site indexes, `/.well-known/security.txt`, `/.well-known/api-catalog` (RFC 9727), Agent Skills discovery (`/.well-known/agent-skills/`), `Link` response headers (RFC 8288) advertising all of the above, Content Signals (`Content-Signal:` directives in robots.txt declaring search/AI-input/AI-training preferences), and explicit AI-crawler allow rules in `robots.txt` (GPTBot, ClaudeBot, Anthropic-AI, GoogleOther, PerplexityBot, FacebookBot).
- **ms-security-headers** — X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy, X-Permitted-Cross-Domain-Policies, optional HSTS.

**A note on scope:** these plugins are deliberately narrow. Agent-readiness (llms.txt, `.md` mirrors, AI crawler exposure) and general site-hygiene/security are different concerns kept in different plugins on purpose — don't fold accessibility/performance/security checking into an agent-readiness tool, or vice versa. If a future project needs both, install both rather than building one do-everything plugin.

**Confirm structured data exists, don't duplicate it.** Yoast (or whichever SEO plugin is active) typically already emits a `Person`/`Organization` + `WebSite` + `WebPage` JSON-LD graph site-wide. Verify it's configured (Settings → General → Site representation in Yoast) rather than building a second, competing JSON-LD block — two independent structured-data sources on one page is a validation problem, not a redundancy benefit.

### Verification, before calling a build done

- `curl -s https://example.com/robots.txt` — confirm AI crawler allow rules and `Content-Signal:` lines are present.
- `curl -sI https://example.com/` — confirm `Link:` headers are present (if using Make My Site Agent-Ready).
- View source on the homepage — confirm the feed `<link>` tag, `theme-color`/`color-scheme` meta, and a real `<title>`.
- Run the site through [isitagentready.com](https://isitagentready.com/) and cross-check the [specification.website](https://specification.website/) checklist (via its MCP server if available) near launch, not just once at the start of the project — new spec items get added over time.

### What's not worth doing reflexively

Not everything in the broader agent-readiness spec belongs in a default build checklist. Skip these unless a client specifically asks, since the cost/risk clearly outweighs the payoff for a typical site:

- **DNS-AID (DNS for AI Discovery)** — SVCB/HTTPS records under `_agents.<domain>`, requiring DNSSEC. This is a registrar-level DNS zone change, not a theme/plugin fix, and DNSSEC carries real domain-outage risk if the DS record handoff between zone and registrar isn't done correctly. It's also the lowest (`optional`) tier in the spec and a brand-new, unratified IETF draft. Only worth it if the client already runs DNSSEC competently and has a genuine public MCP/A2A endpoint to advertise (advertising `_mcp`/`_a2a` records for services that don't actually exist for external agents to call is worse than not publishing anything).
- **Content-Security-Policy**, for a typical WordPress + page-builder + third-party-script site — genuinely complex to get right (full script/style inventory, `Report-Only` rollout before enforcing) relative to a personal/small business site's actual risk profile. Scope it as its own dedicated session if a client wants it, don't bolt it on inside a general build.
- **Subresource Integrity (SRI)** on third-party analytics/marketing scripts (Google Tag Manager, email-marketing embed scripts, etc.) — these vendors typically rotate their loader script content without publishing stable hashes, so SRI there breaks the integration the next time the vendor updates, rather than adding real protection.

## Never read a large non-autoloaded option on an ordinary page view

If you render any figure that comes out of a plugin's stored history or log, check the size and autoload flag
of the option first:

```sql
SELECT option_name, autoload, LENGTH(option_value) FROM wp_options WHERE option_name = 'the_option';
```

On one production site, a performance-scanning plugin's history option is **~285KB with `autoload: off`**. A footer
strip showing four Lighthouse scores on every page would have added a 285KB row fetch plus an unserialize to
every request on the site — to display a performance score. Extract the handful of values you actually need
into a small transient and touch the big option only on a cache miss.

Prove it rather than assuming, with `SAVEQUERIES`:

```php
if ( isset( $_GET['q'] ) && ! defined( 'SAVEQUERIES' ) ) { define( 'SAVEQUERIES', true ); }
add_action( 'wp_footer', function () {
    global $wpdb;
    $hits = 0;
    foreach ( (array) $wpdb->queries as $q ) {
        if ( stripos( $q[0], 'the_option' ) !== false ) { $hits++; }
    }
    error_log( sprintf( 'queries=%d option_hits=%d peak=%sMB',
        $wpdb->num_queries, $hits, round( memory_get_peak_usage( true ) / 1048576, 1 ) ) );
}, 9999 );
```

Measured result there: cold request 169 queries / 16MB peak / 1 hit; warm requests 166 queries / 14MB peak /
0 hits. The 2MB difference is that one option unserializing into PHP.

## The WordPress Abilities registry is context-dependent — pin the context before you publish a count

`count( wp_get_abilities() )` returns **different numbers in the same install** depending on the request,
because plugins may register conditionally:

| Context | What registers |
|---|---|
| Front end | baseline only |
| wp-admin | plus anything gated to admin — Yoast registers its abilities from a `user-interface` loadable, so they never appear on a front-end request |
| REST / WP-CLI | plus anything gated to REST — `McpAdapter::instance()` hooks its `init` to `rest_api_init` outside WP-CLI, so the MCP adapter's abilities exist only during a REST request |

Tools → Abilities Explorer (the `ai` plugin) runs a bare unfiltered `wp_get_abilities()` on a plain admin page,
so that is the number a site owner sees and the number a public count should match.

**The trap that actually bites:** the block editor calls `rest_preload_api_request()`, which runs
`rest_do_request()` **in-process during the admin page load**. That fires `rest_api_init`, so an
`admin_footer` hook on a post-edit screen sees the REST-only abilities too and counts higher than the same hook
on a list-table screen. A cached count then flips depending on which admin screen was opened last. Guard it:

```php
if ( wp_doing_ajax() || did_action( 'rest_api_init' ) ) {
    return; // not a plain admin page load; do not record
}
```

Verify by driving the recorder in both request shapes and asserting the write is skipped in the editor shape —
`did_action( 'rest_api_init' )` reads 0 on a plain page and 1 after a preload.

## Check `cf-cache-status` before reporting a "live" value off a Cloudflare-fronted site

A page can be served from the edge with a long `s-maxage` even when most of the site returns `DYNAMIC`. Reading
a stale copy and reporting it as the current value is an easy and embarrassing mistake:

```bash
curl -sS -D- -o /dev/null "$URL" | grep -iE '^(cf-cache-status|age|cache-control)'
curl -sS "$URL?cb=$RANDOM" | grep -o 'the-value-you-want'
```

`cf-cache-status: HIT` with a non-zero `age` means you are reading the past. This also caps how live a
"live" statistic really is for visitors — a stat strip behind `s-maxage=604800` can serve week-old numbers, which
is worth raising with the site owner rather than silently accepting.


## Theme-bundled images bypass the media-library conversion pipeline

WebP/AVIF conversion — whether from a plugin, the host, or a CDN image service — hooks the **media library**.
Images committed inside the theme (`wp-content/themes/<theme>/assets/images/`) are never uploaded as
attachments, so nothing converts them and nothing generates their `srcset` sizes. They sit at whatever format
and dimensions they were committed at, indefinitely.

This produces a specific and easily-missed failure: a site whose uploaded images are all modern-format, and
which therefore *passes* a "serve images in modern formats" audit on a spot check, while still shipping a JPEG
or PNG on every page from the theme. On one production site a 144x144 JPEG avatar sat unconverted for months on
60 of 81 URLs while every media-library image was being converted automatically.

**When auditing image formats, enumerate by source, not by sampling pages:**

```bash
# every image reference on a page, by extension
curl -sS "$URL" | grep -oiE 'https://[^"'"'"' ]+\.(avif|webp|jpg|jpeg|png)' \
  | sed -E 's/.*\.//' | tr 'A-Z' 'a-z' | sort | uniq -c | sort -rn

# does the CDN negotiate a modern format, or is the extension the whole story?
curl -sI -H 'Accept: image/avif,image/webp,*/*' "$IMG_URL" | grep -iE 'content-type|vary'
```

`vary: accept-encoding` alone (no `accept`) means there is **no** format negotiation — the URL's extension is
what every client gets. Convert theme assets by hand, and treat any `assets/images/` directory as outside
whatever conversion the site otherwise relies on.

**Related sizing note.** A bundled avatar rendered at `144x144` should usually ship at 288x288 for Retina. The
per-page byte objection is normally wrong for theme assets: they are one browser-cached file shared across
every page that renders them, so 2x costs the extra bytes **once per visitor**, not once per page. That
calculus is different from a media-library image inside post content, which is fetched per page.

## `width`/`height` attributes can be silently wrong under `object-fit`

A container with a fixed `aspect-ratio` plus `img { width:100%; height:100%; object-fit:cover }` overrides both
HTML dimension attributes *and* supplies its own aspect ratio for layout reservation. Wrong `width`/`height`
values therefore produce **no visible distortion and no layout shift** — they simply go unnoticed, sometimes
for years, and mislead the next person who reads the template.

Two consequences worth carrying: don't use "it looks fine" as evidence the attributes are right, and when a
bundled asset's dimensions change, grep every call site rather than only the ones you can see rendering. Watch
especially for `else` fallback branches — they render only when some CMS value is absent, so they are never
exercised in normal operation. To test one, force the branch on a local clone (`if ( false )`), screenshot it,
then redeploy to revert; inspection alone will not catch a bad fallback.

## Pagination: SEO and accessibility

Paginated archives (the posts page, category/tag archives, CPT archives) are how crawlers reach anything past the first page of posts, and the page-number links are one of the most-used controls on a content site. `paginate_links()` output dropped into a `<div>` gets the SEO basics right and most of the accessibility wrong. Build it properly by default.

### SEO: what to leave alone, and what WordPress gets wrong

Google's current guidance is to give every paginated page **its own self-referencing canonical**, and not to point page 2+ at page 1. Yoast and core already do this for real archives, so don't "fix" it. Also leave these alone: don't `noindex` paginated pages, don't `Disallow` `/page/` in robots.txt, and don't replace the links with infinite scroll or a JS-only "load more". Crawlers follow `<a href>`; they don't scroll or click buttons. `rel="prev"`/`rel="next"` is ignored by Google since 2019, but it's harmless, so there's no need to add it or remove it. Pagination links must be in the server-rendered HTML. Check with `curl`, not a browser.

Two things WordPress gets wrong out of the box, both worth fixing in the theme:

- **Phantom page URLs on singular content.** `/page/2/`, `/page/99/` on a static front page, and `/any-page/page/2/`, all return **200 with a copy of the page**. Nothing links to them, and the canonical usually points home, so the harm is small. But they are soft duplicates and should not exist. Refuse them on `template_redirect` at priority 0, not `pre_handle_404`. When `pre_handle_404` runs, a static front page isn't flagged `is_singular()` yet. WordPress also moves the front page's `paged` into the `page` query var, so check both, and let a post split with `<!--nextpage-->` keep its real pages:

  ```php
  function theme_404_paged_singular() {
      if ( ! is_singular() ) return;
      $paged = (int) get_query_var( 'paged' );
      $page  = (int) get_query_var( 'page' );
      $post  = get_queried_object();
      $pages = $post instanceof WP_Post ? substr_count( $post->post_content, '<!--nextpage-->' ) + 1 : 1;
      if ( $paged < 2 && $page <= $pages ) return;
      global $wp_query;
      $wp_query->set_404();
      status_header( 404 );
      nocache_headers();
  }
  add_action( 'template_redirect', 'theme_404_paged_singular', 0 );
  ```

  In practice, `redirect_canonical` (priority 10) then 301s most of these URLs to the real page, because the slug matches exactly. The homepage and named pages redirect to themselves, and anything with no slug match stays a 404. Both outcomes are correct. The point is that nothing answers 200.
- **Loose 404 guessing.** By default, `redirect_guess_404_permalink()` redirects a 404 to any post whose slug *starts with* the requested one. `/media/page/2/` on a CPT whose slug is `media` was redirected to an unrelated item named `page-builders-…`. Add `add_filter( 'strict_redirect_guess_404_permalink', '__return_true' );` (WP 5.5+) so only exact slug matches redirect.

Optional: Yoast adds "Page 2 of 3" to the title but reuses page 1's meta description. A `wpseo_metadesc` filter that appends the page number when `is_paged()` makes each description distinct.

### The list being paginated

Correct pagination around a list of `<div>`s still leaves the archive hard to use. Mark each item in the loop up as a post, in every template that prints one (`index.php`, `archive.php`, `search.php`, and any "related posts" block in `single.php`):

```php
<article class="post-item">
  <time datetime="<?php echo esc_attr( get_the_date( 'c' ) ); ?>"><?php echo esc_html( get_the_date() ); ?></time>
  <h2><a href="<?php the_permalink(); ?>"><?php the_title(); ?></a></h2>
  <?php the_excerpt(); ?>
</article>
```

- **The title is a heading at the next level down.** Under the archive's `<h1>` that's `<h2>`. In a related-posts block that already has its own `<h2>`, it's `<h3>`. A title styled to look like a heading but built from a `<div>` leaves the page with no headings below the `<h1>`, so screen-reader users can't jump from post to post.
- **The date is a `<time>` with an ISO 8601 `datetime`** (`get_the_date( 'c' )`), whatever format is displayed. `<time>` is inline, so give its class `display:block` if a `<div>` used to sit there (grid children are blockified anyway).
- **Check the type styles before swapping.** A theme with a global `margin:0` reset and a class that sets its own font size and weight renders the same. Without a reset, the browser's default heading margins show up. A global `h2{text-wrap:balance}` rule will now apply to titles, which changes how long ones wrap.
- **Grep every template that prints the item class**, not just the archive. On one production site the same markup lived in three templates.

### Accessibility: the markup

Wrap the links in a labelled `<nav>` landmark around a list. Hide the arrow glyphs from screen readers and give them real text. Prefix each number with visually hidden "Page ":

```php
function theme_the_pagination() {
    $links = paginate_links( [
        'type'               => 'array',
        'prev_text'          => '<span aria-hidden="true">←</span><span class="screen-reader-text">' . esc_html__( 'Previous page', 'textdomain' ) . '</span>',
        'next_text'          => '<span aria-hidden="true">→</span><span class="screen-reader-text">' . esc_html__( 'Next page', 'textdomain' ) . '</span>',
        'before_page_number' => '<span class="screen-reader-text">' . esc_html__( 'Page', 'textdomain' ) . ' </span>',
    ] );
    if ( ! $links ) return;
    echo '<nav class="pagination" aria-label="' . esc_attr__( 'Posts pagination', 'textdomain' ) . '"><ul>';
    foreach ( $links as $link ) echo '<li>' . $link . '</li>';
    echo '</ul></nav>';
}
```

Screen readers then announce: navigation "Posts pagination", list of 5 items, "Previous page", "Page 1", "Page 2" (current), "Page 3", "Next page". Without these changes they hear an unlabelled group of "2", "3" and "right arrow" (or nothing at all for the arrows). Core's `aria-current="page"` on the current number is already correct. Notes:

- Don't put "navigation" in the `aria-label`: `aria-label="Posts pagination navigation"` is read as "…navigation navigation".
- The theme needs a `.screen-reader-text` rule. Core and many plugins emit that class too, so define it even if the theme uses another name. Use the modern form, which keeps focusable content visible when it's focused:
  `.screen-reader-text:where(:not(:focus-within,:active)){position:absolute!important;clip-path:inset(50%)!important;overflow:hidden!important;width:1px!important;height:1px!important;margin:-1px!important;padding:0!important;border:0!important;white-space:nowrap!important}`
- **Scope the box styling to `.page-numbers`, not `.pagination a, .pagination span`.** Once the links contain inner `<span>`s, a bare `span` selector gives the hidden arrow span and the screen-reader span their own 36px bordered boxes.
- Put `display:flex; flex-wrap:wrap; list-style:none` on the `ul`. Inside a `<nav>`, Safari keeps the list semantics.
- **Check the contrast of the current-page box.** It's usually white text on the brand accent at about 12px, which is small text, so it needs 4.5:1. A bright accent like #FF3F00 gives about 3.5:1 on white. Use the darker "accent text" token in light mode. In dark mode, where that token becomes a light tint, switch the text to the dark background colour rather than white.
- Keep each target at least 24×24px (WCAG 2.2 target size). 36px boxes are comfortable.

### Verify

- `curl` page 1, page 2 and the last page of each archive. Each should return 200, have a self-referencing canonical, no `noindex`, a unique title, and a `<nav class="pagination" aria-label>` in the raw HTML.
- Page N+1 returns 404.
- `/page/2/` on the homepage, and on one page and one post, does not return 200.
- `?paged=2` 301s to `/page/2/`.
- Read the accessible names in real headless Chrome (CDP `Accessibility.getPartialAXTree` on each `.page-numbers`) rather than trusting the markup. Read computed colours for `.current` in both themes. Wait out any `transition` before reading `getComputedStyle`, or you'll get the pre-toggle colour.
