# Anti-Slop Filter — Lembah Sekar Adaptation

This is an original project-specific checklist inspired by the public anti-slop repository. It is not a reproduction of its complete 40-rule text or skill files.

## Three levels of review

### Hard gate
Reject or fix before delivery:
- Non-functional controls or fake affordances.
- Placeholder content presented as real.
- Invented metrics, testimonials, player counts, activity feeds, or rewards.
- Unreadable contrast, hidden focus, keyboard traps, or unusable touch targets.
- Broken responsive layout, overflow, clipped labels, or inaccessible menus.
- Visual effects that hide gameplay-critical information.
- Comments that falsely claim behavior or tests that were not run.

### Purpose test
For every element ask:
- What gameplay, narrative, usability, or composition purpose does it serve?
- Does it improve hierarchy or only fill empty space?
- Is it consistent with `DESIGN.md`?
- Is it the simplest effective solution?
- Does it repeat a pattern without adding meaning?

### Craft test
- Vary composition according to content; avoid repetitive card grids and uniform sections.
- Avoid automatic gradients, glass panels, excessive rounding, glow, badges, decorative icons, and perpetual animation.
- Use meaningful empty/loading/error states.
- Use real data or clearly label mock data.
- Use concise, concrete, natural copy.
- Keep code comments only when they explain non-obvious intent, constraints, trade-offs, or hazards.
- Ensure visual liveliness through intentional asymmetry, material variation, scale, rhythm, and focal hierarchy—not random decoration.

## Liveliness dials
Evaluate 1–5:
1. Character: distinctive silhouette, voice, or visual motif.
2. Rhythm: variation in density, spacing, pacing, and motion.
3. Specificity: details tied to Lembah Sekar rather than generic fantasy/game templates.

Low scores require a reasoned revision, not arbitrary decoration.

## Design Read
Before implementing UI or major visual composition, summarize:
- Intended user/player task.
- Visual hierarchy.
- Signature project-specific details.
- Responsive and accessibility considerations.
- Deliberate exceptions to anti-slop rules.

## Delivery gate
Report PASS / FAIL / NOT TESTED for function, clarity, visual purpose, accessibility, responsive behavior, copy specificity, and comment quality. Never mark untested behavior as PASS.

## Scope
Apply to UI, visual composition, user-facing copy, and code comments. Do not burden backend-only, infrastructure-only, or test-only tasks with UI design rules.
