# Workflow

This workflow was distilled from Viktor Oddy’s 16:46 tutorial, “Claude Fable 5
Just Changed Web Design Forever,” which was embedded in the supplied X post.
The instructions below generalize the demonstrated process so it remains useful
across models and tools.

## Intake

Collect:

- brand or project name;
- product, audience, and desired action;
- required pages and sections;
- visual references;
- available logos, fonts, images, videos, and copy;
- preferred framework;
- budget for generated assets;
- whether the user wants a launch/promotion package.

If several answers are missing, propose a direction and ask only about decisions
that would materially change the outcome.

## Demonstrated sequence

1. Find a 3D or motion-friendly visual reference.
2. Recompose it as a wide hero still with deliberate empty space.
3. Animate the still with restrained subject motion and a locked camera.
4. Establish the hero design before integrating the video.
5. Add the video as the hero background and tune the accent color.
6. Extend the fixed/pinned visual into a following text-led section.
7. Remove repetitive sections and generate the remainder from the approved
   design system.
8. Match page colors to the actual media assets.
9. Replace generic borders and weak visual treatments.
10. Add secondary video assets to the CTA/footer or another sparse section.
11. Tie the hero video to scroll when that interaction supports the concept.
12. Smooth abrupt transitions with a controlled fade into the solid page color.
13. Remove excess tiles or cards where the page becomes too dense.
14. Build secondary routes using the same principles.
15. Record the strongest journey through the site and, if requested, prepare a
    value-first social launch.

## Adaptation rules

The original demonstration uses named commercial tools. Treat them as
replaceable roles:

- **reference discovery** — any lawful inspiration source;
- **still generation/editing** — an image model or a human-made asset;
- **image-to-video** — a model capable of constrained motion;
- **site implementation** — Claude Code or another coding agent;
- **inspection** — browser and device testing;
- **recording** — any screen recorder.

Use the tools available to the user. Do not claim a particular vendor is
required.

## Decision points

### Fixed versus scroll-scrubbed video

Choose fixed/sticky playback when the video is ambient and the page should
remain easy to navigate. Choose scroll-scrubbing when the visual progression
communicates a story and reverse scrolling should reverse the motion.

### One asset versus several

Start with one hero asset. Add a second only when a later section lacks visual
support or the narrative changes. More media is not automatically more
cinematic.

### Overlay versus no overlay

Start without an overlay to preserve image quality. Add a localized gradient,
scrim, text shadow, or alternate composition only when readability demands it.
The no-overlay instruction is a creative default, not permission to fail
contrast requirements.

### Desktop versus mobile

Select one:

- a crop-safe wide asset;
- a dedicated portrait/mobile render;
- a static poster on mobile;
- a simplified CSS/SVG treatment.

Do not discover the mobile strategy after all assets are generated.

## Common failure modes

- Generating an entire site before approving the hero.
- Animating a poor still.
- Letting image-to-video tools zoom or move the focal object unintentionally.
- Using mismatched near-black backgrounds around video.
- Repeating the same card grid in consecutive sections.
- Adding decorative strokes and glows that make the page look generic.
- Allowing links to disappear over bright or detailed video frames.
- Treating the desktop crop as the mobile solution.
- Adding scroll-scrubbing without a reduced-motion fallback.
- Publishing a screen recording whose first frame is visually weak.
