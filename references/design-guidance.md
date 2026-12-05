# Design Guidance

What to decide before the CSS: what the site is for, what goes on the homepage, and how images and type support it. Read this at the start of Phase 1, before the first comparison round, and again when planning the homepage sections.

## The brief behind the design

Most design problems on a finished site trace back to a missing answer in the brief. Before sketching anything, get three answers down in the project state:

1. **Who arrives.** Be specific: "event organizers looking for a keynote speaker", not "businesses".
2. **What they're trying to work out.** Whether this speaker fits their audience. Whether this plugin solves their problem and is still maintained. Whether this workshop is right for their level.
3. **What you want them to do next.** One action. Book a call, install the plugin, register.

Use these answers to make design calls. The headline tells the visitor they're in the right place. The first screen points to the one action. The section that helps them make up their mind gets the most space on the page.

## Planning the homepage

**Start with a list, not a layout.** Write the homepage as a plain ordered list of sections, each with the real content it will hold: "three talk topics, each with a one-line summary and a past-event photo", not "topics section". When a line can only be filled with something vague ("why choose us", "our values", "features"), there's nothing to put there yet. Ask the person for the material or drop the line.

**Order by the visitor's questions.** After the opening, each section should answer the next thing the visitor would ask. A speaker site might go: what do you talk about, where have you spoken, what do organizers say, how do I book. Resist ordering by what the business is proudest of.

**Vary the rhythm.** If two neighbouring sections have the same structure (two grids of three cards in a row, say), change one of them: a single large example, a list, a two-column comparison, a full-width image with a caption.

**Every section needs material.** See "Section Composition" in `phase1-prototype.md` for the rule and the checks.

## Working from references

People often share sites they like. Those are useful, as long as you work out what exactly they like. Ask, or look closely, and write it down as something specific and visible: "the case studies open with the result in large type", "the nav is just three words in the corner". Then decide whether that idea serves this site's visitor, and how it changes for this content.

Use references for ideas about structure only. Their images, words, colours and branding never go into the build.

## Images

Look at every candidate photo at full size before choosing. For each one that makes it onto the site, be able to say why it's there: it shows the person, the work, the result, the place, or how something is done. If you can't say, it's filler, and filler photos make a site feel like a template.

Then check each one where it will be used:

- **At 375px.** Crops change on phones. If the important part (a face, the product, the hands at work) gets cut, give the phone its own crop with `object-position` or a `<picture>` source.
- **Under the text.** When text sits on a photo, check contrast against the pixels actually behind the words. Add a shade or gradient behind the text if needed, not across the whole image.
- **For alt text.** Describe what the image shows when it carries meaning; use `alt=""` when it's decoration.

## Type

Choose fonts by setting the site's own words in them, not the font's sample sentence. The hardest cases are usually the longest menu item, the longest headline, any numbers (prices, dates, stats) and a full paragraph at phone size. If any of those look wrong, keep looking.

- Give each font one job: one for headings, one for reading. A third face is rarely worth the extra download.
- Numbers that get compared, such as prices or session times, should line up: use `font-variant-numeric: tabular-nums`.
- Use the brand's own fonts when there are any and the licence covers the web.
- Load only the weights and styles the design actually uses.

## Consistency across pages

Pick a small visual signature and repeat it: a particular way of styling captions, an accent colour reserved for one purpose, a consistent image shape. It's what makes an inner page feel like part of the same site as the homepage. Keep it to one or two details and make sure they survive at phone width.

## Before showing anything

Look at a full-page capture at desktop and at 375px, with menus closed, and ask:

- Without reading, can you tell what this site is about?
- Can you find the section where the visitor makes up their mind?
- Is there anything that could appear unchanged on a different client's site? If so, it's generic. Replace it with something specific to this one.

In a comparison round, if two options differ only in colour or wording, they aren't really different options. Change the layout of one of them.
