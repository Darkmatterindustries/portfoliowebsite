## Summary
Phase 1 UX/UI polish with subtle motion and smoother onboarding, respecting reduced-motion.

## Changes
- Preloader now fades out; content fades/defocuses in
- Small cascade for hero: headline, subtitle, CTAs
- Stacked chevrons for scroll cue
- Kept glass hover/elevation consistent
- 1s minimum loader time; accessible focus states

## Why
Better first impression, “alive” feel, no overwhelm.

## A11y
Honors prefers-reduced-motion; clear focus-visible rings.

## Performance
Transforms/opacity only; minimal JS; no heavy libs.

## Verify
- Loader fades; page reveals smoothly
- Hero cascade is subtle
- Focus rings when tabbing
- Reduced-motion: only essential fades

## Next (Phase 2)
Card tilt, counters roll-up, staggered reveals.
