---
title: List
type: component
status: draft
owner: phil
created: 2026-11-21
updated: 2026-12-09
tags: [component, list, keyboard, virtualization]
related: ["[[List Item]]", "[[Tree]]", "[[Scrollbar and Scroll Container]]", "[[Menu]]", "[[Spacing and Density]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0003 Scrollbar rule]]", "[[Deviations from MD3]]"]
depends_on: ["[[List Item]]", "[[Scrollbar and Scroll Container]]"]
---

# List

> [!info] Summary
> A column of [[List Item]] rows that scrolls, with one Tab stop, arrow-key navigation and optional single or multiple selection. Counterpart: Material Design 3 lists (https://m3.material.io/components/lists/overview); keyboard behavior from the WAI-ARIA listbox pattern. Source of truth in code: the last section.

## Purpose

Let the user scan, choose and act on a set of like items, with the keyboard first and with long sets handled by virtualization.

## When to use and not

- Use when: the set is flat, or has section headers only.
- Do not use when: the set is hierarchical ([[Tree]]); the choice is a command set ([[Menu]]); rows hold editable form controls ([[Form Row]]).

## Anatomy

1. List container: clips, scrolls, carries the role and name.
2. Section header (optional): sticky label row.
3. [[List Item]] rows.
4. Dividers (optional).
5. Empty-state slot.
6. Scrollbar ([[Scrollbar and Scroll Container]]).

## Variants

| Variant | Use | Differences |
|---|---|---|
| Plain | display, role `list` | rows activate but are not chosen |
| Single select | pick one, role `listbox` | one `aria-selected` row |
| Multi select | pick several, role `listbox` with `aria-multiselectable` | Space toggles, Shift range keys |
| Virtualized | more than about 200 rows | only visible rows are built |
| Grouped | sections with sticky headers | a header sticks at the top while its rows scroll |

## States

| State | Visual change | Token values |
|---|---|---|
| Rest | rows at rest | [[List Item]] |
| Focus within | the focused row shows the ring | [[Focus Ring]] |
| Empty | empty-state slot (default text "No items", `body_medium`, `on_surface_variant`, centered) | none |
| Disabled | all rows disabled | 0.38 |
| Loading | planned (progress indicator row) | not specified |

## Tokens used

Row tokens are defined once in [[List Item]]; scrollbar tokens in [[Scrollbar and Scroll Container]]; roles in [[Color Roles]].

## Sizing and density

Density comes from the container or project ([[ADR-0002 Desktop density levels and target sizes]]); all rows of a list share it. Width 100 percent of the parent (the shell List defaults to 240 by 200 dp when no size is given). Height is set by the parent; a list taller than its parent is wrapped in a scroll container. A sticky section header has the single-line row height of the density and role `title_small` text (`title_dense` 13/18 at dense) in `on_surface_variant`.

## Dimensions and defaults

The list container sets no row size: rows carry the density values of [[List Item]]. The container values below describe the box around the rows, the sticky section header and the empty state. The container values are Tesserae choices #needs-verification-as-design-choice (proposed ADR: list container defaults).

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| container | height | - | N/A: the parent sets the height; a list taller than its parent scrolls (the shell List defaults to 200) | N/A: same as default | N/A: same as default | [[List#Sizing and density]] | tess-ui: yes (style height); tess-shell: yes (Height); tre: yes (height) |
| container | min width | - | N/A: the list is 100 percent of the parent width and has no minimum of its own (the shell List defaults to 240) | N/A: same as default | N/A: same as default | [[List#Sizing and density]] | tess-ui: yes (style min_width); tess-shell: yes (Min_Width); tre: yes (min_width) |
| section header | height | `density.row_height` | 40 | 32 | 24 | [[Spacing and Density]] | tess-ui: yes (style height); tess-shell: yes (Height); tre: yes (height) |
| section header | min height | `target.min` | 24 | 24 | 24 | [[Spacing and Density]] | tess-ui: yes (style min_height); tess-shell: yes (Min_Height); tre: yes (min_height) |
| container | padding | `space.0` | 0 0 0 0 | 0 0 0 0 | 0 0 0 0 | design choice, proposed ADR (list container defaults); rows carry their own padding ([[List Item]]) | tess-ui: yes (style padding); tess-shell: yes (Padding); tre: yes (padding) |
| section header | padding | `density.row_padding_x` | 0 12 0 12 | 0 8 0 8 | 0 4 0 4 | [[Spacing and Density]] (same as a row) | tess-ui: yes (style padding); tess-shell: yes (Padding); tre: yes (padding) |
| container | margin | - | N/A: the parent sets the outer space | N/A: same as default | N/A: same as default | [[List#Sizing and density]] | tess-ui: yes (style margin); tess-shell: yes (Margin); tre: yes (margin) |
| rows | gap | `space.0` | 0 | 0 | 0 | design choice, proposed ADR (list container defaults); rows touch, a divider takes its own 1 dp ([[List Item]]) | tess-ui: yes (style gap); tess-shell: yes (Spacing); tre: yes (gap) |
| container | border width | - | 0 | 0 | 0 | design choice, proposed ADR (list container defaults); [[List#Layout and overflow]] (the list draws no border) | tess-ui: yes (style border_width); tess-shell: yes (Border_Width); tre: yes (border_width) |
| container | border color | - | N/A: the list draws no border; the surrounding panel or card owns it | N/A: same as default | N/A: same as default | [[List#Layout and overflow]] | tess-ui: yes (style border_color); tess-shell: yes (Border_Color); tre: yes (border_color) |
| divider | border width | `md.comp.divider.thickness` | 1 | 1 | 1 | MD3 [divider tokens](https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-comp-divider.scss) | tess-ui: yes (style border_width); tess-shell: yes (Border_Width); tre: yes (border_width) |
| divider | border color | `outline_variant` | `outline_variant` | `outline_variant` | `outline_variant` | [[List Item#Layout and overflow]] | tess-ui: yes (style border_color); tess-shell: yes (Border_Color); tre: yes (border_color) |
| container | corner radius | `shape.none` | 0 | 0 | 0 | [[Shape]] (the container clips rows to its rectangle) | tess-ui: yes (style corner_radius); tess-shell: yes (Corner_Radius); tre: yes (corner_radius) |
| section header | font | `title_small` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]]; compact and dense: [[ADR-0029 Desktop density and type scale]] | tess-ui: via type role in the theme; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: yes (font_size, font_weight, line_height) |
| empty-state text | font | `body_medium` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]]; compact and dense: [[ADR-0029 Desktop density and type scale]] | tess-ui: via type role in the theme; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: yes (font_size, font_weight, line_height) |
| container | icon size | - | N/A: the list draws no icon of its own; leading and trailing icons belong to [[List Item]] | N/A: same as default | N/A: same as default | [[Iconography]] | tess-ui: via widget icon size; tess-shell: yes (Width, Height of the SVG block); tre: yes (width, height of the svg node) |
| container | elevation | `elevation.level_0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: yes (style elevation); tess-shell: yes (Elevation percentage); tre: yes (shadows) |

## Layout and overflow

- Vertical scrolling for rows. Rows truncate their text, so a list does not scroll horizontally; if a trailing control makes the row wider than the list, the list shows a horizontal bar ([[ADR-0003 Scrollbar rule]], F6).
- The container reserves the scrollbar gutter on the end edge when it overflows ([[Scrollbar and Scroll Container]]).
- Empty state: when the row count is 0 the container shows the empty-state slot (a hook: the app supplies text and an optional icon; a loading state is separate).

## Behavior

- Pointer: a single click selects a selectable row; a double click activates it (a row of a list that is not selectable activates on a single click); wheel scrolls; hover per row ([[Selection]] rule 16).
- Focus: one Tab stop for the whole list (roving). On focus: the selected row if any, otherwise the first row. For a single-select list selection does not follow focus unless the app sets it so; the shell List chooses on arrow keys (a choice per project, stated by the app).
- Keyboard (WAI-ARIA listbox, https://www.w3.org/WAI/ARIA/apg/patterns/listbox/):

| Key | Action |
|---|---|
| Down, Up | focus the next, previous enabled row |
| Home, End | focus the first, last enabled row (recommended for lists of more than 5 rows) |
| Page Down, Page Up | focus the row one viewport (minus 10 percent) away |
| Enter | activate the focused row |
| Space | choose the focused row (single), toggle it (multiple) |
| Printable characters | focus the next row whose text starts with the typed text; the buffer resets after 1 s |
| Shift plus Up, Down, Space | multiple select only: extend the selection, toggle |

- A disabled row is passed over by every key.
- Virtualized: the keys act on the data (row index), not on built rows. Home and End scroll to the first and last row and focus it; the focused row is always built and scrolled into view by the least distance. Rows expose `aria-setsize` and `aria-posinset`. The thumb is draggable ([[Scrollbar and Scroll Container]]).
- Touch: drag scrolls with fling; swipe actions are not applicable on desktop.
- Reorder by drag is planned; Alt plus Up and Alt plus Down will move the focused row; not specified further.

## Tooltip and overlay behavior

Rows carry no tooltip; truncated text carries one on the text ([[List Item]]). A context menu opens at the focused row from the Menu key or Shift plus F10 ([[Menu]]).

## Motion

None for rows. Scrolling by keys jumps. Reduced motion changes nothing.

## Accessibility

- Role `list` (plain) or `listbox` (selectable) with an accessible name from the visible label or heading; the rows are `listitem` or `option`.
- A virtualized list sets `aria-setsize` and `aria-posinset` on built rows.
- Group headers: rows are inside an element with role `group` named by the header (APG listbox).
- An empty list announces its empty text once when it becomes empty.

## Dark and light

Roles only ([[Theme Following the System]]).

## Defaults

Plain list, vertical scroll, no dividers, `default` density unless the project sets a level, empty text "No items".

## Acceptance criteria

- [ ] AC-LST-01: AT tree assertion. The container has role `list` or `listbox` and an accessible name; a selectable list has rows with role `option` and `aria-selected`; a multi select list has `aria-multiselectable` true.
- [ ] AC-LST-02: Scripted input. The list is one Tab stop; Tab focuses the selected row (or the first); Tab again leaves.
- [ ] AC-LST-03: Scripted input. Down, Up, Home, End move focus by one row or to the ends of 20 rows and never past them; Page Down moves by (viewport minus 10 percent) / row height rows, rounded down.
- [ ] AC-LST-04: Scripted input. Typing "ba" within 1 s focuses the next row whose text starts with "ba"; after 1 s idle the buffer is empty.
- [ ] AC-LST-05: Scripted input. Enter activates the focused row; Space chooses it; in a multi select list Space toggles and Shift plus Down extends the selection.
- [ ] AC-LST-06: Scripted input. A disabled row is skipped by arrows, Home, End and typeahead.
- [ ] AC-LST-07: Scripted input on a virtualized list of 100000 rows. End focuses row 99999 and scrolls it into view; Home focuses row 0; the focused row stays inside the viewport after every key; at most (viewport rows + 20) rows exist; built rows have `aria-setsize` 100000 and `aria-posinset`.
- [ ] AC-LST-08: Geometry check (F6). A list whose rows are wider than the list shows a horizontal bar; a list whose rows exceed the viewport shows a vertical bar; neither shows when content fits.
- [ ] AC-LST-09: Pixel check. A list with 0 rows shows the empty-state text centered and no rows; the list role and name remain.
- [ ] AC-LST-10: Geometry check. Sticky section header stays at the top of the viewport while its rows scroll, and is replaced by the next header when that reaches the top.
- [ ] AC-LST-11: Scripted input. Shift plus F10 and the Menu key on a focused row emit the context-menu request for that row (applies when a context menu exists).
- [ ] AC-LST-12: Scripted input. A single click on a row of a selectable list selects it and a double click activates it (the row's primary action) without changing the selection; a click on a row of a list that is not selectable activates it at once and selects nothing; Enter and Space are unchanged. Pass: selection and activation counts after each click ([[Selection]] rule 16).
- [ ] AC-LST-13: AT tree assertion, run as an AT-SPI test on a private bus in CI. In a selectable list whose container keeps the keyboard, moving the active row from row 1 to row 2 reports `StateChanged(focused)` off row 1 and on row 2 (the accessibility tree's view of the active descendant; the application's focus model keeps focus on the container and fires no `focus` or `unfocus` event), `aria-selected` follows the selection and not the active row, and no `ActiveDescendantChanged` is expected ([[Active Descendant]] AC-ADE-9). Pass: event sequence and selection states equal.

## Status in code

| Project | Path | Status per spec |
|---|---|---|
| tess-ui | `tess-ui:src/tess_ui/views/ListItem_View.tdl`, `tess-ui:docs/components/lists.md`, `VirtualList` node, `tess-ui:src/tess_ui/composed.py` (the Active row and `scroll_to_index`), `tess-ui:src/tess_ui/scrolling.py`, tests `tess-ui:tests/test_virtual_list.py` (read at `github/main`, not run; PR 497) | partly meets. There is no `List` view: a list is a container of `ListItem` rows (or a `For`, or a `VirtualList`). A plain list has no roving focus group, no type-ahead, no Home, End (fails AC-LST-02, 04, 05, 06 there); sticky headers exist (`Sticky: 0`); no empty-state slot (AC-LST-09 fails). A `VirtualList` with `Active` bound has a current row by data index: Up, Down, Page Up, Page Down, Home and End move it and keep it in view, Page is a viewport less a tenth in rows rounded down, the keys stop at the ends, End and Home reach rows 9999 and 0 of 10000 with at most 25 rows built, `active_descendant` names the row while it is built, and `scroll_to_index('list', n, 'start' or 'center' or 'end' or 'nearest')` scrolls and builds a row (AC-LST-03 and AC-LST-07 in part, asserted at 10000 rows, not 100000). Not built per `docs/components/lists.md`: skipping disabled rows (AC-LST-06), type-ahead (AC-LST-04), Enter and Space on the current row (AC-LST-05). No `aria-setsize` or `aria-posinset` on built rows, and no container role `list` or `listbox`, was found in the code read (AC-LST-01, AC-LST-07 fail on that part) #needs-verification |
| tess-shell | `tess-shell:src/tess_shell/shipped/List/List_Module.tdl` | partly meets. One Tab stop; Up, Down, Page Up, Page Down, Home, End, Enter and Space choose when none is chosen, type-ahead with a 1 s end of search, disabled rows skipped, each move is a choice that scrolls the row into view (meets AC-LST-02, 03 in part, 04, 06; the Page distance is not 90 percent of the viewport: not verified); single select only, no multi select (AC-LST-05 partly); role LIST with LISTITEM rows (not listbox and option); no scrollbar (AC-LST-08 fails); no empty state; 240 by 200 default size |
| tre | `tre:crates/engine-core/src/tree/scroll.rs`, `dispatch.rs`, `tre:docs/guide/nodes-and-layout.md` (Virtual lists) | partly meets. `virtual_list` builds only visible rows (`materialize`, `item_extent`, `size_hint`) and has a draggable vertical thumb; no key handling, `scroll_into_view` skips it (fails AC-LST-07 without app code) |

Evidence: F6 in [[Owner Feedback 2026-11-20]] and the shell Launcher list. The engine gap (no key handling in `virtual_list`) is a request candidate for the Orchestrator.

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| Compact and dense text follow the desktop type scale (body_medium 14/20, body_dense 13/18; title_dense for labels) | Desktop density: text must match 32 and 28 dp controls | [[ADR-0029 Desktop density and type scale]] |
| Keyboard model from the WAI-ARIA listbox pattern; MD3 defines no list keyboard behavior | desktop, keyboard first | [[ADR-0010 Document structure of the specifications]] |
| Densities per [[List Item]] | desktop | [[ADR-0002 Desktop density levels and target sizes]] |
| Scrollbar visible, no auto-hide | desktop | [[ADR-0003 Scrollbar rule]] |

## Sources

- MD3 lists: https://m3.material.io/components/lists/overview (page not rendered by the reader; values taken from Material Web tokens, see [[List Item]]). #needs-verification (m3.material.io text on selection, dividers and grouping).
- WAI-ARIA Authoring Practices, Listbox pattern, keyboard interaction and roles: https://www.w3.org/WAI/ARIA/apg/patterns/listbox/ (read 2026-11-21).
- Code: `tess-shell:src/tess_shell/shipped/List/List_Module.tdl`, `tess-ui:docs/components/lists.md`, `tre:docs/guide/nodes-and-layout.md` (Virtual lists, Keyboard scrolling).
