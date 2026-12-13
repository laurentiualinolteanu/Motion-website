---
name: motion-site-builder
description: Build a one-page, scroll-driven marketing site in the house style of the Motion-website reference library. Use when the user asks for an animated landing page, a site "like the reels", a hero where a product assembles or transforms on scroll, a page that reskins per section, or a cinematic property or brand site.
---

# Motion site builder

Turn a one-page brief into a site that moves the way the reference library moves. This skill holds the house style, so you do not re-read the whole library of PDFs on every job.

## When to use it

Use it when motion is the product: a product that assembles on scroll, a page that reskins per chapter, a cinematic scene sequence, a property walkthrough, a scroll story, a single hero that has to feel expensive.

Do not use it for multi-page apps, dashboards, checkout flows, documentation, or admin tools. Motion fights those.

## The library

The briefs live in the repo this skill came from: `NN. Brief <Brand>.pdf` and `NN. Video <Brand>.mp4`, at the repo root, two levels above this folder. `index.md` lists every entry with its number, brand, vertical and reel link. Whenever a new entry is appended to the library, add its row to `index.md` here.

Where to look for a brief, in order:

1. If the repo is cloned, `<repo>/NN. Brief <Brand>.pdf`. A symlinked install keeps this path working; a copied install does not, so ask for the clone path or use step 2.
2. If only this folder is installed, read the brief from GitHub: `https://raw.githubusercontent.com/laurentiualinolteanu/Motion-website/main/NN.%20Brief%20<Brand>.pdf` (URL-encode the space and any accented character), or open the same path on github.com.
3. If neither is reachable, say so and build from the archetypes and recipes here alone, and tell the user which entry you would have read.

Read only what you pick: two or three briefs, page 1 only. Page 1 holds the on-screen copy in order and a paste-ready English brief with STACK, VISUAL LANGUAGE, STRUCTURE AND SCROLL, MOTION and CONTENT. Pages 2 and up are timestamped frames; open them, or the video, only when timing or easing is unclear.

Never read all of them. The patterns below are the extraction.

## Step 1: pick two or three entries

Three passes, in this order. Stop at the first entry that wins on all three.

1. **Vertical.** What business is it? Beauty, coffee, property, watches, automotive, services, fantasy. `index.md` lists every entry in the library with its vertical (entry 48 has no brief or video).
2. **Motion mechanism.** What actually moves? Product assembly, colour-block chapters, scene crossfade, build sequence, mask reveal, interactive demo. Match the mechanism, not the mood.
3. **Tone.** Palette family from `references/palettes.md`, type pairing from `references/typography.md`.

Rule of thumb: one primary entry for structure, one for motion, one for palette or type. More than three references produces a collage.

Worked picks:

- "Landing page for a protein powder, the tin builds on scroll" → primary 24 (More, matcha), motion 12 (MIDNIGHT BREW, layered fill), palette 33 (PALMO COCONUT, cream plus one accent).
- "Luxury villa developer, cinematic" → primary 44 (MERIDIAN), motion 61 (Sable, held hero video), type 62 (ERA Residences, tall display serif).
- "Coffee shop, one page, four drinks" → primary 19 (SWIRL, pinned colour worlds), motion 15 (GRID, colour-block swap), palette 34 (BAYOU).
- "Bike brand, frame draws itself" → primary 78 (APEX CYCLES), structure 82 (Motto Cycle for the product and FAQ sections), palette 78 for the black stage plus bone product section.

State the numbers you used and why, in one line, before you build.

## Step 2: scaffold

- Next.js (App Router) + TypeScript + Tailwind. Every entry in the library uses this stack.
- Motion: GSAP ScrollTrigger + Lenis for scrubbed sequences and pins (most entries). Motion (Framer Motion) for simple reveals and crossfades (entries 61 and later). Three.js or React Three Fiber only when the reference is a real 3D object (31, 54, 60, 66, 67, 85, 86). A pre-rendered image sequence is usually cheaper and looks the same on a laptop.
- One component per section in `components/sections/`, composed in `app/page.tsx`. No CMS.
- Tokens first: colours, type scale, spacing and easing as CSS variables or `tailwind.config.ts` values, taken from the palette and typography references. No hardcoded hex in components.

## Step 3: build section by section

Order: hero, then the scroll beat that carries the idea, then the supporting sections, then the closing call to action. Show each section when it is finished and let the user steer before the next one.

For each section: structure, then copy, then motion, then check it against the chosen brief. The brief's STRUCTURE AND SCROLL list is the spine; keep the order of beats.

## Step 4: verify

- Scroll it at real speed. A scrub that jumps is a broken scrub.
- Mobile: portrait video and pinned scenes need their own treatment (61 keeps the video full height on phones and letterboxes it on desktop).
- `prefers-reduced-motion`: swap scrubs for stills or a poster frame. A dozen entries ask for this. Treat it as required, not optional.
- Asset budget: under 4 MB for a product page (67), 6 MB for a story page (75), 8 MB for a painted sequence (81). Compress to WebP or AVIF and lazy-load below the fold.
- One H1 per page. Section headings are H2. Labels are not headings.

## Hard rules

These come from the briefs and hold for every build.

- Never invent a price, client, certification, award, completion date, address, phone number, health claim, performance figure or testimonial. If the source has no value, ship a visible placeholder: `[25] residences`, `[104-244] m2`, `[price]`.
- Never repeat a creator's claim from the reel ("$3500 website", "built from a single prompt", "Claude Code can't do that"). Those are marketing, not facts about the build.
- Never ship the creator's phone number, email or live demo URL as the client's (60, 62, 65).
- No real manufacturer logos or badges without permission (65, 66, 67, 78, 84). Use generic silhouettes or licensed photos.
- Regulated categories keep their guard rails: age gate for nicotine (77), no returns or performance claims for finance (83), no trademarked data claims (69), verify third-party statistics before publishing (74).
- Fix the reference's garbled AI text instead of copying it (66 "1V8", 70 "Midnight Cofe Order", 69 nav labels, 82 leftover earbud copy).
- One H1. Real labels on every button and nav item. Visible form labels and 4.5:1 contrast (68).
- Respect `prefers-reduced-motion`.

## Files in this skill

- `references/archetypes.md` - 14 section archetypes, each with the motion that belongs to it and the entries to read.
- `references/palettes.md` - 8 palette families with hex codes and the entries they come from.
- `references/typography.md` - display and text pairings, type scale, tracking rules.
- `references/motion.md` - animation recipes with timings, easing and reduced-motion fallbacks.
- `index.md` - every entry in the library with number, brand, vertical and reel link (entry 48 has no brief or video).
