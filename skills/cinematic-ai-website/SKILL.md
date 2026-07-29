---
name: cinematic-ai-website
description: >
  Build polished, mobile-responsive cinematic marketing websites from visual
  references and restrained AI-generated video assets. Use when the user wants
  an animated landing page, video-backed website, scroll-controlled hero,
  immersive brand site, or a repeatable reference-to-assets-to-Claude workflow.
  Establish one strong visual direction first, generate motion assets that
  preserve composition, build the hero before the full site, iterate section by
  section, and finish with responsive, readability, motion, and continuity QA.
allowed-tools: Bash, Read, Write, Edit, AskUserQuestion
---

# Cinematic AI Website

Create a coherent cinematic site by directing three layers separately:

1. **Art direction** — references, palette, typography, spacing, composition.
2. **Motion assets** — subtle loops or scroll-driven video that preserve the
   reference image rather than inventing uncontrolled camera movement.
3. **Web experience** — semantic content, responsive layout, motion behavior,
   accessibility, performance, and conversion flow.

Do not one-shot the entire site from a vague prompt. Lock the visual system with
one hero, verify it, and then expand.

## Operating principles

- Treat visual references as inspiration, not permission to copy protected
  branding, text, or distinctive artwork.
- Ask for the brand, audience, page goal, desired mood, required sections,
  available assets, implementation stack, and deployment target.
- If the user has no references, help them define search terms and an art
  direction. Do not browse unless browsing is available and authorized.
- Prefer a single strong reference family over a mood board containing
  conflicting styles.
- Preserve negative space deliberately so headlines and calls to action remain
  readable.
- Use motion to support hierarchy. Avoid motion everywhere.
- Never spend paid generation credits or publish externally without explicit
  user approval.

## Phase 1 — Direct the concept

Read `references/workflow.md`, then create a compact creative brief containing:

- site purpose and primary CTA;
- audience and brand promise;
- 3–5 visual adjectives;
- palette and typography direction;
- hero composition and intended text-safe area;
- motion behavior;
- page sections and narrative order;
- mobile strategy;
- asset-generation plan.

Present the brief before generating paid assets or implementing a large site.

## Phase 2 — Produce the anchor asset

Select or generate a 16:9 hero still that establishes the site’s visual system.
For a text-led hero, deliberately position the focal object away from the copy
and preserve ample negative space.

Approve the still before animating it. If the still is weak, fix the still; do
not expect video generation or CSS to rescue it.

When animating:

- describe the intended subject motion precisely;
- explicitly lock subject size and position when required;
- prohibit zooms, reframing, and camera drift unless they are intentional;
- favor slow, loopable, low-amplitude motion;
- render at an appropriate duration, resolution, and aspect ratio;
- inspect the first frame, last frame, loop seam, compression, and text-safe
  region.

Use the prompt patterns in `references/prompt-patterns.md`.

## Phase 3 — Build and approve the hero

Implement only the hero first.

- Establish the final background color, typography scale, container widths,
  spacing rhythm, navigation, CTA treatment, and responsive breakpoint logic.
- Add the hero video without an automatic dark overlay.
- Add an overlay only when contrast measurements or real visual inspection show
  it is necessary.
- Use `muted`, `playsInline`, and an appropriate preload strategy for autoplay
  background video.
- Supply a poster and reduced-motion fallback.
- Avoid hover-only interactions for essential information.

Verify the hero at desktop and mobile widths before continuing.

## Phase 4 — Expand the page in controlled passes

Build one or two sections at a time using the approved design system.

For pinned or scroll-driven video:

- decide whether the video is fixed, sticky, or scroll-scrubbed;
- define the exact section in which it is active;
- keep copy readable without putting opaque cards everywhere;
- make the handoff to the next background gradual;
- disable or simplify expensive effects on mobile and reduced-motion devices.

After each pass, review:

- whether adjacent sections are too similar;
- whether text density has increased;
- whether the established palette, type, radii, and spacing are being reused;
- whether the layout feels authored rather than template-generated;
- whether any decorative border, glow, or gradient looks generic.

Remove weak or redundant sections instead of polishing them indefinitely.

## Phase 5 — Unify art direction

Sample colors from the actual visual assets and use them as design tokens.
Do not eyeball several almost-matching blacks or dark blues.

When the lower page feels empty, add a purposeful secondary asset only if it
supports the narrative. A footer or CTA video may span both regions when the
transition is visually continuous, but links must retain sufficient contrast.

Use gradients as transition devices, not as decoration by default.

## Phase 6 — Complete routes and content

After the landing page is approved, extend the same system to secondary routes.
Reuse components and tokens, but vary composition so every page is not a clone.

Confirm:

- navigation routes work;
- each page has a clear purpose and CTA;
- content is real or visibly marked as placeholder;
- page metadata, headings, alt text, and landmarks are correct;
- forms have validation, labels, success, and error states.

## Phase 7 — Quality gates

Do not call the site complete until all gates pass.

### Visual

- consistent palette and typography;
- readable text over every video frame;
- no abrupt background discontinuities;
- no accidental overlays or washed-out assets;
- no generic AI-style borders or excess text;
- intentional first viewport and final CTA.

### Motion

- video does not resize, jump, or drift unexpectedly;
- scroll-scrub behavior works forward and backward;
- loops do not visibly pop;
- transitions are softened where scenes change;
- reduced-motion users receive a still or simplified experience.

### Responsive

- inspect narrow mobile, wide mobile, tablet, laptop, and large desktop;
- no clipped focal objects or off-screen CTAs;
- navigation and cards reflow cleanly;
- mobile video strategy is explicit: crop-safe source, alternate asset, or
  static poster.

### Engineering

- videos are compressed and use web-friendly codecs;
- posters reserve layout space;
- below-the-fold media is lazy-loaded;
- no console errors or broken routes;
- semantic HTML and keyboard operation are intact;
- Core Web Vitals are not sacrificed for spectacle.

## Optional — Create a launch package

Only when requested, prepare:

- a short screen-recording plan that starts on the strongest frame;
- a concise value-first social caption;
- a second comment or follow-up containing the resource or lead magnet;
- appropriate product/company mentions when they are genuinely relevant.

Do not post, tag accounts, upload media, or send messages without explicit
confirmation at action time.

## Deliverables

Return:

- the creative brief;
- asset manifest with source, license/ownership, dimensions, and purpose;
- implemented site or implementation plan;
- QA results and known limitations;
- optional launch copy.

State clearly which assets were generated, licensed, supplied by the user, or
used only as references.
