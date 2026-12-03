---
title: ADR-0032 Resize handle hit region of 4 px
type: adr
status: accepted
owner: phil
created: 2026-12-03
updated: 2026-12-03
tags: [adr, splitter, dock, target-size]
related: ["[[Splitter]]", "[[Dock]]", "[[Dock Panel]]", "[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0014 Window resize border and splitter alternative]]", "[[Spacing and Density]]"]
depends_on: ["[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0014 Window resize border and splitter alternative]]"]
---

# ADR-0032 Resize handle hit region of 4 px

> [!important] Status
> `accepted`: accepted by bot:Orchestrator under the owner's delegation, 2026-12-03; the owner decided the 4 px region and the dimmed 2 px visible handle himself, knowing that 24 dp was the earlier rule. The owner can overturn it. Amends [[ADR-0002 Desktop density levels and target sizes]] for resize handles and extends [[ADR-0014 Window resize border and splitter alternative]].

## Context

[[Splitter]] and [[Dock]] specify a 24 dp wide handle with a 4 by 48 dp grip, which costs 24 dp of layout between panes (tess-ui had 16). In the configuration application the owner finds that too wide and too prominent: desktop applications use a 4, 6 or 8 px gutter. The 24 dp rule comes from the minimum pointer target of WCAG 2.2 SC 2.5.8 and [[ADR-0002 Desktop density levels and target sizes]] (AC-DCK-2, AC-SPL-1, AC-DEN-7). [[ADR-0014 Window resize border and splitter alternative]] already accepted a 6 dp window resize border below that target, on the argument that an equivalent control exists (the OS keyboard resize and the maximise and restore controls).

## Options

1. A 4 px hit region and gutter with a 2 px visible line that dims at rest; the required keyboard path of ADR-0014 is the equivalent control for SC 2.5.8; the touch hit area stays 48 dp (recommended; the owner's choice)
2. Keep 24 dp and only restyle the grip
3. A 24 dp transparent hit region over a 4 px visible gutter (keeps the target size, but the transparent zone overlaps the panes' own content and scrollbars)

## Decision

Option 1.

- The pointer hit region of a [[Splitter]] handle and of a [[Dock]] zone handle is 4 px (dp at scale 1.0) along the split axis and spans the whole cross axis. It is invisible.
- The visible handle is a line 2 px thick, centred in the hit region, `outline` colour. It is dimmed while the pointer is not over the hit region and the handle has no keyboard focus and is not being dragged; with the pointer over the region, with keyboard focus (plus the focus ring) or while dragging it shows at full strength. The dim value is a design choice of this record, 40 percent opacity at rest #needs-verification-as-design-choice.
- The gutter, the layout space between the two panes that the handle occupies, is 4 px. The 4 by 48 dp grip of the earlier notes is withdrawn.
- Justification for SC 2.5.8: the handle is a user-interface component smaller than 24 by 24 CSS px, so it relies on the exception for an equivalent control. The keyboard path of ADR-0014 (Tab stop, arrow keys, Home and End, Enter to collapse and restore) is that equivalent: every resize the pointer can do, the keyboard can do, with a focus ring far larger than 24 px. This is the same argument ADR-0014 made for the window border; it is an argued exception, not a plain pass, and a reviewer may disagree #needs-verification.
- In a touch context the hit region is 48 dp as before.
- The cursor over the handle follows its orientation: a handle that moves left and right (panes side by side) shows `col_resize`, one that moves up and down (stacked panes, a top or bottom dock zone) shows `row_resize`.

## Consequences

- [[Splitter]] and [[Dock]] change their sizes, states, ACs (AC-SPL-1, AC-SPL-8, AC-SPL-9, AC-SPL-12, AC-DCK-2 and a cursor criterion for the Dock); the keyboard acceptance criteria AC-SPL-15 and AC-DCK-16 become the justification of the size and must pass for the deviation to hold.
- Deviation from the 24 dp minimum target ([[ADR-0002 Desktop density levels and target sizes]], AC-DEN-7) for resize handles only; every other control keeps 24 dp.
- Risk: a 4 px target is hard to hit with a pointer; the cursor change and the keyboard path are the mitigation, and a project can raise the region (6 or 8 px) without breaking the spec's minimum of 4.
- tess-ui changes `HANDLE_SPAN` from 24 to 4, draws the 2 px line and the dimming, and drops the grip.

## Affected notes

- [[Splitter]]
- [[Dock]]
- [[Dock Panel]]
- [[ADR-0002 Desktop density levels and target sizes]]
- [[ADR-0014 Window resize border and splitter alternative]]
