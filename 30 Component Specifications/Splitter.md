---
title: Splitter
type: component
status: draft
owner: phil
created: 2026-11-21
updated: 2026-12-03
tags: [component, containment, splitter, keyboard, accessibility]
related: ["[[Dock]]", "[[Dock Panel]]", "[[Panel and Surface]]", "[[Scrollbar and Scroll Container]]", "[[Tree]]", "[[State Layers]]", "[[Focus Ring]]", "[[Colour Roles]]", "[[Spacing and Density]]", "[[10 Layout Overflow and Scrolling]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[Deviations from MD3]]"]
depends_on: ["[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0009 State layer percentages]]", "[[ADR-0013 Focus and pressed state layer 10 percent]]", "[[ADR-0001 MD3 role names are the specification vocabulary]]", "[[ADR-0032 Resize handle hit region of 4 px]]"]
---

# Splitter

> [!info] Summary
> A Splitter divides an area into two panes with a draggable, keyboard-operable handle between them. MD3 has no splitter. This note follows the APG window splitter for roles and keys and [[ADR-0032 Resize handle hit region of 4 px]] for the handle size. Source of truth in code: see Status in code.

## Purpose

A user resizes two adjacent panes (a file tree beside an editor, a list above a detail view) to give one more room, and can fold one away. Resizing works by pointer drag and by keyboard alone.

## When to use and not

- Use when: exactly two panes share one area and the user decides the split (a sidebar, a console under an editor).
- Do not use when: more than two panes (nest splitters); panels the user also rearranges between zones ([[Dock]]); panes whose sizes the layout decides by window size class ([[10 Layout Overflow and Scrolling]]); a fixed divider with no resize (use a divider line, see [[Panel and Surface]]).

## Anatomy

1. First pane (the primary pane).
2. Handle: a focusable, invisible hit region 4 px wide (side by side) or 4 px high (stacked) along the split axis, as long as the splitter on the cross axis ([[ADR-0032 Resize handle hit region of 4 px]]). The gutter between the panes is 4 px, the same as the region.
3. Line: a 2 px line centred in the hit region, role `outline`, dimmed to 40 percent opacity at rest #needs-verification-as-design-choice. There is no grip (the 4 by 48 dp grip is withdrawn by [[ADR-0032 Resize handle hit region of 4 px]]).
4. Second pane.

In this note the terms are "side by side" (panes left and right, handle vertical) and "stacked" (panes top and bottom, handle horizontal). The APG calls the handle of a side-by-side splitter a vertical splitter.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Side by side (`horizontal`) | Default | Handle moves left and right; cursor `col_resize` |
| Stacked (`vertical`) | Console under editor | Handle moves up and down; cursor `row_resize` |
| Collapsible | A pane that can fold away | `Collapsible: true`: Enter toggles collapse; double click on the handle too |
| Fixed | Toggle between two positions | Not built; the APG describes it; omit the arrow keys when built |

## States

| State | Visual change | Token values |
|---|---|---|
| Rest | Line dimmed (40 percent opacity, design choice, [[ADR-0032 Resize handle hit region of 4 px]]) | line `outline` at 40 percent |
| Hover (pointer over the hit region) | Line at full strength; cursor resize; no state layer | line `outline` at 100 percent |
| Focus (keyboard) | Line at full strength plus focus ring | ring 3 dp `secondary`, offset 2 dp ([[Focus Ring]]) |
| Pressed | Line at full strength; no state layer | line `outline` at 100 percent |
| Dragged | Line at full strength; pointer captured | line `outline` at 100 percent |
| Collapsed | First pane at size 0 and out of the focus order and the accessibility tree; line stays | `value` equals the minimum |
| Disabled | Not applicable: a splitter that must not resize is not a splitter; use a divider | not applicable |

## Tokens used

| Part | Role or token |
|---|---|
| Line | `outline`, 2 px (non-text contrast at least 3:1 against both pane backgrounds at full strength, AC-SPL-12) |
| Handle background | transparent |
| State layer | none on the handle: the full-strength line replaces the hover and pressed layers ([[ADR-0032 Resize handle hit region of 4 px]]) |
| Focus ring | `secondary`, 3 dp, offset 2 dp ([[Focus Ring]]) |
| Shape | line has square ends; no radius |
| Spacing | none: the handle is the gap between the panes |

## Sizing and density

The splitter has no density-dependent size: the hit region is the same at every density ([[Spacing and Density]]). It is below the 24 dp minimum target by [[ADR-0032 Resize handle hit region of 4 px]]; the keyboard path (AC-SPL-15) is the WCAG 2.2 SC 2.5.8 equivalent control.

| Measure | default | compact | dense | touch context |
|---|---|---|---|---|
| Handle (hit region) along the split axis | 4 px | 4 px | 4 px | 48 dp |
| Handle along the cross axis | the splitter's full length | same | same | same |
| Visible line | 2 px | 2 px | 2 px | 2 px |
| Gutter between the panes | 4 px | 4 px | 4 px | 4 px |
| Arrow step | 5 percent of the room both panes share | same | same | same |
| Default minimum pane size | 120 dp | 120 dp | 120 dp | 120 dp |

The gutter costs 4 px of layout between the panes. tess-ui has 16 dp today and the new size is not built yet. The 120 dp default minimum equals the `Dock` zone minimum (`MIN_ZONE`) and keeps a pane header and a few characters visible; an author may set 0 on a collapsible pane.

## Dimensions and defaults

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| Handle | min width | - | 4 | 4 | 4 | [[ADR-0032 Resize handle hit region of 4 px]] (hit region along the split axis of a side-by-side splitter; 48 dp in a touch context) | tess-ui: no hook; tess-shell: n/a: element absent in tess-shell; tre: n/a: element absent in tre |
| Handle | min height | - | 4 | 4 | 4 | [[ADR-0032 Resize handle hit region of 4 px]] (hit region of a stacked splitter's handle) | tess-ui: no hook; tess-shell: n/a: element absent in tess-shell; tre: n/a: element absent in tre |
| Handle | height | - | N/A: the handle spans the splitter's whole cross axis, so it has no fixed height | N/A: same as default | N/A: same as default | [[Splitter]] Sizing | tess-ui: n/a: the default is N/A so the element has no such value; tess-shell: n/a: the default is N/A so the element has no such value; tre: n/a: the default is N/A so the element has no such value |
| Handle | padding | - | N/A: the handle is the gap between the panes and holds only the line | N/A: same as default | N/A: same as default | [[Splitter]] Tokens used | tess-ui: n/a: the default is N/A so the element has no such value; tess-shell: n/a: the default is N/A so the element has no such value; tre: n/a: the default is N/A so the element has no such value |
| Handle | margin | - | N/A: the handle sits directly between the panes and has no outer space | N/A: same as default | N/A: same as default | [[Splitter]] Tokens used | tess-ui: n/a: the default is N/A so the element has no such value; tess-shell: n/a: the default is N/A so the element has no such value; tre: n/a: the default is N/A so the element has no such value |
| Handle | gap | - | 4 | 4 | 4 | [[ADR-0032 Resize handle hit region of 4 px]] (the gutter between the panes; design choice: it equals the hit region) | tess-ui: no hook; tess-shell: n/a: element absent in tess-shell; tre: n/a: element absent in tre |
| Handle | border width | - | 0 | 0 | 0 | [[Splitter]] Tokens used (background transparent, no outline) | tess-ui: no hook; tess-shell: n/a: element absent in tess-shell; tre: n/a: element absent in tre |
| Handle | border color | - | N/A: the handle draws no border; the line is a fill | N/A: same as default | N/A: same as default | [[Splitter]] Tokens used | tess-ui: n/a: the default is N/A so the element has no such value; tess-shell: n/a: the default is N/A so the element has no such value; tre: n/a: the default is N/A so the element has no such value |
| Line | border width | - | 2 | 2 | 2 | [[ADR-0032 Resize handle hit region of 4 px]] (the line is a 2 px fill centred in the hit region; design choice) | tess-ui: no hook; tess-shell: n/a: element absent in tess-shell; tre: n/a: element absent in tre |
| Line | border color | `outline` | `outline` at 40 percent at rest, full strength on pointer-over, keyboard focus and drag | `outline`, as in Default | `outline`, as in Default | [[ADR-0032 Resize handle hit region of 4 px]] (the 40 percent rest value is a design choice #needs-verification-as-design-choice), [[Colour Roles]] | tess-ui: no hook; tess-shell: n/a: element absent in tess-shell; tre: n/a: element absent in tre |
| Line | corner radius | `shape.none` | 0 | 0 | 0 | [[Shape]], [[ADR-0032 Resize handle hit region of 4 px]] (a straight 2 px line) | tess-ui: no hook; tess-shell: n/a: element absent in tess-shell; tre: n/a: element absent in tre |
| Pane | min width | - | 120 | 120 | 120 | [[Splitter]] Sizing (default minimum pane size, side by side) | tess-ui: no hook; tess-shell: n/a: element absent in tess-shell; tre: n/a: element absent in tre |
| Pane | min height | - | 120 | 120 | 120 | [[Splitter]] Sizing (stacked) | tess-ui: no hook; tess-shell: n/a: element absent in tess-shell; tre: n/a: element absent in tre |
| Handle | font | - | N/A: the splitter draws no text; its label is accessible only | N/A: same as default | N/A: same as default | [[Splitter]] Defaults | tess-ui: n/a: the default is N/A so the element has no such value; tess-shell: n/a: the default is N/A so the element has no such value; tre: n/a: the default is N/A so the element has no such value |
| Line | icon size | - | N/A: the line is a drawn bar, not an icon glyph | N/A: same as default | N/A: same as default | [[Splitter]] Anatomy | tess-ui: n/a: the default is N/A so the element has no such value; tess-shell: n/a: the default is N/A so the element has no such value; tre: n/a: the default is N/A so the element has no such value |
| Handle | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: no hook; tess-shell: n/a: element absent in tess-shell; tre: n/a: element absent in tre |

## Layout and overflow

- The room both panes share is the splitter's length along the split axis minus the handle. `Position` (0 to 1) is the first pane's share of that room, two-way.
- A pane is never smaller than its minimum (`Min_First`, `Min_Second`, in dp). When the splitter is shorter than `Min_First` + handle + `Min_Second` the splitter's own minimum applies, which the window minimum or the parent pane enforces ([[Window]]); the panes never overlap and never paint outside their bounds (panes clip their children).
- A window resize keeps the proportion (`Position`) and then clamps to the minimums.
- A pane scrolls its own content by the scrollbar rule ([[ADR-0003 Scrollbar rule]]); the handle has no scrollbar.
- The line is centred in the hit region and spans the cross axis; it is clipped by the splitter, not drawn outside it.

## Behaviour

- Pointer: press on the handle captures the pointer; the first pane's edge follows the pointer so that the handle's middle is under it, clamped to the minimums, updating every frame (live resize, no ghost line). The pointer capture continues outside the handle. Release ends it. Hovering shows `col_resize` for a handle that moves left and right (side by side) or `row_resize` for one that moves up and down (stacked). Double click toggles collapse when `Collapsible` (closes the first pane, a second double click reopens it at the previous position).
- Keyboard (WAI-ARIA APG window splitter, verified): the handle is a Tab stop.

| Key | Action |
|---|---|
| Left Arrow, Right Arrow | side by side: move the handle left or right by the step |
| Up Arrow, Down Arrow | stacked: move the handle up or down by the step |
| Enter | if the first pane is not collapsed, collapse it; if it is collapsed, restore the previous position (only when `Collapsible`) |
| Home | move to the position that gives the first pane its smallest allowed size (the minimum; 0 on a collapsible splitter) |
| End | move to the position that gives the first pane its largest allowed size (the second pane at its minimum) |
| F6 | cycle focus through window panes (APG optional; owned by [[Window]], not by the splitter) |

- Assistive technology can increment, decrement and set the value.
- Touch: drag the handle; the hit region is 48 dp in a touch context.
- Per [[ADR-0014 Window resize border and splitter alternative]] a splitter offers three ways to resize: drag, double click to collapse and restore, and a keyboard path (arrow keys, Enter to collapse and restore, Home and End). The keyboard path is required (WCAG 2.2 SC 2.1.1) and, with the double-click collapse, is the single-pointer alternative to dragging (WCAG 2.2 SC 2.5.7). A splitter without the keyboard path fails AC-SPL-15.

## Tooltip and overlay behaviour

The handle shows no tooltip by default; the line and the cursor identify it and the accessible name carries the purpose. A project may add a tooltip on the handle only (never on a pane): [[ADR-0004 Tooltip rule]]. The splitter opens no overlay. While a drag is in progress no tooltip shows (a press removes it).

## Motion

- Dragging and arrow keys move the handle without easing: the position changes in the frame of the input.
- Collapse and restore may animate the first pane's size over `medium2` (300 ms) with `emphasized` easing from [[Motion]] #needs-verification (a design choice; none exists in code, where collapse is instant). With reduced motion on the change is instant.

## Accessibility

- Role: `separator` (a focusable separator is a widget in ARIA 1.1; the APG window splitter uses it). The engine has the role `separator` since 0.5.6, exposed as a splitter that AT-SPI and UIA read as a separator (`tre:docs/reference/node.md`). tess-ui uses the role `slider` instead (see Status in code).
- Name: `Label`, default "Resize panes"; a project gives a name that says what resizes (for example "Resize the sidebar"). If the first pane has a visible label, the label names the handle.
- Value: `value` is the first pane's share (0 to 1), `value_min` 0 (the first pane at its minimum), `value_max` 1 (the first pane at its maximum), `value_step` 0.05; the APG states aria-valuenow, aria-valuemin and aria-valuemax and `aria-controls` referring to the first pane; the engine has no controls relation #needs-verification.
- Keys: as in Behaviour; no key is captured while the handle is not focused.
- Announcements: a change of value is announced as the new value by the AT from the value update; no live region. A collapse announces the new value.
- Contrast: the line at full strength at least 3:1 (WCAG 2.2 SC 1.4.11) against `surface` and the pane backgrounds; focus ring `secondary` at least 3:1. The dimmed rest line is not the only cue: the pane edge and the cursor identify the handle #needs-verification.
- Target size: the desktop hit region is 4 px, below the 24 by 24 dp minimum of WCAG 2.2 SC 2.5.8; the keyboard path (AC-SPL-15, [[ADR-0014 Window resize border and splitter alternative]]) is the equivalent control that justifies it ([[ADR-0032 Resize handle hit region of 4 px]]). 48 dp in a touch context.

## Dark and light

All colours are roles and follow the scheme. The line `outline` is a mid-tone role: its contrast with the pane backgrounds is checked in both schemes (AC-SPL-12).

## Defaults

| Setting | Default |
|---|---|
| Orientation | side by side |
| Position | 0.5 |
| Handle | hit region 4 px, line 2 px, gutter 4 px |
| Minimum pane size | 120 dp |
| Collapsible | false |
| Label | Resize panes |
| Arrow step | 5 percent |

## Acceptance criteria

- [ ] AC-SPL-1 (geometry check): the handle's hit region, read from the engine hit test, is 4 px along the split axis (48 dp in a touch context) and spans the whole splitter on the cross axis; the visible line is 2 px thick, centred in the region within 0.5 dp; the gutter between the panes is 4 px. Pass at default, compact and dense, scale 1.0 and 2.0.
- [ ] AC-SPL-2 (scripted input): Tab focuses the handle; in a side-by-side splitter Right Arrow increases `Position` by 0.05 and Left Arrow decreases it by 0.05, Up and Down do nothing; in a stacked splitter Down and Up do, Left and Right do not. Pass: `Position` after each key equals the expected value to 6 decimals, clamped to the minimums.
- [ ] AC-SPL-3 (scripted input): Home sets the first pane to its minimum size (0 when collapsible), End sets it to the largest allowed size (the second pane at its minimum); the value is `value_min` and `value_max` respectively. Pass: pane sizes in dp equal the minimums.
- [ ] AC-SPL-4 (scripted input): on a `Collapsible` splitter Enter on the focused handle collapses the first pane (size 0), a second Enter restores the position held before the collapse (to 6 decimals), including when `Min_First` is greater than 0. Pass: positions before, after the first and after the second Enter.
- [ ] AC-SPL-5 (scripted input): a double click on the handle of a `Collapsible` splitter toggles collapse as Enter does; two clicks 500 ms apart do not. A non-collapsible splitter ignores Enter and double click. Pass: positions and pane sizes.
- [ ] AC-SPL-6 (geometry check): after dragging, Home, End and a window resize, the first pane is at least `Min_First` and the second at least `Min_Second` (default 120 dp each, 0 for a collapsed pane); panes do not overlap; no pane content paints outside the pane. Pass: pane rectangles in dp, over the three actions.
- [ ] AC-SPL-7 (scripted input): a press on the handle then moves outside the handle (to 300 dp beyond it) keep resizing (pointer captured); the handle's middle is under the pointer, clamped; release ends the drag; a `pointer_cancel` ends it and leaves the position as it was. Pass: `Position` after each of three runs.
- [ ] AC-SPL-8 (pixel check): the line is `outline` at 40 percent opacity when the pointer is not over the hit region, the handle has no keyboard focus and no drag runs; at 100 percent with the pointer over the region, with keyboard focus and while dragging (within 2 channel values of the blend); no hover or pressed state layer is drawn; a keyboard-focused handle draws the 3 dp ring in `secondary` at 2 dp offset; a pointer press draws no ring. Pass in light and dark.
- [ ] AC-SPL-9 (token test): the pointer cursor over the handle follows its orientation: `col_resize` for a handle that moves left and right (side by side), `row_resize` for one that moves up and down (stacked); the line fill is role `outline`; no colour literal in the splitter builder. Pass: property equality and zero literals.
- [ ] AC-SPL-10 (AT tree assertion): the handle node has role `separator` and a name equal to `Label` (default "Resize panes"); `value` equals `Position`, `value_min` 0, `value_max` 1, `value_step` 0.05; `value` updates in the frame of each change. Increment, decrement and set_value actions change `Position` by 0.05, minus 0.05 and to the set value, clamped. Pass: property equality and action results.
- [ ] AC-SPL-11 (scripted input): `Position`, bound to a signal, is written by user moves (drag, keys, AT actions) and not by layout or window resizes; `on_change` hears each user move once and no programmatic set. Pass: write counts over a 5-step run.
- [ ] AC-SPL-12 (contrast script): the full-strength line `outline` against `surface`, `surface_container` and every pane background role used in the project is at least 3:1 in light and dark; focus ring `secondary` against the handle's background is at least 3:1; the dimmed rest line is not the only cue because the pane edge and the cursor identify the handle #needs-verification. Pass: all pairs.
- [ ] AC-SPL-13 (scripted input): while the first pane is collapsed its descendants are not focusable (Tab skips them) and are absent from the accessibility tree; after restore they are again. Pass: Tab order and tree contents.
- [ ] AC-SPL-14 (review): every drag-only function of the splitter has a single-pointer alternative without dragging (collapse by double click, the keyboard path), and every pointer function has a keyboard path; the reviewer records both ([[ADR-0014 Window resize border and splitter alternative]]). Pass: reviewer sign-off.
- [ ] AC-SPL-15 (scripted input): the keyboard path is present and complete on every splitter ([[ADR-0014 Window resize border and splitter alternative]]): the handle is a Tab stop; arrow keys on the split axis, Home and End move it; on a `Collapsible` splitter Enter collapses and restores (as AC-SPL-2 to AC-SPL-4 check). Pass: each of the four key groups changes the position as specified; a splitter where any group has no effect fails.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-ui | `tess-ui:src/tess_ui/widgets/containment.py` (`splitter()`, `HANDLE_SPAN` 16, `HANDLE_SIZE` (4, 48), `SPLIT_STEP` 0.05), `tess-ui:src/tess_ui/spec/lower.py` (`_split`), `tess-ui:src/tess_ui/composed.py` (`_wire_splitters`), `tess-ui:src/tess_ui/spec/builtin_widgets.py` (`Splitter`), `tess-ui:docs/components/splitter.md`, tests `tess-ui:tests/test_splitter.py`, `tess-ui:tests/test_carousel_splitter.py` | Partly meets. Meets: arrow keys by 5 percent on the split axis, Home and End, pointer capture and live drag, resize cursors, a Tab stop, `Min_First` and `Min_Second` in the view version (AC-SPL-2, AC-SPL-3 for the view version, AC-SPL-7, AC-SPL-9), screen-reader increment, decrement and set (as `slider`). Today in code (history): handle 16 dp (`HANDLE_SPAN`) with a 4 by 48 grip (`HANDLE_SIZE`); the new 4 px region, 2 px line, dimming and 4 px gutter of [[ADR-0032 Resize handle hit region of 4 px]] are not built yet, so AC-SPL-1, AC-SPL-8 and AC-SPL-12 fail. Fails AC-SPL-4 and AC-SPL-15: Enter does nothing; collapse is a double click only (APG requires Enter, and [[ADR-0014 Window resize border and splitter alternative]] makes the keyboard path required, so this is a finding). AC-SPL-10 fails: the role is `slider`, not `separator`. AC-SPL-6 and AC-SPL-3 fail in the Python function `splitter()`, which has no minimums, so Home sets the first pane to 0 and End to 1 and a pane can vanish; the default minimum is 0 in the view version too. AC-SPL-4 also fails on a reading of `_wire_splitters`: with `Min_First` greater than 0 the collapse call clamps to the minimum, the position stays above 0, and the second double click collapses again instead of restoring [INFERENCE from code, not run]. AC-SPL-13 (collapsed pane focus) is not run and not found in the tests. Not built: a fixed (two-position) splitter, `aria-controls` |
| tess-ui (dimensions) | `tess-ui:src/tess_ui/widgets/containment.py` | Differences in [[#Dimensions and defaults]]: handle 16 (`HANDLE_SPAN`), spec 4 px region and gutter (not built yet, [[ADR-0032 Resize handle hit region of 4 px]]); default pane minimum 0, spec 120 (AC-SPL-3). The 4 by 48 grip in code is withdrawn from the spec. Not settable from the project layer (no hook): the handle span `HANDLE_SPAN` 16, the grip `HANDLE_SIZE` 4 by 48 and its radius 2, and the pane minimum (none), which `widgets/containment.py` and `spec/lower.py` set inline |
| tess-shell | `tess-shell:src/tess_shell/schema/blocks.py` | Not applicable: no splitter block or module in the shell; panes in shell modules are fixed by their layout |
| tre | `tre:docs/reference/node.md` (`separator` role, `capture_pointer`, cursor), `tre:docs/guide/events-and-input.md` | Primitives exist: pointer capture, cursors, roles `slider` and `separator` (0.5.6), value ranges and the a11y actions. The engine has no splitter node |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| The element exists (MD3 has drag handles in canonical layouts, no splitter) | desktop panes are resized by the user | [[ADR-0001 MD3 role names are the specification vocabulary]] |
| Handle hit region 4 px, visible line 2 px, gutter 4 px (below the 24 dp minimum target) | desktop standard 4 to 8 px gutters; the keyboard path is the equivalent control | [[ADR-0032 Resize handle hit region of 4 px]] |
| Keyboard operation per the APG window splitter (arrows, Enter, Home, End), required not optional | MD3 describes pointer and touch dragging only; the keyboard path is the dragging alternative | [[ADR-0014 Window resize border and splitter alternative]] |

## Sources

- WAI-ARIA Authoring Practices window splitter pattern (verified 2026-11-21: role `separator`, aria-valuenow, aria-valuemin, aria-valuemax, aria-controls on the primary pane, label by aria-labelledby or aria-label; keys Left, Right, Up, Down, Enter to collapse and restore, optional Home, End, F6): https://www.w3.org/WAI/ARIA/apg/patterns/windowsplitter/
- Compose Material 3 `DragHandleSizes` (size, pressedSize, draggedSize exist; the dp values were not readable from the fetched page; the 4 by 48 grip derived from it is withdrawn by ADR-0032): https://developer.android.com/reference/kotlin/androidx/compose/material3/DragHandleSizes
- WCAG 2.2 SC 2.5.7 Dragging Movements (verified): https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html
- WCAG 2.2 SC 2.5.8 Target Size (Minimum): https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- State layer values: https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-sys-state.scss
- Engine roles and capture: `tre:docs/reference/node.md`, `tre:docs/guide/accessibility.md`, `tre:docs/guide/events-and-input.md`.
- tess-ui: `tess-ui:docs/components/splitter.md`.
- Not verified: the 120 dp default minimum is a Tesserae choice; the 40 percent rest opacity of the line is a design choice #needs-verification-as-design-choice; the collapse animation is a design choice #needs-verification.
