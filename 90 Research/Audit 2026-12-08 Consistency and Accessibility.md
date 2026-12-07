---
title: Audit 2026-12-08 Consistency and Accessibility
type: research
status: research
owner: phil
created: 2026-12-08
updated: 2026-12-08
tags: [research, audit, accessibility, defaults]
related: ["[[Defaults Matrix]]", "[[Inventory]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Spacing and Density]]", "[[ADR-0029 Desktop density and type scale]]"]
depends_on: []
---

# Audit 2026-12-08 Consistency and Accessibility

> [!info] Summary
> A static read of the component notes (no code run). It checks the Defaults Matrix source rows against the density tokens, the Accessibility sections against the template, and whether the owner's candidate list (Color well, Toast and Banner variants, Empty state) needs new notes. Result: three small fixes made, six findings for the note owners, no new notes needed.

## Coverage of the candidate list

| Candidate | Result | Where it lives |
|---|---|---|
| Color well | no new note | the popup variant of [[Color Picker]] is a swatch button that opens the picker (Anatomy part 1) |
| Toast | no new note | [[Snackbar]] (variants: single line, two lines, with action, with close, centered) |
| Banner variants | no new note | [[Banner]] |
| Empty state | no new note | [[Empty States]] pattern, with its rules and acceptance criteria |

## Defaults Matrix consistency

Method: every Dimensions row with the property height, min width or min height and the token `density.control_height` in the component notes was compared with 40, 32 and 28 (ADR-0029).

- Seven rows differ. Five are derived values and are consistent by construction: Bar body and Frame strip (the control height plus 8: 48, 40, 36), Layer Window bar (the control height plus two gaps: 48, 40, 36) and Autocomplete (56 with a floating label at default).
- One was wrong: the Image row for a row avatar had 40, 32, 24 under the token `density.control_height`, but those are row heights. Fixed: the token is now `density.row_height`.
- The matrix itself is generated from these tables; `defaults_matrix.py --check` stays the gate.

## Accessibility sections

Method: each component note's Accessibility section was searched for a role statement and for keys or focus.

- Fixed: [[Extended Floating Action Button]] had no keys line; it now says one Tab stop, Enter and Space activate.
- No role statement (findings for the note owners, not changed here because a role cannot be stated without reading the code): [[Application Window]] (the window is published with its title, no role named), [[Auto Hide]], [[Form Row]] (name and description of the control are stated, no group role), [[Launcher]] (roles are given as names per part), [[Peek]] (the handle is not exposed until a focus model exists, as the note says) and [[ScrollBox]] (a Tab stop with a name, no role).
- No keys or focus statement in the Accessibility section but present in Behavior: [[Accordion]], [[List]], [[List Item]], [[Segmented Button]], [[Button Group]], [[Time Input]], [[Tree Node]]. The template asks for keys in Accessibility; a one-line cross reference to Behavior would close this.
- Non-interactive elements (Bitmap, Canvas, Circle, FlexBox, Grid, Image, Path Block, Ring Block, SVG, Text, Text Selection) have no keys by design.
- Notes with fewer than 8 acceptance criteria are all layout or drawing primitives (Bitmap, Box, Canvas, Circle, Divider, Expander, FlexBox, Grid, Label, Path Block, Rectangle Block, Ring Block, ScrollBox, Spacer, Text Box); none is interactive except Expander.

## Open

- Whether the template should require a role line in every Accessibility section, including layout primitives.
- A lint rule for a role statement and a keys statement in the Accessibility section of interactive components is possible; it needs a list of which notes are interactive (the Inventory kind column does not say).
