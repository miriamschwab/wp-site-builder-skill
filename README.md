# WordPress Site Builder — Claude Code Skill

A Claude Code skill for building production-quality WordPress sites from scratch. Covers the full process from static HTML/CSS prototype through to a production-ready WordPress theme, with explicit standards for content management architecture, performance, accessibility, and agent-readiness.

## What this is

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) — a `SKILL.md` file plus a set of reference files that teach Claude how to build WordPress sites correctly. When installed, Claude follows a two-phase process: build a clean static prototype first, then convert it to a fully functional WordPress theme, consulting the relevant reference file at each step.

## Structure

```
SKILL.md                              Overview, non-negotiables, and pointers to each reference
references/
  phase1-prototype.md                 Static HTML/CSS/JS prototype standards
  design-guidance.md                  What to decide before the CSS: the brief, homepage
                                       planning, references, images, type
  phase2-wordpress.md                 WordPress theme conversion: file structure, functions.php,
                                       templates, forms, menus, sanitization, versioning
  content-management.md               Content management architecture — read before writing templates
  performance-accessibility.md        Performance, accessibility, and agent-readiness standards
```

`SKILL.md` stays short and links out to the reference files, which Claude reads at the point it needs them (e.g. `content-management.md` before writing a single template file).

## What it covers

### Phase 1: Static Prototype
- A brief that starts from the visitor: who they are, what they're trying to work out, and the one action you want next
- Design decided by comparison: short rounds (direction, hero, header) rendered side by side, changing one thing at a time
- Every section shows real material, with one key section given the most room
- A project state record so retries and new sessions reuse earlier choices and IDs
- HTML/CSS/vanilla JS standards (no frameworks)
- Self-hosted fonts from the start
- CSS custom properties, dark mode, responsive design
- Semantic HTML, skip links, heading hierarchy
- Image optimization and LCP handling
- Completeness checklist before WordPress conversion
- CSS traps that fail silently (`aspect-ratio` on inline elements, `width: 100%` flex children without `flex-wrap`)

### Design Guidance
- A brief built on who arrives, what they're trying to work out, and the one next action
- Planning the homepage as a list of real content before any layout
- Getting something specific out of each reference site
- Choosing and checking images, including phone crops and text contrast
- Choosing fonts by setting the site's own words in them

### Phase 2: WordPress Theme
- Complete theme file structure
- `functions.php` organization (setup, enqueue, CPTs, ACF, helpers)
- `header.php` and `footer.php` with `wp_head()`, `wp_body_open()`, `wp_footer()`
- Template page patterns with `the_post()` setup
- Native `wp_mail()` contact forms, mobile navigation, lightboxes, menus
- Sanitization cheatsheet, version management, dead code patterns to avoid
- Building into an existing site (MCP, REST or editor): inspect first, reuse IDs, keep blocks editable, keep the site private until an explicit launch decision
- Template-part and `WP_Query` gotchas, and adding custom post types to Yoast's schema graph instead of a second JSON-LD block

### Content Management Architecture
- **The golden rule**: never hardcode content in template files
- Content management matrix — where every type of content should live
- Native WordPress first (page content > featured images > ACF > Customizer > CPTs)
- ACF fields registered in code, not the UI
- Custom post types with proper labels
- Gutenberg blocks vs. Classic Editor block, XML import files for initial content

### Performance
- Image optimization (sizing, compression, `fetchpriority`, `loading="lazy"`)
- Hero image preloading via `wp_head` (not body)
- Google Fonts async loading (non-render-blocking `media="print"` pattern)
- Dark mode flash prevention
- CSS/JS delivery (defer, dequeue unused block library)
- Speculation Rules + instant.page for perceived speed
- Self-hosted fonts by default (Google Fonts CDN as fallback), `scrollbar-gutter`, `dvh`/`svh`, `text-wrap`
- Favicon/app-icon set and web app manifest, including the `favicon.ico`-at-docroot nginx gotcha
- PageSpeed score targets and CSS line clamping gotchas in flex containers
- Large non-autoloaded options, theme-bundled images that skip media-library conversion, and checking `cf-cache-status` before trusting a "live" value
- Pagination: SEO (canonicals, phantom `/page/N/` URLs) and accessible markup

### Accessibility (WCAG 2.1 AA)
- Color contrast requirements with separate accent-text variables
- Keyboard navigation and focus indicators
- Skip links, landmarks, ARIA labels
- Modal/dialog patterns (use `aria-label`, not `aria-labelledby` on hidden elements)
- 16px+ mobile input font size to avoid iOS auto-zoom
- bfcache compatibility

### Agent Readiness
- Fundamentals to add by default on every build, not just on request: feed discovery, theme-color/color-scheme meta, `prefers-reduced-motion`
- When to reach for standard plugins vs. hand-rolling
- Verification steps before calling a build done

## Installation

### Option 1: Copy the skill folder

```bash
mkdir -p .claude/skills/wp-site-builder
cp SKILL.md .claude/skills/wp-site-builder/
cp -r references .claude/skills/wp-site-builder/
```

`SKILL.md` reads from `references/` on demand (`references/phase1-prototype.md`, `references/design-guidance.md`, `references/phase2-wordpress.md`, `references/content-management.md`, `references/performance-accessibility.md`), so keep the folder structure intact.

### Option 2: Reference from your CLAUDE.md

```markdown
## Skills
- See `.claude/skills/wp-site-builder/SKILL.md` for WordPress site building standards
```

## Usage

Once installed, Claude will follow this skill when you ask it to:
- Build a WordPress site or theme
- Create a personal or portfolio site
- Convert a design to WordPress
- Build any content-managed website

The skill enforces the two-phase approach: prototype first, then WordPress conversion. This produces better themes because design decisions are resolved before CMS complexity is introduced.

## Keeping the skill current

The skill includes a self-improvement loop: at the end of every working session, Claude is instructed to ask whether anything discovered during the build — hosting gotchas, patterns that worked or didn't, performance/accessibility techniques, security patterns — should be appended to the relevant reference file. Client-specific content and one-off decisions are explicitly excluded. See the "Updating This Skill" section in `SKILL.md` for the full rule.

## Origin

Built and maintained by [Miriam Schwab](https://miriamschwab.me), refined through building multiple production WordPress sites. Every pattern — from the content management golden rule to the CSS line clamping gotcha — was discovered through real projects and real debugging sessions.

## License

MIT
