---
title: Data Table
type: component
status: draft
owner: phil
created: 2026-12-07
updated: 2026-12-08
tags: [component, table, data, keyboard, selection, virtualization]
related: ["[[List]]", "[[Tree]]", "[[Grid]]", "[[File Dialog]]", "[[Checkbox]]", "[[Scrollbar and Scroll Container]]", "[[Tooltip]]", "[[Divider]]", "[[Progress Indicator]]", "[[Splitter]]", "[[Selection]]", "[[Empty States]]", "[[Loading States]]", "[[Keyboard Navigation]]", "[[Accessibility Tree]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[Iconography]]", "[[State Layers]]", "[[Focus Ring]]", "[[10 Layout Overflow and Scrolling]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0003 Scrollbar rule]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0029 Desktop density and type scale]]", "[[ADR-0032 Resize handle hit region of 4 px]]", "[[UXREQ-002 Virtual list keys and scroll to index]]", "[[UXREQ-003 Accessibility set size, position, mixed, orientation and modal]]", "[[UXREQ-004 Accessibility roles]]"]
depends_on: ["[[Scrollbar and Scroll Container]]", "[[Checkbox]]", "[[Selection]]", "[[Spacing and Density]]", "[[ADR-0032 Resize handle hit region of 4 px]]"]
---

# Data Table

> [!info] Summary
> Records as rows and fields as columns under a header row: sortable and resizable columns, optional row selection, a sticky header, virtual rows for long data and grid keyboard navigation. Material Design 3 has no data table (the old Material 2 data table is gone from the current guidance, #needs-verification: m3.material.io is not readable by tools); the model is the WAI-ARIA [grid pattern](https://www.w3.org/WAI/ARIA/apg/patterns/grid/) and the [sortable table example](https://www.w3.org/WAI/ARIA/apg/patterns/table/examples/sortable-table/). Status in code: see the section near the end.

## Purpose

Let the user scan many records at once, compare a field across them, order them by any column and act on one or several, with the keyboard first.

## When to use and not

- Use when: items have several fields of the same kind (name, size, date, status) and the user sorts, compares or selects them.
- Do not use when: one field per item ([[List]]); the items are hierarchical ([[Tree]]); the cells are a layout of controls, such as label and field pairs ([[Grid]] is the layout grid of the engine and aligns children; it has no header, sort or selection and is not a data grid; [[Form Row]] for settings); the data is a spreadsheet with editable cells.
- Not specified here: editable cells, column reorder, column hide, frozen columns, multi-column sort, grouping, row expansion, cell range selection, a context menu, items per page (use [[Pagination]] only for paged sources).

## Anatomy

1. Table container: role `grid`, named by `Label` ("Files", "Tasks"), one Tab stop, holds the header row and the body.
2. Header row: one header cell per column, sticky at the top; same height as a body row.
3. Header cell: title (one line, ellipsis), sort indicator (`arrow_upward` or `arrow_downward`, only on the sorted column and as a preview on hover or focus), resize handle on the end edge.
4. Checkbox column (multiple selection): a header cell with a select-all [[Checkbox]] and a checkbox in each row.
5. Body: rows in order, each a row of cells; a 1 dp divider under each row.
6. Cell: text (start aligned, or end aligned with `Align: END` for numbers), optionally a 24 dp icon before the text. Cell content is not interactive.
7. Resize handle: a 4 px hit region on the end edge of a header cell ([[ADR-0032 Resize handle hit region of 4 px]]) with a 2 px visible line.
8. Scroll container (vertical and horizontal bars, [[Scrollbar and Scroll Container]]) and a slot in the body region for the empty and loading states ([[Empty States]], [[Loading States]]).

Keys (tess-ui, TDL style). Table: `Label`, `Columns`, `Rows`, `Row_Key`, `Sort_Column`, `Sort_Direction` (`NONE`, `ASCENDING`, `DESCENDING`), `Selection_Mode` (`NONE`, `SINGLE`, `MULTIPLE`), `Selected`, `Virtual`, `Density`, `Empty_Text`, `Loading`. Column: `Key`, `Title`, `Width`, `Min_Width`, `Align` (`START`, `END`), `Sortable`, `Resizable`. Events: `On_Sort`, `On_Selection_Change`, `On_Activate`, `On_Column_Resize`. Sorting is data work: the table holds the sort state, draws the indicator and raises `On_Sort`; the app (or its model) supplies the rows in the new order.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Plain (default) | read and sort | `Selection_Mode` `NONE`; no checkbox column |
| Single select | choose one record | `SINGLE`; no checkbox column; a click chooses the row |
| Multiple select | act on a set | `MULTIPLE`; a checkbox column at the start; the Shift and Ctrl rules of [[Selection]] |
| Virtual | thousands of rows | `Virtual: true`; only the viewport rows plus 10 rows of overscan on each side exist; rows are fixed height |

## States

State layers use role `on_surface` at the percentages of [[State Layers]]: hover 8, focus 10, pressed 10 percent; disabled content 38 percent.

| State | Visual change | Token values |
|---|---|---|
| Header rest | fill `surface_container`, title `on_surface_variant`, divider under the header and a 1 dp divider between header cells, both `outline_variant` | [[Color Roles]] |
| Header sorted | title `on_surface`, indicator `on_surface` (ascending: `arrow_upward`, descending: `arrow_downward`); the indicator is the non-color cue | [[Color Roles]], [[Iconography]] |
| Header sortable, hover or focus, unsorted | preview of the ascending indicator in `on_surface_variant`; state layer | [[State Layers]] |
| Row rest | fill `surface`, text `on_surface`, divider `outline_variant` | [[Color Roles]] |
| Row hover, pressed | state layer over the whole row | 8, 10 percent |
| Cell focus (keyboard) | focus ring drawn inset inside the cell so a clipping container does not cut it, plus a 10 percent layer on the cell | [[Focus Ring]] (inset ring #needs-verification) |
| Row selected | fill `secondary_container`, text `on_secondary_container`, a start indicator bar in `primary` 3 dp at default and compact, 2 dp at dense | [[Selection]] rule 12 |
| Row selected, table not focused | fill `surface_container_highest`, text `on_surface` | [[Selection]] |
| Resize handle | invisible hit region; the 2 px line in `outline` at 40 percent at rest on a divider position, full strength on hover of the region, on keyboard focus of the header cell resize, and while dragging | [[ADR-0032 Resize handle hit region of 4 px]] |
| Disabled table | all content 38 percent, no focus stop | [[State Layers]] |
| Empty | the empty text in `on_surface_variant`, header stays | [[Empty States]] |
| Loading | header stays, `busy` set, indicator after 200 ms | [[Loading States]] |

## Tokens used

[[Color Roles]] as in States. [[Typography]]: body cells `density.font_body` (`body_large` 16/24, `body_medium` 14/20, `body_dense` 13/18); header titles `label_large` at default, `title_small` at compact, `title_dense` at dense ([[ADR-0029 Desktop density and type scale]]). [[Shape]]: rectangular, `shape.none`. [[Elevation]]: level 0 (the sticky header is separated by its divider, not a shadow). [[Motion]]: layer fade `short3`. [[Spacing and Density]].

## Sizing and density

| Level | Header and row height | Cell padding start and end | Checkbox column width | Min column width | Sort indicator | Cell icon |
|---|---|---|---|---|---|---|
| default | 40 dp | 12 dp | 48 dp | 64 dp | 18 dp | 24 dp |
| compact | 32 dp | 8 dp | 40 dp | 56 dp | 16 dp | 20 dp |
| dense | 24 dp | 4 dp | 32 dp | 48 dp | 16 dp | 20 dp |

- Rows and header share the height of `density.row_height`. Row height is fixed (one line, no wrapping), also in a virtual table.
- The press target of a header cell and of a row is its full width and height, at least 24 dp at every level ([[ADR-0002 Desktop density levels and target sizes]]). The checkbox hit area is the whole checkbox cell. The resize handle is the one target below 24 dp: a 4 px region justified by the keyboard path (Ctrl plus Left and Right) as in [[ADR-0032 Resize handle hit region of 4 px]]; in a touch context the region is 48 dp and rows 48 dp.
- Default column width is 160 dp (`Width`); the table never makes a column narrower than its minimum.

## Dimensions and defaults

Row, header and padding values come from `density.*` tokens; the minimum column widths, indicator sizes and checkbox column widths are Tesserae choices #needs-verification-as-design-choice (proposed ADR: data table geometry). The handle follows ADR-0032.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| table | height | - | N/A: the parent sets the height; the body fills what the header leaves and scrolls | N/A: same as the default level | N/A: same as the default level | [[Data Table#Layout and overflow]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| table | padding | `space.0` | 0 0 0 0 | 0 0 0 0 | 0 0 0 0 | [[Spacing and Density]] (the header and rows touch the container edge) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| table | margin | - | N/A: the parent places the table | N/A: same as the default level | N/A: same as the default level | [[Spacing and Density]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (margin) |
| table | gap | `space.0` | 0 | 0 | 0 | [[Data Table#Anatomy]] (rows and cells touch; dividers separate them) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| table | border width | - | N/A: the table draws no outer border; the surrounding panel owns it | N/A: same as the default level | N/A: same as the default level | [[Data Table#Anatomy]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| table | border color | - | N/A: no outer border is drawn, so it has no border color | N/A: same as the default level | N/A: same as the default level | [[Data Table#States]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| table | corner radius | `shape.none` | 0 | 0 | 0 | [[Shape]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| table | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (shadows) |
| header row | height | `density.row_height` | 40 | 32 | 24 | [[Spacing and Density]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| header cell | padding | `density.row_padding_x` | 0 12 0 12 | 0 8 0 8 | 0 4 0 4 | [[Spacing and Density]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| header cell | font | `label_large`, `title_small`, `title_dense` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]]; compact and dense: [[ADR-0029 Desktop density and type scale]] | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| header cell | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] (title to sort indicator) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| sort indicator | icon size | - | 18 | 16 | 16 | [[Iconography]], design choice, proposed ADR: data table geometry | tess-ui: via widget icon size; tess-shell: n/a: element absent in tess-shell; tre: yes (width, height of the svg node) |
| column | min width | - | 64 | 56 | 48 | [[Data Table#Sizing and density]], design choice, proposed ADR: data table geometry (padding, indicator and a few characters) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| checkbox column | min width | - | 48 | 40 | 32 | [[Checkbox]], design choice, proposed ADR: data table geometry | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| checkbox | icon size | - | 18 | 16 | 14 | [[Checkbox]] (AC-CHK-1) | tess-ui: via widget icon size; tess-shell: n/a: element absent in tess-shell; tre: yes (width, height of the svg node) |
| body row | height | `density.row_height` | 40 | 32 | 24 | [[Spacing and Density]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (height, item_extent of a virtual list) |
| body row | min height | - | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[ADR-0002 Desktop density levels and target sizes]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (min_height) |
| body cell | padding | `density.row_padding_x` | 0 12 0 12 | 0 8 0 8 | 0 4 0 4 | [[Spacing and Density]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| body cell | font | `density.font_body` | 16/24/400/0.5 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| body cell | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] (icon to text) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| body cell | icon size | - | 24 | 20 | 20 | [[Iconography]], [[Tree Node]] (same icon sizes) | tess-ui: via widget icon size; tess-shell: n/a: element absent in tess-shell; tre: yes (width, height of the svg node) |
| row divider | border width | - | 1 | 1 | 1 | [[Divider]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| row divider | border color | `outline_variant` | `outline_variant` | `outline_variant` | `outline_variant` | [[Color Roles]], [[Divider]] (decorative; the row boundary is also carried by the row height) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| selection bar | min width | - | 3 | 3 | 2 | [[Selection]] rule 12 | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| resize handle | min width | - | 4 | 4 | 4 | [[ADR-0032 Resize handle hit region of 4 px]] (hit region; 48 in a touch context) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| resize handle | border width | - | 2 | 2 | 2 | [[ADR-0032 Resize handle hit region of 4 px]] (visible line) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| resize handle | border color | `outline` | `outline` | `outline` | `outline` | [[ADR-0032 Resize handle hit region of 4 px]], [[Color Roles]] (dimmed to 40 percent at rest) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| empty text | font | `body_medium` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[Empty States]], [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |

## Layout and overflow

- The table is 100 percent of the parent width. Column widths add up to the content width; when the sum exceeds the viewport the table scrolls horizontally and the header scrolls with it, so a header cell always sits over its column (within 0.5 dp). Vertical scrolling moves the body only: the header is sticky at the top edge.
- Both bars follow [[ADR-0003 Scrollbar rule]]: a vertical bar when rows exceed the body, a horizontal bar when columns exceed the width; the bars sit in the 12 dp gutter outside the header and rows, the header does not extend under the vertical bar.
- Cell text is one line with an end ellipsis and never wraps; a title or cell never grows its column ([[10 Layout Overflow and Scrolling]]). Numbers are end aligned together with their header (`Align: END`); the sort indicator then sits before the title.
- Width: a column takes `Width`; resizing sets it and clamps it to its minimum; an unset trailing column fills the free width. Columns never hide by themselves in a narrow window; the table scrolls.
- Virtual: with `Virtual: true` the rows are a vertical virtual list; the header is a sibling above it in the same horizontal scroller. Today a `virtual_list` is vertical only, so the two-axis combination needs [[UXREQ-001 Two-axis scroll view with the specified scrollbar]] and [[UXREQ-002 Virtual list keys and scroll to index]] #needs-verification.

## Behavior

- Pointer: a click on a sortable header cell cycles the sort of that column: none, ascending, descending, none; a click on another column starts at ascending and clears the first; one column is sorted at a time. A click on a row selects it per [[Selection]] rule 5 (plain click, Ctrl, Shift, Ctrl plus Shift); a click on a row checkbox toggles that row and sets the anchor; a double click activates the row (`On_Activate`, as in [[List]]); a header click never selects. Drag the 4 px region of a header edge to resize (cursor `col_resize`, [[ADR-0032 Resize handle hit region of 4 px]]); the width follows the pointer, clamps at the column minimum and `On_Column_Resize` fires once on release. A press that starts on the region never sorts.
- Focus: the table is one Tab stop with a roving cell; Tab enters on the last focused cell, else the first cell of the header row. Focus and selection are separate ([[Selection]] rule 1).
- Keyboard ([[Keyboard Navigation]]):

| Key | Action |
|---|---|
| Left, Right, Up, Down | move to the neighboring cell; no wrap; Up from the first body row reaches the header row |
| Home, End | first, last cell of the row |
| Ctrl plus Home, Ctrl plus End | first cell of the header row, last cell of the last row |
| Page Up, Page Down | one viewport (minus 10 percent) of rows up or down, same column |
| Enter on a header cell | sort that column (the cycle above); in the checkbox column header, Enter and Space toggle select all |
| Enter on a body cell | activate the row |
| Space on a body cell | multiple: toggle the row; single: choose it; `NONE`: nothing |
| Shift plus Up, Down; Shift plus Home, End; Ctrl plus A; Ctrl plus Space | the range, select all and toggle rules of [[Selection]] (rows, never cells; Ctrl plus Space toggles without moving the others) |
| Ctrl plus Left, Ctrl plus Right on a header cell | narrow or widen that column by 8 dp, clamped at its minimum (the keyboard path for the resize handle; design choice #needs-verification-as-design-choice) |

- Moving focus scrolls the cell into view by the least distance, also in a virtual table ([[Scrollbar and Scroll Container]], [[UXREQ-002 Virtual list keys and scroll to index]]). Escape never clears a selection.
- Selection is stored by row key (`Row_Key`), not by built row; select all with 100000 rows builds no extra rows. The header checkbox selects every row of the data set (not only the built rows) and is mixed when some are selected.
- Touch: the row is the target at 48 dp; a horizontal drag scrolls; the resize handle region is 48 dp.

## Tooltip and overlay behavior

A cell or header title that is truncated shows a tooltip with its full text, on the text of that cell and nowhere else; 500 ms after the pointer rests, immediately on keyboard focus of the cell; one at a time; dismissed by pointer leave, any key that moves focus, a press, scroll of the table, Escape and window focus loss ([[ADR-0004 Tooltip rule]], [[Tooltip]]). Rows, the header row and the sort indicator carry no tooltip; a text that fits shows none. The table opens no overlay; a context menu is not specified.

## Motion

The layer fade is `short3` (150 ms); the sort indicator flips with a 150 ms rotation; the handle line fades in 150 ms (the same fade as [[Splitter]]); rows re-order at once with no move animation. Reduced motion: the indicator and the handle line change in the first frame.

## Accessibility

- Role `grid` named by `Label` (a grid, not `table`, because the cells are navigable; a generic or missing name fails). Today the engine has `grid`, `row`, `gridcell`, `columnheader` and `rowheader` ([[UXREQ-004 Accessibility roles]], approved, in the tre role list); it has no `table` or `cell`.
- Header row: role `row` holding `columnheader` cells; each body row: `row` holding `gridcell` cells, the cell of the key column may be `rowheader`. The checkbox cell holds a `checkbox` named "Select all rows" in the header and "Select {row name}" in a row (the row name is the key column text, as AC-CHK-8 requires).
- Sort state: the sorted `columnheader` exposes ascending or descending (ARIA `aria-sort`), the others none or no value. The engine has no property for it (searched `tre:crates/engine-core/src/access.rs`, `tre:docs/reference/node.md`): candidate request to tre, a `sort` property on a node (none, ascending, descending), in the style of [[UXREQ-003 Accessibility set size, position, mixed, orientation and modal]], also column count and column index for a virtual table #needs-verification (AccessKit offers a sort direction on a column header). Until then the header `description` says "sorted ascending" or "sorted descending".
- Rows: the grid carries `set_size` (the row count, not only the built rows) and each row `pos_in_set`; the engine derives both for a virtual list (UXREQ-003). Selected rows say `selected`; a `MULTIPLE` grid says multiselectable ([[Selection]] AC-SLT-8).
- Announcements (polite): a sort change says once "Sorted by {title}, ascending" (or "descending", "Not sorted"); a set from code says nothing; a selection change of several rows says the count once, debounced 300 ms ([[Selection]] rule 13); an empty result after a filter says the empty text once ([[Empty States]]); loading sets `busy` ([[Loading States]]) ([[14 Accessibility Basics]]).
- Keys as in Behavior. Contrast: titles and cell text at least 4.5 to 1 on their fills; the sort indicator and the handle line at least 3 to 1 (WCAG 2.2 SC 1.4.3, 1.4.11); dividers are decorative. The selection never rests on color alone ([[Selection]] rule 12, SC 1.4.1). The resize handle is the only target below 24 dp and has the keyboard equivalent.

## Dark and light

All roles follow the scheme ([[Theme Following the System]]); the contrast criteria run in light, dark and high contrast.

## Defaults

`Selection_Mode` `NONE`, no sort (`Sort_Direction` `NONE`), every column `Sortable` false and `Resizable` false until the app opts in, `Width` 160 dp, `Align` `START`, `Virtual` false, density per container, header sticky, empty text "No items" ([[Empty States]]).

## Acceptance criteria

- [ ] AC-TBL-1 (token test): header and body rows are 40, 32 and 24 dp at default, compact and dense; cell start and end padding 12, 8 and 4 dp; the checkbox column 48, 40 and 32 dp; the minimum column 64, 56 and 48 dp; the row divider 1 dp `outline_variant`. Pass: values equal and the header height equals the row height.
- [ ] AC-TBL-2 (AT tree assertion): the container has role `grid` and a non-empty name from `Label`; the header row is a `row` of `columnheader` nodes; every body row is a `row` of `gridcell` nodes; the grid has `set_size` equal to the row count and each built row `pos_in_set` equal to its place. Pass: roles, names and counts equal (roles per [[UXREQ-004 Accessibility roles]], counts per [[UXREQ-003 Accessibility set size, position, mixed, orientation and modal]]).
- [ ] AC-TBL-3 (scripted input): Enter or a click on a sortable header gives none, ascending, descending, none in turn and one `On_Sort` call per change with the column key and the direction; a click on a second column sorts it ascending and clears the first; a non-sortable header does nothing; the indicator matches the state. Pass: the call log and the indicator equal.
- [ ] AC-TBL-4 (AT tree assertion): exactly the sorted column's `columnheader` reports ascending or descending (or the description "sorted ascending" while the engine has no sort property); no other header does. Pass: values equal.
- [ ] AC-TBL-5 (scripted input): a sort change raises exactly one polite announcement "Sorted by Name, ascending" (or "descending", "Not sorted"); setting the sort from code raises none. Pass: announce queue equals.
- [ ] AC-TBL-6 (scripted input): the table is one Tab stop; Tab enters on the first header cell and again leaves; Left, Right, Up, Down move one cell without wrap; Home and End go to the row ends; Ctrl plus Home and Ctrl plus End to the first and last cell of the grid; Page Down moves by (viewport minus 10 percent) divided by the row height rows, rounded down. Pass: the focused cell equals after each key.
- [ ] AC-TBL-7 (scripted input): in a `MULTIPLE` table of rows A to E, click B, Shift plus click D, Ctrl plus click E, Shift plus click C give {B}, {B,C,D}, {B,C,D,E}, {C,D,E} ([[Selection]] AC-SLT-1); Space toggles the focused row, Ctrl plus A selects all, Escape changes nothing; a click on a header selects nothing; in `SINGLE` a click and Space choose one row; in `NONE` neither selects. Pass: sets equal at each step.
- [ ] AC-TBL-8 (scripted input): the header checkbox selects all rows, is mixed while some are selected and clears all from the checked state; with 100000 virtual rows, select all gives a count of 100000 and at most (viewport rows + 20) rows exist. Pass: count, state and built rows equal.
- [ ] AC-TBL-9 (AT tree assertion): selected rows have `selected` true and the others false, the grid is multiselectable in `MULTIPLE` only, each row checkbox has a name "Select {row name}", and a selection change of four rows by the user gives one announcement "4 selected" after 300 ms ([[Selection]] AC-SLT-9). Pass: flags, names and announcements equal.
- [ ] AC-TBL-10 (scripted input): dragging a header edge by +40 dp inside the 4 px region widens the column by 40 dp within 1 dp, clamps at the minimum width on a drag of -500 dp, shows cursor `col_resize`, fires `On_Column_Resize` once on release, and does not sort; Ctrl plus Right on the header cell widens by 8 dp and Ctrl plus Left narrows by 8 dp down to the minimum. Pass: widths and call counts equal.
- [ ] AC-TBL-11 (geometry check): the resize hit region is 4 px wide (48 dp in a touch context) and spans the header height; the visible line is 2 px `outline` and dims at rest (40 percent); no region overlaps a neighbor's. Pass: bounds and values equal.
- [ ] AC-TBL-12 (pixel check): a cell text wider than its column ends in an ellipsis, shows no ink beyond the cell and leaves the neighboring columns at their x positions (0.5 dp); a header title and a cell with `Align: END` align with their column edge. Pass: render regions equal.
- [ ] AC-TBL-13 (scripted input): hover on a truncated cell 500 ms shows exactly one tooltip with the full text on that cell; keyboard focus on it shows it at once; a cell that fits, a row, the header row and the sort indicator show none; any focus move, press, scroll or Escape dismisses it ([[ADR-0004 Tooltip rule]]). Pass: visible tooltip count and owner equal.
- [ ] AC-TBL-14 (geometry check): after a vertical scroll of 300 dp the header is still at the top edge and the body moved; after a horizontal scroll the header cells and the body cells of a column keep the same x (0.5 dp); the bars appear exactly when rows or columns overflow and the header never lies under the vertical bar (AC-SCB-16 of [[Scrollbar and Scroll Container]]). Pass: bounds equal.
- [ ] AC-TBL-15 (scripted input): in a virtual table of 100000 rows at 32 dp and a 400 dp viewport, End on a cell then Ctrl plus End focus the last row and scroll it in; Page Down and Page Up keep the focused cell fully inside the viewport; `scroll_to_index` of row 50000 shows that row; at most 33 rows exist ([[UXREQ-002 Virtual list keys and scroll to index]]). Pass: focus, offset and row count equal.
- [ ] AC-TBL-16 (pixel check): with zero rows the header row stays, the empty text is centered in the body region, no row exists and the `grid` role and name remain; with a query and no match the text names the query; while loading, `busy` is set at 0 ms and no indicator draws before 200 ms ([[Empty States]], [[Loading States]]). Pass: render and flag equal.
- [ ] AC-TBL-17 (token test): header fill `surface_container`, title `on_surface_variant` (sorted `on_surface`), row `surface`, selected row `secondary_container` with `on_secondary_container` and a `primary` start bar of 3, 3 and 2 dp, unfocused selection `surface_container_highest`; layers 8, 10 and 10 percent; disabled 38 percent; no color literals. Pass: role references and values equal.
- [ ] AC-TBL-18 (contrast script): in light, dark and high contrast, header titles on the header fill and cell text on `surface` and on `secondary_container` at least 4.5 to 1; the sort indicator and the handle line at least 3 to 1 against the header fill. Pass: ratios at or above the limits.
- [ ] AC-TBL-19 (pixel check): a sorted header differs from an unsorted one by the indicator and a selected row from an unselected one by fill and start bar, in a grayscale render; the focus ring is visible on a selected focused cell. Pass: renders differ.

## Status in code

| Project | Path | Status per spec |
|---|---|---|
| tess-ui | `tess-ui:src/tess_ui/datatable.py` (rules: columns, sort cycle, selection, grid keys, paging, tooltip fit), `tess-ui:src/tess_ui/views/DataTable_View.tdl`, `tess-ui:src/tess_ui/views/DataTable_Stylesheet.tdl`, `tess-ui:docs/components/data-table.md`, `tess-ui:tests/test_data_table.py`; shipped as `DataTable` (commit "Data Table component (core of the spec)", #485). Judged from test names and asserts, not run (CI only). Built: `Columns`, `Rows`, `Row_Key`, two-way `Sort_Column` and `Sort_Direction`, `Selection_Mode` NONE, SINGLE and MULTIPLE with a checkbox column, two-way `Selected`, `Virtual`, `Density`, `Empty_Text`, `Loading`, `On_Sort`, `On_Selection_Change`, `On_Activate`, `On_Column_Resize`; sort, selection, column resize, sticky header and virtual rows all exist. The earlier "absent" claim is stale | partly meets. Meets (read in a test): AC-TBL-1, 2, 3, 4 (as the description "sorted ascending", the engine has no sort property), 5, 6, 7, 8, 10, 18. Partly: AC-TBL-9 (flags, names "Select File 0" and the "4 selected" announcement after 300 ms tested; `multiselectable` is not built, the docs say the engine sets it only for its own selection), AC-TBL-11 (4 px region, 2 px line, 40 percent at rest and cursor `col_resize` tested; the 48 dp touch region is not built), AC-TBL-12 (ellipsis, overflow props and neighbor x tested as layout; no pixel render), AC-TBL-13 (tooltip after a rest of the pointer tested; not shown at once on keyboard focus, and dismissal by focus move, press, scroll or Escape is not tested), AC-TBL-14 (sticky header and shared x on horizontal scroll tested; with columns wider than the table the vertical bar sits at the end of the columns, not the window, so the header can lie under it), AC-TBL-15 (13 to 33 built rows, End, Ctrl plus End, Page keys and a far scroll tested through the scroll state; `scroll_to_index` is not used in the test), AC-TBL-16 (header stays, empty text centered, `busy` at 0 ms and no bar before 200 ms tested; text naming a query is not tested, only "No items"), AC-TBL-17 (header, selected and unselected fills, start bar 3, 3 and 2 dp, 8 percent hover and 10 percent focus layers tested; no pressed layer, disabled 38 percent is in the docs and not asserted), AC-TBL-19 (no grayscale render test; ring, fills and indicator tested as node values). Failing: none read as failing. Not built by AC id: multiselectable (AC-TBL-9), touch region (AC-TBL-11), tooltip on keyboard focus (AC-TBL-13), window-edge vertical bar (AC-TBL-14), pressed layer (AC-TBL-17), render checks (AC-TBL-12, 19). Left out by the spec itself: column reorder, hiding, frozen columns, multi-column sort, editable cells, grouping, row expansion, context menu |
| tess-shell | none (searched `tess-shell:src/tess_shell/shipped/`; "table" occurs only in comments of the Label and TextBox modules) | absent |
| tre | `tre:crates/engine-py/src/node_props.rs` (`ROLES` has `grid`, `row`, `gridcell`, `columnheader`, `rowheader`), `tre:docs/reference/node.md` (`set_size`, `pos_in_set`, `scroll_to_index`), `tre:docs/guide/nodes-and-layout.md` (virtual list, sticky headers, `both` scroll view; a virtual list is vertical only, line 361), `tre:docs/reference/properties.md` (`selection_mode`) | building blocks exist (checkout at 0.6.16): roles, derived set size, sticky node, virtual list with selection model. No table node, no sort state property (AC-TBL-4 needs the request), no column index and count; two-axis virtual list is [[UXREQ-001 Two-axis scroll view with the specified scrollbar]] #needs-verification |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| Element added that MD3 lacks | desktop records need sort, select and resize | [[ADR-0001 MD3 role names are the specification vocabulary]] |
| Resize handle hit region of 4 px, below the 24 dp target, with the Ctrl plus Left and Right keyboard path | desktop column resize; the keyboard path is the equivalent control | [[ADR-0032 Resize handle hit region of 4 px]] |
| Row and header heights 40, 32, 24 dp | desktop density and target size | [[ADR-0002 Desktop density levels and target sizes]] |
| Compact and dense text follow the desktop type scale | text must match 32 and 24 dp rows | [[ADR-0029 Desktop density and type scale]] |
| Minimum column widths, indicator sizes, three-state sort cycle, Ctrl plus Left and Right resize | Tesserae choices | none; design choice, proposed ADR: data table geometry |

## Sources

- [WAI-ARIA APG grid pattern](https://www.w3.org/WAI/ARIA/apg/patterns/grid/) and [sortable table example](https://www.w3.org/WAI/ARIA/apg/patterns/table/examples/sortable-table/): grid keys (arrows, Home, End, Ctrl plus Home and End, Page Up and Down), `aria-sort`, `aria-rowcount` and `aria-colcount` for virtual data #needs-verification (not re-read in this session).
- [WAI-ARIA 1.2 `aria-sort`](https://www.w3.org/TR/wai-aria-1.2/#aria-sort), [WCAG 2.2](https://www.w3.org/TR/WCAG22/) SC 1.4.1, 1.4.3, 1.4.11, 2.1.1, 2.5.8, 4.1.3.
- Code: `tre:crates/engine-py/src/node_props.rs`, `tre:docs/reference/node.md`, `tre:docs/guide/nodes-and-layout.md`, `tre:docs/reference/properties.md`; `tess-ui:src/tess_ui/views/FileDialog_View.tdl`.
