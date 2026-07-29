# Prompt patterns

Adapt these patterns to the project. They are intentionally vendor-neutral and
should be combined with concrete brand and content details.

## Recompose a reference still

> Create an original widescreen composition inspired by the reference’s
> [materials / lighting / depth / mood], without copying its branding or exact
> artwork. Place [focal object] in the [position] and preserve generous,
> low-detail negative space in the [text region]. Use a 16:9 composition suitable
> for a responsive website hero. No text, logos, or UI inside the image.

## Animate a still with a locked camera

> Animate only [subject motion]. Keep the subject’s scale, position, framing,
> lighting, and silhouette stable. Use a locked camera: no zoom, dolly, pan,
> tilt, crop change, or reframing. Motion should be slow, smooth, physically
> plausible, and suitable for a seamless background loop.

## Establish the hero

> Build only the responsive hero and navigation first. Use the supplied brief
> and assets. Establish the page background, typography, spacing, CTA hierarchy,
> and mobile behavior. Keep the background pure [token] and reserve the media
> layer for a video I will provide. Do not invent additional sections yet.

## Integrate the hero video

> Add [asset] as the hero background. Preserve its natural brightness and do not
> add a global dark overlay by default. Keep all text readable using composition,
> localized contrast treatment, or a subtle gradient only where required.
> Provide a poster, muted inline autoplay where supported, and a reduced-motion
> fallback.

## Create a pinned continuation

> Keep the hero media visually pinned through the next section while the hero
> copy exits and the next content enters. Arrange concise text around the
> text-safe regions of the media. Avoid opaque cards unless necessary for
> readability. End the pinned treatment at [boundary] and transition smoothly
> into [background token].

## Expand from the approved system

> Using the approved hero’s typography, palette, spacing, radii, and motion
> language, build [N] additional sections for [narrative]. Vary composition from
> section to section. Keep copy concise. Do not repeat the same card grid in
> adjacent sections, and avoid generic glowing borders or decorative strokes.

## Correct repetition

> Remove [section] because it repeats the structure and purpose of [other
> section]. Replace it only if a distinct narrative beat is missing; otherwise
> tighten the page.

## Match the media palette

> Replace near-matching background colors with design tokens sampled from the
> supplied media. The transition from video to page background should appear
> continuous. Document the final color values.

## Smooth a hard transition

> The transition at [boundary] is abrupt. Blend the media into the solid page
> color using a controlled localized fade. Do not wash out the entire video or
> reduce contrast elsewhere.

## Add a CTA/footer asset

> Use [asset] across the final CTA and footer as one continuous visual field.
> Remove any divider that breaks the composition. Preserve readable links across
> all frames, and provide a static fallback for reduced motion and constrained
> devices.

## Add scroll-controlled playback

> Tie [video] playback to scroll progress only within [section]. Scrolling
> backward must reverse playback. Clamp progress, avoid seeking before metadata
> is available, and keep updates animation-frame synchronized. Provide a static
> or simplified reduced-motion mode and verify mobile behavior.

## Extend secondary pages

> Build [routes] from the same design system and asset family. Reuse tokens and
> components, but give each page a distinct content hierarchy and composition.
> Implement working navigation, responsive layouts, metadata, and form states.

## Final audit

> Audit the finished site for visual continuity, video readability, repetition,
> responsive cropping, reduced motion, keyboard access, media performance,
> broken routes, console errors, and placeholder copy. Fix issues and report
> what changed plus any remaining limitations.

## Optional social launch package

> Prepare a short screen-recording route that begins on the strongest frame and
> demonstrates the most legible interactions. Draft one concise value-first
> post and a separate follow-up containing the resource link or lead magnet.
> Do not publish or tag anyone.
