---
title: Selection
type: pattern
status: draft
owner: phil
created: 2026-11-21
updated: 2026-11-21
tags: [pattern, selection, keyboard, list, tree]
related: ["[[40 Patterns]]", "[[Keyboard Navigation]]", "[[Drag and Drop Pattern]]", "[[List]]", "[[List Item]]", "[[Tree]]", "[[Tree Node]]", "[[Checkbox]]", "[[Menu]]", "[[Text Selection]]", "[[Color Roles]]", "[[State Layers]]", "[[Focus Ring]]", "[[Spacing and Density]]", "[[14 Accessibility Basics]]", "[[11 Interaction]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[Gaps and Contradictions]]", "[[ADR-0009 State layer percentages]]", "[[ADR-0013 Focus and pressed state layer 10 percent]]"]
depends_on: ["[[List]]", "[[Tree]]", "[[Focus Ring]]", "[[State Layers]]"]
---

# Selection

> [!info] Summary
> How a set of items (list rows, tree nodes, table rows, grid cells) is chosen: single and multiple selection, range, select all, the anchor, the Shift and Ctrl rules for pointer and keyboard, how a selected item looks, and what a screen reader hears. The MD3 counterpart is the selected state of [list items](https://m3.material.io/components/lists/overview); the multi-select model follows the [WAI-ARIA APG listbox](https://www.w3.org/WAI/ARIA/apg/patterns/listbox/) and [tree view](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/) patterns. Text selection is a separate behavior: [[Text Selection]].

## Problem

Single selection exists in tess-ui `Tree`, the shell `List` and tess-ui `Chip`, `Tabs` and `RadioGroup`; multi-select is absent from `Tree`, `NodeGraph` and `List` ([[Gaps and Contradictions]], "Multi-select: absent from Tree, NodeGraph, List"); the engine has `selected` as an accessibility flag only and `virtual_list` has no key handling. Without a shared model each project would invent its own modifier keys.

## Purpose

One selection model for every collection, so Shift and Ctrl behave the same in a list, a tree, a table and a grid, and a keyboard user can do everything a pointer user can.

## When to use and not

- Use when: the user picks items to act on (delete, move, open, copy) or one item to show.
- Do not use when: the choice is a single value of a form (use a [[Switch]], [[Checkbox]], Radio Button or [[Menu]]); the user edits text ([[Text Selection]]); items only navigate (a navigation rail destination is `current`, not selected).

## Rules

1. Focus and selection are different things. Focus is where the keyboard is (the ring, [[Focus Ring]]); selection is the set of chosen items. Moving focus does not change selection, except in the single-select case of rule 3.
2. Models: single (at most one selected), multiple (any set). The container declares which (`aria-multiselectable`); the item states `selected` or, in a check-style multi list, `checked`, never both ([[14 Accessibility Basics]]).
3. Single select: a click or Enter or Space selects the item and deselects the previous one. Selection does not follow focus by default ([[List]], [[Tree]]); a list that previews on arrow keys (the shell List, a file picker) may let selection follow focus when the preview is cheap, and states it.
4. Anchor: the anchor is the item where a range starts. It is set by a plain click, a Ctrl+click and Space (toggle on). Shift+click and Shift+Arrow never move the anchor; they select the range anchor to target. A selection set from code (the app restoring a saved selection, or an initial selection) sets the anchor to the first selected item in order, so Shift+click then extends from the restored selection instead of discarding it; an empty set leaves no anchor, and Shift+click with no anchor acts as a plain click.
5. Pointer rules:

| Input | Result |
|---|---|
| Click | select only this item; it becomes the anchor |
| Ctrl+click | toggle this item; it becomes the anchor |
| Shift+click | select the range anchor to this item, replacing the selection |
| Ctrl+Shift+click | add the range anchor to this item to the selection |
| Click in empty space of the container | clear the selection (multi); the keyboard way is Ctrl+Space on each item or a "Clear selection" control |
| Press and drag over an unselected item | rubber-band selection only where the container declares it (grids, canvases) |
| Press on an already selected item in a multi selection, then release without moving | select only this item (on release); a press that moves starts [[Drag and Drop Pattern|drag]] with the whole selection |

6. Keyboard rules, vertical list or tree (APG, adapted):

| Keys | Result |
|---|---|
| Up, Down | move focus; selection unchanged (single: see rule 3) |
| Ctrl+Up, Ctrl+Down | move focus only, in every case |
| Space | toggle the focused item (multi); choose it (single) |
| Ctrl+Space | toggle the focused item without changing others |
| Enter | activate the item (open); does not change a multi selection |
| Shift+Up, Shift+Down | move focus and select the range anchor to the focused item, replacing the selection |
| Ctrl+Shift+Up, Ctrl+Shift+Down | move focus and add the range anchor to the focused item |
| Shift+Space | select the range from the anchor to the focused item |
| Shift+Home, Shift+End | select from the anchor to the first, last item (APG Ctrl+Shift+Home, End also works) |
| Home, End | move focus to first, last; selection unchanged |
| Ctrl+A | select all items that exist in the container (multi); in a tree, all visible nodes |

7. Escape never clears a selection ([[11 Interaction]], Escape rule order). Select all and clear are also operable by a control when they matter: a toolbar button or menu item "Select all" and "Clear selection" (APG note 4: separate controls improve accessibility). Ctrl+A in a text field selects the field's text, not the list's.
8. In a tree: range and Ctrl+A act on visible nodes only; selecting a closed branch does not select its hidden children unless the tree says "select with children" and then states so in each node's name ("3 items").
9. In a table or grid: row selection by the row header or the first cell; cell selection only in a grid that declares it; Shift+Arrow extends a rectangular range from the anchor cell; Ctrl+Space selects the column and Shift+Space the row (spreadsheet convention, #needs-verification); header cell press sorts, not selects.
10. Virtualized containers: selection is stored by item id, not by built row; Shift+End on 100000 rows selects the range without building every row; the count is exact.
11. A disabled item is skipped by every key and cannot be selected by a range (the range passes it without selecting it). An unselectable item is different from a disabled one: it takes focus and is reached by every key, but it is never selected, whatever the input: a press on it, Space, a range, Select all and a selection set from code leave it out, and a range passes over it. Use it for a header row, a separator or an item that only opens something (tre: `unselectable_keys` and the `item_selectable` hook, reported by the tess-re bot, not re-checked here; tess-ui and tess-shell use it).
12. Look: a selected item shows the role `secondary_container` fill with `on_secondary_container` content (the tess-ui Tree row), plus a non-color cue: a 3 dp start indicator bar in `primary` at default and compact and 2 dp at dense (design choice, #needs-verification-as-design-choice; the shell uses a 2 px `primary` border, also more than color). The focus ring is separate and drawn over it. An unfocused window or container shows the selection with `surface_container_highest` and `on_surface`. Hover on a selected item adds the 8 percent state layer ([[State Layers]], [[ADR-0009 State layer percentages]], [[ADR-0013 Focus and pressed state layer 10 percent]]).
13. Announcements (polite): a single selection change announces the item name and "selected" (the reader does it from the `selected` flag; no extra announce). Only changes the user makes (a pointer or keyboard input) are announced; a selection set from code (the host or the app restoring a saved selection) is not announced, and the app announces it itself when it matters (WCAG 2.2 SC 4.1.3, [[14 Accessibility Basics]]). A multi change announces the count once, debounced 300 ms: "4 selected"; select all announces "all 120 selected"; clear announces "selection cleared". The count is also in the container's description for a status bar to display.

14. Engine selection model (tre, PR 350, 0.6.12 unreleased; reported by tess-re, not re-checked here). A `virtual_list` takes `selection_mode` (`none` default, `single`, `multiple`), `selection` (keys, the row indices), `selection_anchor` (read only), `select_all_key` (False by default), `select_on_focus` (False by default) and `unselectable_keys`. The `selection_change` event carries `event.selection` (a list of keys), `event.ranges` (half-open pairs), `event.count`, `event.anchor` and `event.selection_source` (`pointer`, `keyboard` or `api`). The field is `selection_source`, never `source`: `Event.source` is a removed name in tre (M100) and reusing it would be a migration trap. A project that wraps the event keeps the name `selection_source`.

15. Conformance corpus. The executable cases of this pattern (click, Ctrl and Shift ranges, Shift+arrow, Ctrl+A, disabled and unselectable rows, announcement, accessibility tree) live in the `tess-behavior` repository as the `list` primitive (`behaviors/list.tdl`, cases in `corpus/`; until a runtime runs a case it sits in `corpus/pending/`). The corpus is derived from AC-SLT-1 to AC-SLT-5, AC-SLT-8, AC-SLT-9, AC-SLT-13 (first half) and AC-SLT-16. If a case and an AC disagree, the AC wins and the case is corrected. One known difference: the corpus announces the plain text "N selected" for every count, where rule 13 gives "all N selected" for select all and "selection cleared" for clear; the corpus checks the 4 selected case of AC-SLT-9 only.

16. Click model of expandable rows (owner decision, 2026-12-03). In a tree, a list of expandable rows and an accordion: a single click selects the row and never toggles it; a double click on an expandable row toggles it open or closed (a second double click closes it); a single click on the chevron always toggles and never selects. The option `Selectable` (the tess-ui name: a Tree parameter and a key on each tree node, default true) makes a row non-selectable: a single click on its label then toggles it and nothing is selected. An accordion header has no such option: it is a label that toggles and never selects, so a single click toggles it. The keyboard is unchanged ([[Tree]]: Enter chooses and toggles, Space chooses, Left and Right open and close). Reason: toggling on every click made it impossible to select a branch without moving the tree; desktop trees and file managers select on a click and open on a double click or on the chevron. Replaces the earlier wording "a press selects the row and toggles it" in [[Tree Node]] and "a press toggles the section" in [[Accordion]].

## Decision table

| Collection | Model | Selection follows focus | Range | Select all | Notes |
|---|---|---|---|---|---|
| Navigation tree (config Structure tree) | single | no | no | no | Enter or press chooses; one action per selected node |
| File list, file dialog | multi | no | yes | yes | Open uses Enter |
| Menu, command list | none | not applicable | no | no | items activate, they are not selected |
| Launcher results | single | yes (preview) | no | no | active descendant or announce fallback ([[14 Accessibility Basics]]) |
| Settings choices (radio) | single, one required | focus moves with selection (APG radio) | no | no | [[Radio Button]] |
| Table of records | multi, row | no | yes | yes | sort on header press |
| Chips, filter chips | multi, toggle | no | no | no | each chip is a toggle |
| Canvas, node graph | multi | not applicable | rubber band | yes | selection by pointer area is a pointer alternative only; keys select by Tab and Space |
| Text | not this pattern | not applicable | not applicable | not applicable | [[Text Selection]] |

## Examples (short snippets only)

```text
Items: A B C D E   anchor B (plain click)
Shift+click D      -> B C D selected, anchor B
Ctrl+click E       -> B C D E selected, anchor E
Shift+click C      -> C D E selected (range E..C replaces)
Ctrl+A             -> A B C D E selected; announce "5 selected"
```

```tdl
Tree { Nodes: <| nodes |>, Selected: <| current |> }   # single select, tess-ui
```

## States

| State | Visual change | Token values |
|---|---|---|
| Unselected | no fill | none |
| Hover | 8 percent state layer | [[State Layers]] |
| Selected | `secondary_container` fill, `on_secondary_container` content, 3 dp start indicator in `primary` | [[Color Roles]] |
| Selected and hover | selected look plus 8 percent layer | [[State Layers]] |
| Focused (keyboard) | ring 3 dp, 2 dp offset, `secondary`; for rows inside a clipped scroll container, an inset ring so it is never cut | [[Focus Ring]] |
| Selected, container unfocused | `surface_container_highest`, `on_surface` | [[Color Roles]] |
| Disabled | 38 percent content, not selectable | [[State Layers]] |
| Drag source | selected look, 38 percent opacity while dragging | [[Drag and Drop Pattern]] |

## Sizing and density

Rows follow the list and tree heights 40, 32, 24 dp and padding 12, 8, 4 dp ([[Spacing and Density]]); the selection indicator bar is inside the row padding and adds no width. The pointer target of a row is its full width and height (at least 24 dp). A check-style multi list adds a [[Checkbox]] at the row start (18 dp box in a 24 dp target).

## Accessibility

- Container role `list`/`listbox`, `tree`, `grid`, `table` with `aria-multiselectable` true for a multi container; item role `option`, `treeitem`, `row` with `aria-selected` (APG: use `aria-selected` for single, `aria-checked` for check-style multi, one convention per app).
- Virtualized: `aria-setsize` and `aria-posinset` on built rows.
- Selection state is carried by the flag, the fill and the indicator bar, not color alone (SC 1.4.1).
- Keyboard alone does everything pointer does: range, toggle, select all, clear (SC 2.1.1).
- Pointer targets at least 24 dp ([[ADR-0002 Desktop density levels and target sizes]]).

## Acceptance criteria

- [ ] AC-SLT-1 (scripted input): on items A to E, click B, Shift+click D, Ctrl+click E, Shift+click C yields selected sets {B}, {B,C,D}, {B,C,D,E}, {C,D,E} in that order with anchors B, B, E, E. Pass: sets and anchors equal.
- [ ] AC-SLT-2 (scripted input): focus B (selected), Shift+Down twice selects {B,C,D}, Shift+Up once selects {B,C}; the anchor stays B. Pass: sets equal, anchor B.
- [ ] AC-SLT-3 (scripted input): Ctrl+Down twice moves focus two rows with selection unchanged; Ctrl+Space toggles the focused row only; Space in a multi list toggles and in a single list chooses. Pass: sets equal at each step.
- [ ] AC-SLT-4 (scripted input): Ctrl+A in a multi list selects all enabled items; in a text field inside the same window it selects only the field text; Escape leaves the selection unchanged ([[11 Interaction]]: Escape never clears a selection). Pass: sets equal.
- [ ] AC-SLT-5 (scripted input): a range across a disabled row selects the enabled rows only; Up, Down, Home, End skip the disabled row. Pass: set excludes the disabled row; focus never lands on it.
- [ ] AC-SLT-6 (scripted input): in a virtualized list of 100000 rows, Shift+End from row 0 selects 100000 items with at most (viewport rows + 20) built rows, and the reported count is 100000. Pass: count and built rows equal.
- [ ] AC-SLT-7 (scripted input): in a tree, Ctrl+A selects visible nodes only; collapsing a branch whose children are selected keeps them selected and reports the count. Pass: count equals visible nodes; hidden selection state unchanged.
- [ ] AC-SLT-8 (AT tree assertion): a multi container has `multiselectable` true and each item has `selected` true or false; a single container has `multiselectable` false and at most one selected item. Pass: flags equal.
- [ ] AC-SLT-9 (AT tree assertion): after Shift+click selecting 4 items, exactly one polite announcement "4 selected" occurs after 300 ms; ten selection changes within 300 ms give one announcement. A selection set from code to 4 items gives no announcement. Pass: announcement count and text equal.
- [ ] AC-SLT-10 (pixel check): a selected row differs from an unselected row by fill `secondary_container` and the indicator bar (grayscale render differs), and the focus ring is visible on top of a selected focused row. Pass: pixel regions present.
- [ ] AC-SLT-11 (token test): selected roles `secondary_container` and `on_secondary_container`; unfocused-container selection `surface_container_highest`; state layer 8 percent on hover; no color literals. Pass: values and roles equal.
- [ ] AC-SLT-12 (contrast script): `on_secondary_container` on `secondary_container` at least 4.5 to 1; the indicator bar against the row at least 3 to 1, in light and dark. Pass: ratios at or above limits.
- [ ] AC-SLT-13 (scripted input): a press on a selected item of a 3 item selection, released without movement, selects only that item; a press that moves 4 dp or more starts a drag carrying all 3. Pass: sets equal.
- [ ] AC-SLT-14 (geometry check): the pointer target of a row is its full width and at least 24 dp high at the three densities; the indicator bar adds no width (row content x unchanged by selection, 0.5 dp). Pass: bounds equal.
- [ ] AC-SLT-15 (scripted input): a `selection_change` event on a virtualized list carries `selection`, `ranges`, `count`, `anchor` and `selection_source`, and the source is `pointer` after a click, `keyboard` after Shift+End and `api` after a programmatic change; no wrapper exposes the field as `source`. Pass: field names and values as stated. Not testable before tre 0.6.12 is released.
- [ ] AC-SLT-16 (scripted input, unselectable rows): in a multi list of items A to E with C unselectable, click B then Shift+click D selects {B, D}; a click on C leaves the selection {B, D}, moves focus to C and reports no `selection_change`; ArrowDown from B lands on C (it is not skipped, unlike a disabled row); Ctrl+A selects {A, B, D, E}; Space on C changes nothing; a selection set from code to {B, C, D} gives {B, D}. Pass: sets equal at each step and focus on C after the click and after the arrow key. Corpus case: `unselectable-row-skipped-by-range` in `tess-behavior` (`corpus/pending/list/`) covers the range and click steps; the arrow, Ctrl+A, Space and set-from-code steps have no case yet.
- [ ] AC-SLT-17 (scripted input, click model of expandable rows): in a tree with a selectable closed branch B (child C): a single click on the label of B selects B, sets the anchor and leaves it closed; a double click on B toggles it (open, then closed on a second double click) and leaves it selected; a single click on the chevron of B toggles it and does not change the selection; with `Selectable` false on B (tess-ui: a Tree parameter and a per-node key, default true) a single click on the label toggles B and nothing is selected, and no `selection_change` is reported; Enter on B still selects and toggles, Space selects without toggling, Left and Right open and close (keyboard unchanged). An accordion header is a label that toggles and never selects: a single click toggles its section once and no `selection_change` is reported. A double click on a leaf changes nothing beyond its selection. Pass: selection, open state and event counts equal after each step.
- [ ] AC-SLT-18 (AT tree assertion, run as an AT-SPI test on a private bus in CI, selection and active row): in a selectable List and in a Tree the selection state (`aria-selected`) and the active row are two different things: moving the active row with the arrow keys changes which row has the focused state in the accessibility tree (AT-SPI `StateChanged(focused)`, the accepted model; the application's focus model keeps focus on the container) and changes the selection only where the pattern says so (select on focus, rule 14); Ctrl+arrow moves the active row without changing the selection. Pass: the focused row, the selected set and the event sequence equal at each step ([[Active Descendant]] AC-ADE-9).

## Status in code

| Project | Path | Status per spec |
|---|---|---|
| tess-ui | `tess-ui:src/tess_ui/views/Tree_View.tdl`, `TreeNode_View.tdl`, `tess-ui:docs/components/trees.md`, `tess-ui:docs/guide/lists.md`, `Chip_View.tdl` | partly meets: single select on `Tree` (`Selected`, row `secondary_container`, selection does not follow focus per the Tree note, AC-SLT-8 for single by reading, AC-SLT-11 partly); no multi-select in Tree, NodeGraph or List (AC-SLT-1 to AC-SLT-7, AC-SLT-9, AC-SLT-13 fail, "Not built: selecting several"); no unfocused-container look (AC-SLT-10 partly); no start indicator bar |
| tess-shell | `tess-shell:src/tess_shell/shipped/List/List_Module.tdl`, `tess-shell:src/tess_shell/shipped/Stylesheets/Default_Stylesheet.tdl` | partly meets: single select, selection follows focus on arrow keys (each move is a choice), Home, End, Page keys, type-ahead, disabled skipped (AC-SLT-5 for single); `:selected` gives raised fill plus 2 px `primary` border (more than color, AC-SLT-10 partly); no multi, no Shift or Ctrl rules (AC-SLT-1 to AC-SLT-4, AC-SLT-6, AC-SLT-9 fail) |
| tre | `tre:docs/reference/node.md` (`selected`), `tre:docs/guide/nodes-and-layout.md` (virtual list) | partly meets (0.6.12 unreleased, PR 350, reported by tess-re): `virtual_list` has keys since 0.6.11 and a selection model (rule 14) with `selection_mode`, `selection`, `selection_anchor`, `select_all_key`, `select_on_focus`, `unselectable_keys` and the `selection_change` event with `selection_source`; in 0.6.11 `selected` is only a flag and the model is framework code |

Request candidates: multi-select in tess-ui `Tree` and `List` (Shift and Ctrl rules as above) and the shell `List`; virtual list keys are [[UXREQ-002 Virtual list keys and scroll to index]]; routed through the Orchestrator.

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| Shift and Ctrl range and toggle rules, anchor, select all | MD3 gives no multi-select model for lists; desktop file managers and APG define one | none; design choice, [[ADR-0006 MD3 baseline with named Expressive adoptions]] for the MD3 baseline |
| Shift+Arrow extends a range from the anchor (APG recommended model toggles the next item) | desktop convention; Shift+Space and Ctrl+Space give the toggle forms | none; design choice |
| Start indicator bar in addition to the `secondary_container` fill | selection must not rest on color alone | none; [[14 Accessibility Basics]] |
| Unfocused container selection color | desktop windows keep a selection while another pane has focus | none |

## Sources

- [WAI-ARIA APG Listbox pattern](https://www.w3.org/WAI/ARIA/apg/patterns/listbox/): focus on receive, Up, Down, Home, End, type-ahead, recommended multi selection model (Space, Shift+Up, Shift+Down, Shift+Space, Ctrl+Shift+Home, Ctrl+Shift+End, Ctrl+A), alternative model (Ctrl+Arrow, Ctrl+Space), `aria-multiselectable`, `aria-selected` versus `aria-checked`, `aria-setsize`, separate Select all controls. Verified 2026-11-21.
- [WAI-ARIA APG Tree View pattern](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/): the same multi selection models for trees. Verified 2026-11-21.
- [WCAG 2.2 SC 1.4.1](https://www.w3.org/TR/WCAG22/#use-of-color), [SC 2.1.1](https://www.w3.org/TR/WCAG22/#keyboard), [SC 4.1.2](https://www.w3.org/TR/WCAG22/#name-role-value).
- MD3 list selected state: `secondary_container` for a selected item as used in tess-ui `Tree`; m3.material.io list pages are unreadable by tools #needs-verification.
- The Ctrl+Space and Shift+Space column and row rule for grids, the indicator bar width and the 300 ms debounce are design choices #needs-verification-as-design-choice.
- Code: `tess-ui:docs/components/trees.md`; `tess-shell:docs/guide/keyboard.md` (List keys); [[List]], [[Tree]]; [[Gaps and Contradictions]].
