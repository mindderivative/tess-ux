---
title: ADR-0028 Tree rows are flat in the accessibility tree
type: adr
status: accepted
owner: phil
created: 2026-11-22
updated: 2026-12-09
tags: [adr]
related: ["[[Tree]]", "[[Tree Node]]", "[[Selection]]", "[[List]]", "[[14 Accessibility Basics]]"]
depends_on: []
---

# ADR-0028 Tree rows are flat in the accessibility tree

> [!important] Status
> `accepted`: accepted by bot:Orchestrator under the owner's delegation, 2026-11-22, so that tess-ui's flat Tree can merge. Acceptance condition, replaced 2026-12-08 (owner rule: only what needs a human is checked by the owner; what prints to AT-SPI is checked by the machine): an automated AT-SPI conformance test for the flat Tree passes in CI in a private session (the pattern is tess-shell's announce test over a private bus). It checks that each Tree row exposes role `treeitem`, its accessible name, level, position in the set and set size among its siblings, the expanded or collapsed state of branches and the change events when a branch opens or closes; that a selectable List exposes the selection state and the active descendant; that focus stays where it was; and that exactly the announcements the specification lists are made. Until tess-ui reports that test green, two claims stay UNVERIFIED: that a flat tree reads as well as a nested one, and that tre exposes level, set size and position in set. They come from the WAI-ARIA text, the APG tree pattern and the tre notes. The earlier condition, an Orca run by the owner on one flat tree, is dropped. If the test shows a loss, this ADR is reopened.
>
> Known platform gap (reported by bot:Orchestrator 2026-12-09 from tess-ui PR 492, which read AccessKit's source; not read by me): on the Unix adapter today the accessibility tree has NO level and NO set size on tree rows, and NO expanded or collapsed state or change signal. What exists on the wire is the role, the selected and focused states, the order of `StateChanged`, the position in the set and multiselectable. So this ADR's claim that level, set size and expanded state reach a screen reader is NOT met by the engine today and stays UNVERIFIED, and AC-TRE-10 and AC-TRE-20 do not pass for those three properties until the engine exposes them or the platform-accurate model is agreed (tess-re answers whether AccessKit can expose them; tess-ui's tests mark them as strict expected failures and tess-re's engine test owns the wire properties). Do not read "accepted" as "proven".

## Context

[[Tree]] (AC-TRE-10) puts the children of each open branch inside an element of role `group`. tess-ui's multi-selection on the Tree needs one container of visible rows: the engine's container selection ranges over the direct children of one container, and a nested tree would need the engine to select across descendants in tree order.

## Options

1. Flat accessibility tree: the visible rows are direct children of the tree, each with `aria-level`, `aria-setsize` and `aria-posinset`; no `group` wrapper (chosen)
2. Nested tree with `group` wrappers, and the engine selects across descendants in tree order

## Decision

- The visible rows of a tree are direct children of the node with role `tree`. The children of an open branch follow it in tree order; the children of a closed branch are not in the tree.
- Every row has role `treeitem`, `aria-level` (1 for roots, plus 1 per depth), `aria-setsize` and `aria-posinset` (the number of siblings under the same parent and the position among them, not the count of all visible rows), `aria-expanded` on branches only, and `aria-selected` on selectable rows.
- No `group` wrapper is required. The APG tree pattern allows this flat form when each treeitem carries level, set size and position in set.

## Consequences

- [[Tree]]: anatomy item 2, the accessibility section, AC-TRE-10 and AC-TRE-12 change, and a deviation row records the choice. [[Tree Node]] changes: `aria-setsize` and `aria-posinset` always, and AC-TRN-14.
- What a screen-reader user loses (inference, not tested): the structural link to the parent (a reader cannot jump to the parent by structure; the Left key still does, AC-TRE-05) and a possible "group" cue on entering a branch. What is kept: level, set size and position are announced from the row attributes.
- Evidence of the structure (levels, positions, states, events, selection) comes from the automated test, not from a person; how the flat tree sounds in a real screen reader is not claimed and is not asked of the owner.
- Focus model (decision of bot:Orchestrator, 2026-12-09, on tess-re's finding that AccessKit has no `ActiveDescendantChanged`): when the tree keeps the keyboard on its container, the application's focus model keeps focus on the container and fires no `focus` or `unfocus` event; the accessibility tree reports the focused state on the active row, and on Linux a screen reader sees AT-SPI `StateChanged(focused)` move to the row. "Focus stays on the container" in this note and in [[Tree]], [[List]] and [[Selection]] is a statement about the application's model; the AT-SPI event is `StateChanged(focused)` on the row ([[Active Descendant]]). The automated test above asserts this model.
- Risk, now a known platform gap: tre must expose level, set size and expanded state, and AccessKit on the Unix adapter does not carry them today (see the Status note); position in the set is carried. The tre adoption note records `level` and no set size or position in set (TRE-009); the later tre release reported to add them is not re-checked, and the tess-ui reading above is the newer evidence.
- [[Selection]] rule 8 and AC-SLT-7 (range and Select all over visible nodes) need no change; the flat container is the natural form for them.

## Affected notes

- [[Tree]]
- [[Tree Node]]
