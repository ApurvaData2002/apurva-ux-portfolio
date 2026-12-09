# CLAUDE.md

Project conventions for Claude Code sessions on Apurva Singh's UX portfolio.
Live site: https://apurva-singh-ux.vercel.app (Vercel project `apurva-singh-ux`).
Repo: https://github.com/ApurvaData2002/apurva-ux-portfolio (public).

## Golden rules

1. **Content changes touch content files only.** Never change shared components, layouts,
   styles or tokens when only content needs to change (text, images, order, drafts).
   Content lives in `src/content/case-studies/*.mdx`, `src/data/*.ts` and `public/`.
2. **Every change goes through a branch and a pull request.** `main` is protected
   (PR required, Vercel check must pass, applies to admins). Workflow below.
3. **Accessibility is non-negotiable** (WCAG 2.2 AA). See the checklist below and run
   the audits before opening a PR that changes markup or styles.
4. **Match the Figma design.** Don't invent new visual styles. Use the tokens.
5. **No em dashes** in site copy. The build fails if one appears in a built page
   (`src/integrations/copy-guard.ts`). En dashes in date ranges are fine.

## Stack and commands

Astro 7 (static output) + MDX content collections, plain CSS with custom properties,
no CSS framework. Node 22.12+.

| Command | What it does |
|---|---|
| `npm run dev` | Dev server at http://localhost:4321 (start it in the background: `npx astro dev --background`; manage with `astro dev stop/status/logs`) |
| `npm run build` | Production build to `dist/` (runs the draft and em dash guards) |
| `npm run preview` | Serve `dist/` locally |
| `npm run check` | Type check (`astro check`), must report 0 errors |
| `npm run audit:a11y` | axe WCAG 2.2 AA + keyboard, focus, menu, target size, 200% text, 320px reflow, reduced motion, on every page at 1440/768/393. Needs `npm run preview` running. `BASE_URL=` and `PAGES=/a,/b` to target others |
| `npm run audit:lighthouse` | Lighthouse perf/a11y/best-practices/SEO, mobile + desktop. Targets: perf 90+, a11y 95+. Currently a11y/best-practices/SEO 100 and perf 100 on desktop; perf 99 on mobile since the serif and the view-transition router landed |

On Windows Git Bash, prefix paths in env vars with `MSYS_NO_PATHCONV=1` (e.g. `PAGES=/404`).

## Folder structure

```
src/
  content/case-studies/   one .mdx per case study (frontmatter only); _template.mdx is ignored
  content.config.ts       zod schema for case studies
  data/site.ts            name, role, email, LinkedIn, nav items, avatar (+ optional video)
  data/about.ts           About page text, poster, resume columns
  pages/                  index (grid), about, 404, case-studies/[slug]
  layouts/BaseLayout.astro  shell: skip link, NavSidebar / SiteHeader+MenuDrawer, main, footer
  components/             one per Figma component (names match Figma)
  lib/                    case-studies.ts (published-only helpers), images.ts, image-sizes.ts
  styles/tokens.css       all design tokens (from Figma variables + text styles)
  styles/global.css       reset, text-style classes (.t-h1, .t-body...), focus ring, .sr-only
  integrations/           draft-guard.ts, copy-guard.ts (build-time checks)
public/
  case-studies/<slug>/    case-study images
  about/poster.png        About poster
  avatar.jpg              480x480 avatar (optional avatar-wave.mp4/.webm next to it)
scripts/                  a11y-audit.mjs, lighthouse.mjs
CHANGELOG.md              one entry per release
```

## Case studies

One file per case study: `src/content/case-studies/<slug>.mdx`. To add one, copy
`_template.mdx` (it documents every field). The homepage grid, case-study routes and
"Next project" links are all generated from the collection; never hard-code them.

Schema (`src/content.config.ts`):

| Field | Notes |
|---|---|
| `title` | H1 on the page |
| `cardTitle?` | Shorter title for the tile and Next project link |
| `slug` | lowercase-hyphens; equals the file name and the image folder |
| `summary` | Lead paragraph under the H1 |
| `meta` | Tile meta, e.g. "Mobile app · 2026" |
| `order` | Homepage position, 1 first |
| `draft` | `true` hides it everywhere (see Drafts) |
| `hero`, `heroAlt` | 16:9 hero + alt |
| `thumbnail` | Tile image (usually the hero) |
| `roles[]` | `{ label, text }`, the meta row under the hero |
| `sections[]` | `{ eyebrow, heading, paragraphs[], layout: stacked \| split, image?, alt? }` |
| `galleryHeading?`, `gallery[]` | `{ src, alt }` square images |
| `sections[].link?` | `{ href, label }`, an optional link out of a section. Always opens in a new tab, with "(opens in new tab)" added to its accessible name |
| `next?` | Slug of the next case study (drafts skipped automatically) |

- The number of sections varies (Life 7, Spunk 6). Always render from the array.
- `eyebrow` is the label only ("Problem"); the "01 · " number is added from the position.
  The gallery eyebrow is the next number + " · Process".
- A section with `image` must have `alt` (schema enforces it). Every image path must be
  inside that case study's own `public/case-studies/<slug>/` folder (build enforces it).
- Always read the collection through `getPublishedCaseStudies()` in `src/lib/case-studies.ts`,
  never `getCollection` directly, so drafts can't leak.

## Images

- Location: `public/case-studies/<slug>/`. Names: `hero.png`, `section-NN.png` (NN =
  section number), `gallery-01.png` … `gallery-06.png`. There used to be a
  `section-NN-wide.png` per split section, a 16:9 cut shown on phones; split sections now
  use their own 4:3 image at every width, so those files were deleted.
- Source: Figma file `personal-portfolio` (key `xspfhLJkxnzcJ65ZUJTrtk`), page **pictures**,
  frames named "LIFE · …" / "SPUNK · …" in the "… mockups (auto)" sections. Export hero,
  stacked and gallery at **2x** (2016x1136 and 640x640) and the **4:3 split frames at 3x**
  (1608x1200). Split images are 3x because from 90em a split section's image is about
  616 CSS px wide at 1440 and more on wider screens, so 2x would be short.
- Frontmatter uses public URL paths ("/case-studies/life/hero.png"). `src/lib/images.ts`
  glob-imports `public/` so Astro's `<Image>` / `getImage` can output AVIF/WebP. Always go
  through `resolveImage()` and `CaseImage.astro`; never use raw `<img src="/...">` for content.
- Image boxes have fixed aspect ratios from the Figma frames and `overflow: hidden`, so
  there is no layout shift. Below-the-fold images are lazy; the hero and first tiles are eager.
- `sizes` is a viewport formula with no fixed cap (`src/lib/image-sizes.ts`, ProjectTile, the
  About poster), because the content column grows past 1440. If the container padding, the
  sidebar width or a grid gap changes, update those formulas too or wide screens get a file
  that is too small and the image looks soft. The 2x exports are the ceiling.
- Alt text describes what the screens show. Decorative images use `alt=""`. Images with
  words in them (the About poster) repeat those words in the alt text.
- Two case studies are the exception, both built by `scripts/compose-mockups.mjs`
  instead of Figma. It reproduces the Figma treatment (dark bezel or browser chrome on
  a brand-colour gradient, the same ratios) and takes a screenshot folder and a slug:
  - `laterloft`: raw 1080x2392 phone screenshots, which fit none of the ratios above.
    `node scripts/compose-mockups.mjs "<screenshot folder>" laterloft`
  - `laterloft-site`: screenshots of the live laterloft.com, captured by
    `node scripts/capture-site.mjs <folder>` (desktop viewport, each desktop section,
    and six mobile views; it dismisses the mobile demo overlay first, or every shot is
    just the demo). It finds each section by its H2, matching on whitespace-normalised
    text because the site sets widows with non-breaking spaces, and exits non-zero
    listing anything it could not find, so a redesign cannot leave a half set behind.
    Then `node scripts/compose-mockups.mjs <folder> laterloft-site`.
    Re-run both after a site redesign rather than editing the composed images.
  The scenes near the bottom of compose-mockups.mjs name each screenshot, so edit them
  to add or swap one. `REDACT` there blurs regions out of a screenshot before use (the
  Android share sheet's contact row).

## Drafts

`draft: true` means the case study must not appear anywhere on the built site:
no page, no tile, no Next project link, no images. `getPublishedCaseStudies()` filters it,
and `src/integrations/draft-guard.ts` deletes its image folder and any byte-identical copies
Vite emitted in `_astro/`, then fails the build if any HTML links to it.

## Design tokens and Figma

- Figma file `personal-portfolio`, page **with claude**: frames named by route and breakpoint
  (`/case-studies/life | desktop-1440`, `/ | mobile-393 | menu-open`). Components, variables
  and text styles are on **📚 Library**. The "02 Case study template" section is Figma-only.
- `src/styles/tokens.css` mirrors the Figma variables (`surface/page` → `--surface-page`).
  Use tokens; don't hard-code colours, spacing or type sizes. Spacing is on an 8px grid.
- Breakpoints: mobile < 768px (default), tablet ≥ 48em, desktop ≥ 64em (sidebar appears).
- On desktop the content column (`.page` in BaseLayout) fills the space beside the 240px
  sidebar with no max-width. At 1440 that reproduces the 1200px main-content of the Figma
  frames; wider screens grow the images rather than leaving empty space on the right.
  Prose keeps its own caps (stacked case sections 640px, case summary 640px, 404 480px).
- Components match Figma names: NavSidebar, SiteHeader, MenuDrawer, ProjectTile, CaseHero,
  MetaRow, CaseSection, Gallery, NextProject, BackToTop, Button, CursorView, AvatarWave,
  Error404, Divider, Icon (renders Icon/* as inline SVG with currentColor).
- ContactFooter has no Figma counterpart either: a divider, a "Get in touch" label and the
  email and LinkedIn links, shown only below 64em (`contact={false}` turns it off, as the 404
  does). Its email is a plain `mailto:` showing the address, not the sidebar's copy button,
  because tapping an address on a phone is expected to open the mail app.
- SkillPill has no Figma counterpart. It renders one `<li>` pill (fully rounded,
  `--surface-subtle` background, `.t-small` in `--text-muted`) and is not interactive:
  no link, no button, no hover or focus styling. Its 14px inline padding is the one
  deliberate exception to the 8px scale; the vertical padding stays on it.
- ProjectTile's title is a deliberate departure from Figma. The frames give it the
  Label/Tile Caption style (13px regular) against a 12px regular meta: one pixel apart
  and the same weight, so under a 540px image neither read as the heading. It is now
  `--font-heading` at `--size-16` / `--font-weight-medium` / `--leading-24`, which keeps
  the caption bar at the 40px height the Figma tiles have. The caption wraps
  (`flex-wrap`) and the title has `flex: 1 1 10rem`, so below about 360px the meta drops
  to its own line instead of squeezing the title into a four-line column.

## Home page

`src/pages/index.astro` is an intro block then the project grid, in one flex column with
`--page-stack-gap` between them (32px desktop and tablet, 24px mobile):

1. `.home-intro__skills`: a `<ul role="list">` of SkillPill items, flex row, `--space-8` gap,
   wrapping. The labels are the `skills` array at the top of the page.
2. `.home-intro__text`: the H1 and the intro paragraph, `--space-8` apart, using the same
   `.t-h1` and `.t-lead` as CaseHero so the type matches the case-study pages.

`--space-16` separates the two. Neither gets padding of its own: `.page--index` in
BaseLayout already applies the side padding, so the intro lines up with the grid at every
breakpoint. Don't hardcode the desktop 40px here, or it misaligns on tablet and mobile.

## Typography

Two faces. `--font-heading` is **Fraunces** (serif), `--font-body` is **Inter**. Both
tokens pointed at Inter until Nov 2026, so the split existed but did nothing and every
heading was Inter 500.

Fraunces is the **static latin 500 cut** (`@fontsource/fraunces/latin-500.css`, 17kB),
not the variable font. Every heading style uses weight 500 and nothing interpolates,
and the variable file (65kB) cost 0.4s of mobile LCP for nothing. It is preloaded in
BaseLayout beside Inter. If a heading ever needs a second weight, add that static cut
rather than switching to the variable font.

The serif reaches `.t-display`, `.t-h1`, `.t-h2`, `.t-h3`, `.t-brand` and the project
tile title. Body, lead, eyebrow, nav, buttons and anything small stay on Inter: the
serif is for statements, not for interface text.

## Entrance sequence

On arrival the page assembles in reading order rather than all at once, so the eye is
told where to start. Home: heading, the line under it, the skill pills, then the cards.
A case study: the title, the hero image, then the meta row and the first section.
About: the greeting, the bio, the poster, then the resume.
Everything further down the page belongs to the scroll reveal.

Timings are `--stagger-beat` (90ms) between things to read and `--stagger-item` (60ms)
between cards, which are one group arriving rather than four separate beats. 90ms is
the pace Chrome's stagger guidance and Motion both default to; the whole homepage
sequence is done by about 810ms and no single animation runs longer than
`--duration-slow`.

**It is gated on `data-first-load` as well as `data-motion`.** BaseLayout sets that
attribute on arrival and removes it on `astro:after-swap`, so the sequence plays when
someone lands on the site and never again. Moving around inside it already animates,
either the page cross-fade or a tile morphing into the hero, and replaying the entrance
on top of that is two animations fighting over the same elements.

The cost is about 0.2s of mobile LCP, because an element at `opacity: 0` is not painted
as far as the browser is concerned. Mobile performance stays at 99.

## WordReel

The word "design" in the homepage H1 rolls up to "manage" and back, like an arcade
reel, once, about a second after the entrance finishes. `src/components/WordReel.astro`;
no Figma counterpart.

**It plays once and stops, deliberately.** A loop would fail WCAG 2.2.2 Pause, Stop,
Hide, which wants a way to stop anything that moves by itself for over five seconds
beside other content, and a pause button attached to an H1 is worse than no animation.
Don't make it repeat without adding that control.

Only the real word is in the markup. The other two frames are CSS `content` on an
aria-hidden span, which keeps them out of the heading's text (a crawler reads
"I design mobile apps that are easy to use.", not "I designmanagedesign mobile
apps..."), out of the accessibility tree, and out of the DOM, while still sizing the
box so nothing shifts when the reel starts. The first version put all three words in
as real spans and the a11y audit printed the garbled sentence back.

The box is as wide as the longest frame ("manage" is 21px wider than "design" in
Fraunces), and the words are centred in it, so the slack reads as air either side
rather than a hole after the resting word. A box that resized per word would reflow
the rest of the sentence and cost the CLS of 0.

Gated on `data-motion` and `data-first-load` like the entrance sequence.

## View transitions

`<ClientRouter />` is in BaseLayout, so navigation swaps the body on the client instead
of reloading. A project tile's thumbnail and title morph into the case-study hero image
and H1: ProjectTile and CaseHero put the same `transition:name` on each pair
(`case-hero-<slug>` and `case-title-<slug>`), which is why CaseHero takes a `slug` prop
it otherwise has no use for. Names must be unique per page, hence the slug.

Three things this breaks if you forget them:

- **Scripts only evaluate once.** A module script does not re-run when the body is
  swapped, so anything that binds to elements goes dead after the first navigation.
  Every component script is wrapped in `onEachPage` (`src/lib/page-init.ts`), which
  re-runs it on `astro:page-load`.
- **`onEachPage` hands you an AbortSignal, and every `addEventListener` must take it.**
  It runs the setup twice on a first load (once at module evaluation, once on
  `astro:page-load`) and aborts the previous run each time. Without the signal the
  handlers stack: two click listeners on the menu toggle meant one click opened and
  immediately closed it, which the a11y audit caught and a hand test did not.
- **The swap copies `<html>`'s attributes from the incoming page**, which strips
  `data-motion`. BaseLayout's inline script re-applies it on `astro:after-swap`;
  without that, every scroll reveal and the homepage entrance stop running after the
  first navigation while still looking fine on a hard load.

Browsers do not apply `prefers-reduced-motion` to view transitions, so `global.css`
cancels them under that query. Page transitions use `--duration-base`, the morphing
pairs `--duration-slow`.

## Motion

Motion has no Figma counterpart beyond the tile hover, so everything here is a
deliberate addition. It is restrained on purpose: a visitor decides in well under
a minute, so motion is there to orient them, never to make them wait.

Tokens (`tokens.css`): `--duration-fast` 150ms, `--duration-base` 200ms,
`--duration-tile` 250ms, `--duration-slow` 300ms. `--ease-out` for anything
arriving, `--ease-in` for anything leaving. Nothing animates for longer than
300ms, and entrances are slower than the matching exit (the drawer opens in
200ms and closes in 150ms).

**Animate `transform` and `opacity` only.** Animating layout properties would
cost the CLS 0 and the perfect Lighthouse scores.

**The `data-motion` contract.** An inline script in `BaseLayout` head sets
`data-motion` on `<html>` before the first paint, and only when scripting runs
and the visitor has not asked for reduced motion. Every rule that starts an
element hidden is gated on `html[data-motion]`. This is what keeps the site
safe: the global `prefers-reduced-motion` block in `global.css` kills transitions
with `!important`, so anything written as "start at `opacity: 0`, transition in"
would be **permanently invisible** for those visitors. Gating on the attribute
means the hidden state is never applied to them at all. Toggling reduce-motion
mid-visit removes the attribute and reveals anything still waiting.

Never add a reveal that is hidden by CSS alone. `data-reveal` is set by script
(the case-study page) and the matching CSS lives in `global.css`; with no
JavaScript, with reduced motion, or without IntersectionObserver nothing is
hidden in the first place. Check any new reveal in all three modes.

What moves:

| Where | What | Timing |
|---|---|---|
| ProjectTile | image scales 1.05, View pill follows the cursor (Figma) | 250ms |
| MenuDrawer | fades and slides 8px, `@starting-style` + `allow-discrete` so it can animate out of `display: none` | 200ms in, 150ms out |
| NextProject | arrow moves 4px, title underlines, on hover and focus | 150ms |
| NavLinks | colour to `--text-accent` plus an underline on hover | 150ms |
| Home | skill pills, then heading, then tiles, 40ms apart, fade and rise 8px | 300ms each, all done by 500ms |
| Case sections | fade and rise 12px as they enter view, one shot | 300ms |
| ScrollProgress | 2px bar, scaled straight from scroll position, no transition | per frame |

`ScrollProgress` is case-study only, `aria-hidden` (the scrollbar says the same
thing), and stays on with reduced motion because it follows the visitor's own
scrolling rather than animating by itself. It renders `hidden` until its script
takes over, so no-JS never shows a bar stuck at zero.

Hover effects go inside `@media (hover: hover) and (pointer: fine)`, matching
ProjectTile, so a touch device never gets a stuck hover state.

## About page

The bio and the poster sit side by side only from **85em**. Below that they stack. Two
reasons: each column is under 450px there, too narrow a measure for the bio, and the
poster ends up shorter than the text so there is nothing to gain by pairing them.

Where they are paired, **the text sets the height and the poster follows**. The poster
is a 2:3 graphic standing next to text of unpredictable length, so it cannot both fill
its column and finish level with the text, and it cannot be cropped either: the
composition puts a photo in each corner, so any real crop cuts them off. So the image
is taken out of flow (`position: absolute` inside a stretched cell), which stops it
setting the row height, and `object-fit: contain` scales it to whatever height the text
gives it. Its `.case-image` background is cleared, or the placeholder tint shows as a
block of green wherever the image does not reach.

The `@media (min-width: 85em)` block that does this **must stay after the plain
`.about__poster` rule**: same specificity, and a media query adds none, so source order
decides. It silently did nothing when it sat above.

The bio also has `max-width: 640px`, matching the prose caps elsewhere; it had none and
ran to 728px on a wide screen.

## Accessibility requirements (WCAG 2.2 AA)

- Visible focus on everything interactive: `outline: 2px solid var(--focus-ring)`,
  `outline-offset: 2px` (global `:focus-visible`). Never remove outlines without this.
- `<html lang="en">`; landmarks header, nav, main, footer; "Skip to content" link first,
  targeting `<main id="main">`. The footer only renders when it has content: the contact
  row, BackToTop (on Home only with more than 3 projects; never on the 404) or a footer slot.
- Below 64em the sidebar is gone and its email and LinkedIn links are shut inside the menu
  drawer, so ContactFooter repeats them at the end of the page. It is hidden from 64em up,
  where the sidebar carries them. Keep a visible contact route at every breakpoint.
- One H1 per page. Home: "I design mobile apps that are easy to use." (visible, in the intro
  block; it replaced an `.sr-only` "Projects" heading). About: "Hello there, I'm Apurva
  Singh." then H2s. Case study: title H1, sections H2. 404: "Page not found".
- Active nav item has `aria-current="page"`.
- Menu toggle: `<button>` with `aria-expanded`, `aria-controls`, label "Open menu"/"Close menu";
  Esc closes and returns focus to the toggle; the page behind is `inert` while open.
- Project tile: one `<a>`, accessible name = the title (meta and View pill are aria-hidden,
  meta is the `aria-describedby` description). CursorView is pointer-only and aria-hidden.
- Icon links and the menu toggle have 44x44 hit areas via padding; icons stay their Figma size.
  The email icon is a `<button>` ("Copy email address, <email>") that copies `site.email`
  and flashes "Copied!" in a `role="status"` live region (falls back to `mailto:` if copying
  fails). LinkedIn link name: "Apurva on LinkedIn (opens in new tab)". The email in the About
  text stays a real `mailto:` link.
- 404 "4 [avatar] 4" wrapper: `role="img" aria-label="404"`, children aria-hidden. Morse
  bubbles are aria-hidden and decorative (not focusable).
- Avatar: `alt=""`. Video (if added) never plays with reduced motion and has a pause control.
- Reflow at 320px with no horizontal scroll; text resizes to 200% without breaking.
- Don't name `<section>`s with aria-labelledby (avoids landmark clutter); headings do the job.

## Image sizes on phones

A case-study image box is 361x200 on mobile, from the Figma frames. These images are
pictures of phones, and at 361px across that renders a phone about **76px wide**, too
small to read what is on its screen.

A **split** section fixes this for free: its box is 4:3 on mobile and it shows its own
4:3 image rather than swapping to a 16:9 one. Those wide compositions set the phones in
a lot of air; the 4:3 version frames the same phones about **1.7x larger**, so nothing
is cropped to get there.

A **stacked** section stays 16:9, and so do the hero and the project tiles. Their only
image is the wide one, so a taller box could only zoom by cropping, and that was
measured as destructive: a 4:3 crop cuts the outer two phones off Spunk's four-up, the
left phone off Life's booklist section, and slices the browser windows on Event
Management, Website redesign and the Laterloft site. The widest composition
(Website redesign's hero, spanning 128 to 1912 of 2016) leaves room for only a 13% zoom
before it clips, which is not worth having.

Making those bigger means reframing the compositions, not cropping them: for `laterloft`
and `laterloft-site` through `scripts/compose-mockups.mjs`, for the other four by moving
the Figma frames. `laterloft`'s have been reframed this way, so its stacked section and
hero are larger than the Figma four's.

`scripts/audit-mockup-margins.mjs` prints how the artwork sits inside every case-study
image: the margin on each side, and a warning when they are uneven or the artwork runs
off an edge. Run it after changing a scene. A bottom margin of 0 is expected on gallery
squares, where the phone is meant to run off, and on the Figma four, whose compositions
bleed a phone off the bottom on purpose.

When editing scenes in that script, remember a phone stands about `innerW * 2.17` tall
once the bezel is on (bezel is `round(innerW * 0.033)` and the screen is 0.475 wide for
its height). Centre that height in the canvas. Sections 03 and 05 were rescaled from
1072x800 to 1608x1200 without recomputing `y`, which left 90px empty above each phone
while 50px of it ran off the bottom, visible on the live site before anyone noticed.

## Case-study section layout

A section with an image keeps the Figma layout: text on the left (440fr), image on
the right (536fr) for split, or capped text with a full-width image under it for
stacked.

A section with **no** image used to be the same capped block of text with the rest of
the content column empty beside it, which got worse as the copy got shorter. From
64em up it is now one row on the same 440/536 grid: eyebrow and heading on the left,
body on the right, so the eyebrow, heading and right-hand edge line up with the
sections that do have images and one grid runs down the page. Below 64em it stacks as
before.

- The grid has a third `1fr` row that nothing is placed in. The body spans all three.
  Without it, a body longer than the heading stretches the two rows it spans and the
  heading drifts into the middle of the section (visible on Spunk and Life, which run
  three paragraphs per section).
- Consecutive image-less sections get a hairline between them (`+` sibling), so a run
  of them reads as one list. Only between two of them, so it never doubles the divider
  under the meta row or hangs under an image.
- These rules must stay after the `max-width` rules above them in the file: same
  specificity, so source order decides.

In that row the eyebrow and heading are wrapped in `.case-section__head` and the two
columns are centred against each other (`align-items: center`), so the heading sits
level with the body rather than hanging from the top. The wrapper is what makes that
possible: with the eyebrow and heading as separate grid items there is no single box to
centre, and `align-items: start` leaves the body at its natural height so spacer rows
do not fix it either. Below 64em it stacks and the wrapper just carries the gap.

From 90em up, a split section with an image changes again: the text column narrows to
360fr and the image takes 616fr, so the screens get more room. The image stays inside
the page padding, lining up with the hero and the stacked sections; an earlier version
bled it into the padding to the edge of the viewport and that was rejected as not
looking good. The aspect ratio is unchanged, so the box still has a known height and
CLS stays 0. Held back to 90em because at 1024 the text column would be about 200px.
**`split.sizes` in `src/lib/image-sizes.ts` carries the matching formula**
(`(100vw - 464px) * 0.631`): change one without the other and the browser picks the
wrong file.
- Definition of done for a PR that changes UI: `npm run check`, `npm run audit:a11y` and
  `npm run audit:lighthouse` pass; keyboard-only pass; NVDA/VoiceOver pass for Home and one
  case study before merging.

## Workflow: edit on a branch, open a PR, check the preview, merge

1. `git switch main && git pull`, then `git switch -c <type>/<short-name>`
   (types: `feat`, `fix`, `content`, `docs`, `chore`).
2. Make the change. Run `npm run check` and `npm run build`; for UI changes also the audits.
3. Commit with a conventional message (`feat: …`, `fix: …`, `content: …`, `docs: …`).
4. Push and open a PR to `main` (`gh pr create`). Vercel posts a preview link on the PR
   (behind Vercel login by default).
5. The owner checks the preview, then merges (squash). `main` deploys to production.
6. For a release: add a short entry to `CHANGELOG.md` in the PR, and after merging tag it
   (`git tag -a vX.Y.Z <merge-commit> -m "..."`, `git push origin vX.Y.Z`).
   Patch = fixes/content tweaks, minor = new case study or feature.

Rollback: Vercel dashboard → Deployments → previous deployment → "Promote to Production",
or revert the PR on GitHub.

## Domain

Keep everything domain-agnostic. The site URL comes from `SITE_URL` (set it in Vercel if a
custom domain is added) or Vercel's `VERCEL_PROJECT_PRODUCTION_URL`; see `astro.config.mjs`.
`vercel.json` sets `trailingSlash: false`, and canonical URLs have no trailing slash.

## Don'ts

- Don't commit secrets, tokens or `.env` files.
- Don't push to `main` or force-push.
- Don't add Tailwind or another CSS framework.
- Don't change Figma-derived token values to fix a one-off; fix the component or ask.
- Don't hide focus outlines, add `tabindex` > 0, or use `aria-label` that drops visible text.
