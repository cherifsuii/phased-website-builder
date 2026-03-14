---
name: phased-website-builder
description: "Create or refine websites through an eight-phase, approval-gated design workflow. Use when Codex needs to build a landing page, marketing site, portfolio, product site, homepage, section, or full web interface in deliberate passes: (1) skeleton and layout only, (2) color palette, (3) typography, (4) surface/detail treatment, (5) subtle motion, (6) asset insertion, (7) adaptation of the design to the assets, and (8) final polish. Especially useful when the user wants wireframe-first website work, wants strict control over each visual layer, or wants to approve each phase before the next one starts."
---

# Phased Website Builder

## Overview

Build the website one phase at a time and stop after each phase for approval. Keep each pass narrow, avoid leaking later-phase decisions into earlier phases, and preserve explicit placeholders for assets until the workflow reaches the asset phases.

Read [references/phases.md](references/phases.md) before substantial work. Read [references/portable-prompt.md](references/portable-prompt.md) only when the user wants to reuse the same workflow in Cursor, Cloud Code, or another agent tool.

## Workflow

1. Identify the current phase.
2. Execute only that phase's allowed changes.
3. Summarize what changed, list remaining placeholders or unresolved inputs, and ask whether to continue.

Default to phase 1 unless the user explicitly asks to resume at a later phase or the existing project clearly shows that earlier phases are already approved.

## Operating Rules

Use the existing framework and file structure when a codebase already exists. If there is no code yet, create only the minimum files and code needed for the current phase.

Keep responsiveness in view from phase 1 onward. Define desktop and mobile intent early, even in wireframe-only work.

Do not introduce images, illustrations, icons, logos, videos, or other real assets before phase 6. Use explicit placeholders such as `[logo]`, `[hero image]`, `[card media]`, or empty blocks with reserved dimensions.

Do not introduce colors before phase 2, final typography before phase 3, surface effects before phase 4, motion before phase 5, or asset-driven redesign before phase 7.

When the user rejects a phase, revise only that phase unless they explicitly request a broader rollback.

Prefer design tokens or variables when introducing colors, typography, spacing, radii, shadows, and motion. This keeps the work editable as the user approves each pass.

Keep motion soft and purposeful. Respect `prefers-reduced-motion` whenever code is involved.

## Approval Gates

After every phase, stop and ask a direct continuation question such as:

- `Approve phase 1 and continue to phase 2?`
- `Want revisions in this phase before I move on?`

If the user asks to skip ahead, note the assumption and continue from the requested phase.

## Deliverables Per Phase

For every completed phase, provide:

- the files changed or artifacts produced
- the exact phase completed
- what remains intentionally deferred to later phases
- the approval question for the next phase

## Phase Summary

Follow this contract:

1. Skeleton: layout, navbar, spacing, section boxes, dimension hints, font placement only.
2. Color: palette and color application only.
3. Typography: font pairing, type scale, weights, and text rhythm only.
4. Detail: shadows, borders, hover states, grid refinement, texture, sheen, and other surface treatment.
5. Motion: subtle transitions and animations only.
6. Asset insertion: place real assets into reserved slots with minimal redesign.
7. Asset adaptation: harmonize the full design around the assets.
8. Final polish: smoothness, consistency, responsiveness, accessibility, and finish.

Use the detailed rules in [references/phases.md](references/phases.md) for the phase-by-phase boundaries.
