# Eight-Phase Website Workflow

## Core Constraint

Change only the current phase. Leave future-phase concerns untouched until the user approves the next step.

## Phase 1: Skeleton

Goal: draw the structure of the site without styling it.

Do:
- create the navbar structure and show where navigation, logo, call-to-action, and utility items will sit
- block out hero, content sections, cards, footer, and other major regions
- define spacing rhythm, layout proportions, approximate dimensions, breakpoints, and placeholder boxes
- show where typography will be placed and how big or prominent each text block should feel
- reserve explicit spaces for future assets with labels such as `[logo]`, `[hero image]`, or `[gallery]`

Do not:
- add real images, icons, logos, or other assets
- add a color palette
- choose final fonts
- add shadows, hover states, gradients, or animation

Deliver:
- a wireframe-style implementation or structural mockup
- a list of reserved asset slots
- a note about what is deferred to phase 2 and beyond

## Phase 2: Color

Goal: apply the color system without changing the layout direction.

Do:
- define color tokens or variables for background, surface, text, accent, border, and state colors
- apply the palette to the phase 1 structure
- make only minimal contrast-driven layout tweaks when necessary

Do not:
- add assets
- change the font family
- add advanced shadows, texture, or motion

Deliver:
- the palette
- the updated layout with color applied
- a note that typography is still pending approval

## Phase 3: Typography

Goal: choose and apply the type system after the user approves color.

Do:
- select the font pairing or font stack
- define scale, weight, line height, spacing, and hierarchy
- keep the asset placeholders intact

Do not:
- add images or other assets
- redesign the layout unless typography forces a minor adjustment
- jump into surface polish or motion

Deliver:
- the font choices
- type tokens or reusable CSS variables when relevant
- the updated composition with typography applied

## Phase 4: Detail

Goal: add depth and interface finish without introducing motion or real assets.

Do:
- refine the grid and alignment
- add borders, radii, shadows, highlights, sheen, glass, texture, or other surface treatment when appropriate
- define hover states and static interaction cues

Do not:
- add assets
- add animation timing or movement

Deliver:
- the detail pass
- a concise explanation of the surface language
- confirmation that motion is still deferred

## Phase 5: Motion

Goal: add soft, purposeful movement.

Do:
- add subtle transitions, hover motion, reveals, and feedback states
- keep durations restrained and ease curves smooth
- support reduced motion

Do not:
- add assets if they are not already part of the project
- turn the experience into a motion showcase

Deliver:
- the motion behaviors added
- any timing tokens or shared transition rules

## Phase 6: Asset Insertion

Goal: place the actual assets into the reserved slots with minimal redesign.

Do:
- insert the provided or newly available assets
- crop, fit, and position them cleanly in the reserved areas
- make only the small changes required to avoid breakage

Do not:
- fully re-theme the entire page around the assets yet
- overhaul layout, palette, or typography unless something breaks

Deliver:
- the site with real assets inserted
- a note about what should be adapted in phase 7

## Phase 7: Asset Adaptation

Goal: make the whole website feel native to the assets.

Do:
- rebalance composition, accents, image treatment, and section emphasis around the assets
- tune colors, overlays, spacing, and focal points so the assets belong to the system
- adapt supporting UI details to match the asset tone

Do not:
- treat this as a total restart
- undo previously approved decisions without explaining why

Deliver:
- the harmonized version of the site
- the rationale for the major adaptations

## Phase 8: Final Polish

Goal: finish the site so it feels smooth, cohesive, and ready to ship.

Do:
- tighten spacing, alignment, consistency, and responsive edge cases
- clean up interaction roughness
- check accessibility, performance-sensitive choices, and visual continuity
- make final restraint-based improvements instead of adding noise

Deliver:
- the polished final result
- a short list of final QA notes or remaining risks if any

## Approval Language

At the end of each phase, ask a simple continuation question. Prefer short prompts such as:

- `Approve this phase and continue?`
- `Want changes here before I move to the next phase?`

## Skip-Ahead Rule

If the user explicitly asks to begin at a later phase, accept that request. State which earlier phases are being treated as assumed or already approved, then continue without backfilling them unless the user asks.
