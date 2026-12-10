---
title: Command Palette
type: component
status: draft
owner: phil
created: 2026-12-08
updated: 2026-12-09
tags: [component, overlay, command, search, keyboard, desktop]
related: ["[[Autocomplete]]", "[[Search]]", "[[Dialog]]", "[[Popup]]", "[[Menu]]", "[[Menu Item]]", "[[Menu Bar]]", "[[List]]", "[[List Item]]", "[[Key Chord Field]]", "[[Text Field]]", "[[Active Descendant]]", "[[Launcher]]", "[[Scrim]]", "[[Tooltip]]", "[[Empty States]]", "[[Config App Layout]]", "[[Keyboard Navigation]]", "[[Scrollbar and Scroll Container]]", "[[Accessibility Tree]]", "[[Focus Ring]]", "[[State Layers]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[Spacing and Density]]", "[[Iconography]]", "[[UXREQ-003 Accessibility set size, position, mixed, orientation and modal]]", "[[UXREQ-004 Accessibility roles]]"]
depends_on: ["[[Dialog]]", "[[Autocomplete]]", "[[Active Descendant]]", "[[ADR-0029 Desktop density and type scale]]"]
---

# Command Palette

> [!info] Summary
> A keyboard-first overlay for running commands by name: a search field over a list of commands (title, group, shortcut), opened by one chord, narrowed as the user types, closed by running one command or by Escape. No Material Design 3 counterpart (the nearest is the [Search view](https://m3.material.io/components/search/overview), [[Search]]); the accessibility model is the combobox of [[Autocomplete]] inside a modal layer like [[Dialog]]. Status in code: absent in every project; the first command source is the configuration application's command table.

## Purpose

Let a person reach any command of an application without knowing which menu holds it and without the pointer, and learn its shortcut on the way. The palette runs commands; it does not edit values and does not search content.

## When to use and not

- Use when: an application has more than about 15 commands spread over menus, panels and toolbars, and the user is expected to work by keyboard (the configuration application, a future code editor app).
- Do not use when: the choices are the commands of one control ([[Menu]]); the user picks a value from a long closed set ([[Autocomplete]]); the user searches content or launches applications ([[Search]], [[Launcher]]); a confirmation is needed ([[Dialog]]).
- The palette is a second path to commands that already exist in a menu: a command that has no menu entry or shortcut still needs a path without the palette only if it is frequent ([[Keyboard Navigation]] rule 10).

## Anatomy

1. Scrim: the whole window, `scrim` at 32 percent ([[Scrim]]); the palette is a modal layer.
2. Container: the surface, centered horizontally near the top of the window.
3. Search field: a borderless single-line field with a leading search glass and the placeholder; always focused.
4. Divider: 1 dp, between field and list.
5. Command list: scroll area of rows and group headers, role `listbox`.
6. Group header: a text row (Recent, or a group name); not focusable, not an option.
7. Command row: optional icon, title (matched part emphasized), group label (only while a query is typed), shortcut text on the right; a disabled row adds a second line, its reason.
8. Empty note: "No commands match" (a query) or "No commands available" (no commands); beside it a polite live region announces the result count.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Commands | the only variant in v1 | lists the commands the host supplies |
| Go to | not in v1 | a leading `@` (symbols) or `:` (line) would switch the palette to a go-to mode; in v1 both are ordinary query characters |

Out of scope in v1 (decided, not forgotten): the Go to modes; Ctrl+Enter (reserved, does nothing); commands with arguments or a second step; recent commands kept across restarts; matching by subsequence (fuzzy letters); a per-command run handler; nested groups; a pointer drag.

Keys (TDL style; the host supplies the items):
- `Commands`: the items. Each item has `Title` (required; an item without one is ignored with one warning), `Description`, `Shortcut` (text such as `Ctrl+S`, display only), `Group`, `Icon`, `Enabled` (default true) and `Keywords` (comma separated words or phrases). An item is identified by its `Group` and `Title`; a repeated pair is a host error, warned once, the later item ignored.
- `Placeholder`: default "Type a command".
- `Max_Results`: rows visible before the list scrolls, default 8; the list holds every match.
- `On_Run`: called once with the item that was run.

The open chord is the host's: the host binds it in its own keyboard map, default Ctrl+Shift+P, and must pick a chord no other action of the application or the desktop uses; the palette never overrides an application shortcut ([[11 Interaction]], Shortcuts and conflicts). A user-set chord is a [[Key Chord Field]] value in the host's settings.

## States

| State | Visual change | Token values |
|---|---|---|
| Row rest | transparent, title `on_surface`; group label, shortcut and group headers `on_surface_variant` | [[Color Roles]] |
| Row hover | state layer `on_surface`; the hovered row becomes the active row | 8 percent ([[State Layers]]) |
| Row active (the active descendant) | state layer and an inner ring, because focus stays in the field | 10 percent; [[Focus Ring]] |
| Row disabled | title, icon and shortcut at 38 percent; the reason line in `on_surface_variant` at 38 percent; still reachable, never run | 38 percent |
| Field focus | caret `primary`, focus ring around the field per [[Focus Ring]] (inside the 8 dp container padding) | [[Text Field]] |
| Matched run | weight 500 instead of 400; the color does not change | [[Autocomplete]] |
| Empty | the empty note, `on_surface_variant`, in place of the rows | [[Empty States]] |

## Tokens used

Container `surface_container_high`, `shape.extra_large`, `elevation.level3` as the [[Dialog]]; scrim as [[Scrim]]; divider `outline_variant`; title and field `on_surface`, placeholder `on_surface_variant`; type roles by density `density.font_body` (`body_medium` at default and compact, `body_dense` at dense), `label_medium` and `label_small` for shortcuts and headers, `body_small` for group labels and reasons ([[Typography]], [[ADR-0029 Desktop density and type scale]]); row radius `shape.extra_small` ([[Shape]]). No new token.

## Sizing and density

Width 560, 480, 420 dp; search field 40, 32, 28 dp; rows 40, 32, 24 dp (60, 48, 40 with a reason line); group headers 32, 28, 24 dp; text `body_medium`, `body_medium`, `body_dense` at default, compact, dense. The width is at most the window width less 16 dp. The top edge is at 10 percent of the window height, at least 24 dp and at most 96 dp. The container is at most 60 percent of the window height. Rows meet the 24 dp pointer minimum at every density ([[ADR-0002 Desktop density levels and target sizes]]), 48 dp in a touch context. The palette is a rare overlay and is not part of the density levels of the window below it: it takes the density of its host.

## Dimensions and defaults

The container and rows follow [[Dialog]], [[Autocomplete]] and [[List Item]]; the sizes and the placement are Tesserae design choices #needs-verification-as-design-choice.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| container | min width | - | 560 | 480 | 420 | [[Spacing and Density]], design choice, proposed ADR: command palette size and placement (the width; the lint vocabulary has no width property, so `min width` holds it) | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| container | min height | - | 56 | 48 | 44 | [[Spacing and Density]], design choice, proposed ADR: command palette size and placement (padding 8 + search field + padding 8) | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (min_height) |
| container | height | - | N/A: content-sized; at most 60 percent of the window height | N/A: as in Default | N/A: as in Default | [[Spacing and Density]], design choice, proposed ADR: command palette size and placement | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| container | padding | `space.3` | 8 8 8 8 | 8 8 8 8 | 8 8 8 8 | [[Dialog]] (not density-scaled, an overlay that opens rarely), design choice, proposed ADR: command palette size and placement | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| container | margin | - | N/A: the layer places it: centered, top edge at 10 percent of the window height (24 to 96 dp), 8 dp from every window edge | N/A: as in Default | N/A: as in Default | [[Popup]] (8 dp edge margin), design choice, proposed ADR: command palette size and placement | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (margin) |
| container | gap | `space.3` | 8 | 8 | 4 | [[Spacing and Density]] (search field to divider, divider to list) | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| container | border width | - | 0 | 0 | 0 | [[Dialog]] (the container has no outline) | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| container | border color | - | N/A: no border; the shadow and the scrim separate it | N/A: as in Default | N/A: as in Default | [[Dialog]], [[Elevation]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| container | corner radius | `shape.extra_large` | 28 | 28 | 28 | [[Shape]], [[Dialog]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| container | elevation | `elevation.level3` | 3 | 3 | 3 | [[Elevation]], [[Dialog]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (shadows) |
| search field | height | `density.control_height` | 40 | 32 | 28 | [[Spacing and Density]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| search field | padding | `density.field_padding_x` | 0 12 0 12 | 0 8 0 8 | 0 8 0 8 | [[Spacing and Density]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| search field | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] (search glass to text) | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| search field | border width | - | 0 | 0 | 0 | design choice, proposed ADR: command palette size and placement ([[Text Field]] outlines its field; here the divider below separates it and the focus ring marks focus) | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| search field | font | `density.font_body` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| search field | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[Iconography]], [[Spacing and Density]] (the search glass, decorative) | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (width, height of the svg node) |
| divider | border width | - | 1 | 1 | 1 | [[Dialog]] (divider 1 dp) | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| divider | border color | `outline_variant` | `outline_variant` | `outline_variant` | `outline_variant` | [[Color Roles]], [[List Item]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| command row | height | `density.row_height` | 40 | 32 | 24 | [[Spacing and Density]], [[List Item]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| command row | min height | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], WCAG 2.2 SC 2.5.8 | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (min_height) |
| command row (disabled, reason line) | height | - | 60 | 48 | 40 | [[List Item]] (two-line rule) | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| command row | padding | `density.row_padding_x` | 0 12 0 12 | 0 8 0 8 | 0 4 0 4 | [[Spacing and Density]], [[List Item]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| command row | margin | - | N/A: the container padding insets the rows | N/A: as in Default | N/A: as in Default | [[List]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (margin) |
| command row | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] (icon, title, group label, shortcut) | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| command row | corner radius | `shape.extra_small` | 4 | 4 | 4 | [[Shape]], [[Autocomplete]] (option row) | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| command row, title | font | `density.font_body` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| command row, matched run | font | `density.font_body` | 14/20/500/0.25 | 14/20/500/0.25 | 13/18/500/0.25 | [[Autocomplete]] (emphasis is weight 500), [[Typography]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| command row, shortcut | font | `label_medium` | 12/16/500/0.5 | 12/16/500/0.5 | 11/16/500/0.5 | [[Typography]], [[Menu Item]] (shortcut hint); dense `label_small`: [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| command row, group label and reason | font | `body_small` | 12/16/400/0.4 | 12/16/400/0.4 | 12/16/400/0.4 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| command row | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[Iconography]], [[Menu Item]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (width, height of the svg node) |
| group header | height | - | 32 | 28 | 24 | [[Spacing and Density]], design choice, proposed ADR: command palette size and placement | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| group header | font | `label_medium` | 12/16/500/0.5 | 12/16/500/0.5 | 11/16/500/0.5 | [[Typography]]; dense `label_small`: [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| empty note | padding | `space.5` | 12 16 12 16 | 12 16 12 16 | 12 16 12 16 | [[Search]] (empty text), [[Empty States]] | tess-ui: n/a: component absent, a new view; tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |

## Layout and overflow

- The container is centered horizontally and kept 8 dp inside the window; when the window is resized while the palette is open it is re-centered and re-clamped in the same frame and the query and the active row stay.
- Row: icon (24, 20, 18 dp), title, group label, shortcut. When any item of the snapshot has an `Icon` every row reserves the icon column so the titles align; otherwise there is none. The title takes the remaining width and ends in an ellipsis; the group label (shown only with a query) shrinks and hides before the title does; the shortcut never shrinks and is right-aligned. A truncated title keeps its full text as the accessible name.
- A disabled row adds a second line with the reason (one line, ellipsis), aligned with the title.
- The list height is the smaller of its content, `Max_Results` single-line rows and the room left by the 60 percent limit; a taller list scrolls with the scrollbar of [[ADR-0003 Scrollbar rule]] and the active row is scrolled into view by the least distance ([[Scrollbar and Scroll Container]]).

## Behavior

### Matching and ranking

1. Case folding is Unicode lowercase. The query is trimmed and split at runs of spaces into words; no words is the empty query.
2. A command matches when every word is a substring of its title or of at least one of its keywords. Words may match in different places and in any order; the group is not searched.
3. Class of a word for a command: 0 the title starts with the word; 1 the word starts at a word start inside the title (after a space, hyphen, underscore, slash, period, colon or opening parenthesis); 2 the word is elsewhere in the title; 3 the word is found only in a keyword. The class of the command is the largest class of its words.
4. Order: class ascending; within a class commands run recently first (most recent first, never-run commands after them); then the order of `Commands` (a stable sort).
5. Emphasis: for each word of class 0 to 2 the leftmost word-start occurrence (the leftmost occurrence when there is none) is drawn at weight 500; adjacent runs merge; a keyword-only match emphasizes nothing.
6. Empty query: a Recent header and up to 5 recent commands (the last 5 distinct commands run, most recent first, only those still in `Commands`), then one header per group in order of first appearance, each with its commands in supplied order, commands without a group last under "Other". A recent command is not repeated in its group. Recents live as long as the palette instance; keeping them across restarts is not in v1.
7. The list is a snapshot of `Commands` and their `Enabled` values taken when the palette opens; a change while open applies at the next open.

### Open, run, close

- Open: the host's chord opens the palette: focus moves to the search field, the field is empty (the last query is not kept), the first enabled row is the active row, the scrim fades in. The same chord while it is open closes it like Escape. Opening is refused while a [[Dialog]] is open ([[Scrim]] rule 7) and closes an open popup or menu first.
- Run: Enter on an enabled active row, or a press on an enabled row, closes the palette and then calls `On_Run` once with the item (a second Enter in the same frame runs nothing). Order in one frame: the layer is removed, focus returns to the control that had it before opening ([[Keyboard Navigation]] rule 7: the nearest logical control when it is gone), the item joins the recents, `On_Run` is called; a command that moves focus therefore wins. Errors of the command are the host's.
- Disabled: a disabled command is dimmed, shows its reason (its `Description`, or "Not available" when blank), is reachable by the arrow keys so the reason is read, and Enter or a press on it runs nothing and keeps the palette open.
- Escape, a press on the scrim, or the chord closes without running; focus returns as above. One press.

### Keys (focus never leaves the field; the active row is the active descendant)

| Key | Result |
|---|---|
| Printable keys, Backspace, Delete, Ctrl+A, Ctrl+C, Ctrl+X, Ctrl+V, Ctrl+Z | edit the query, as [[Text Field]]; the list updates in the same frame; the first enabled row becomes active |
| Down, Up | next, previous reachable row (headers skipped), wrapping from the last to the first and back |
| Page Down, Page Up | by one viewport minus one row; no wrap |
| Home, End | query empty: the first, the last reachable row; query not empty: caret to the start, the end of the text |
| Enter | run the active enabled row; nothing with no row or a disabled row |
| Escape | close |
| Tab, Shift+Tab, F6, Ctrl+Enter | do nothing (consumed, focus stays); the exit is Escape, which is always available |

- Pointer: hover makes a row active; a press on an enabled row runs it; a press on a disabled row, a header or the divider does nothing; a press on the scrim closes and is consumed; the wheel scrolls the list.
- Typing and IME: results follow every committed edit at once, with no debounce (the set is local); composition text does not change the list until committed ([[Search]]).
- Touch: a tap runs a row; rows are 48 dp high in a touch context.

### Command source in the configuration application

The menu map of [[Config App Layout]] is the first source, one item per menu entry: `Group` is the menu title (File, Edit, View, Shell); a submenu entry is titled with its submenu ("Theme: Dark", "Go to: Files", "Structure: Move up", "Tab size: 4"); `Shortcut` is the menu's shortcut text; `Enabled` is the menu entry's enabled state (the parity of AC-CFG-11); `Description` of a disabled entry is its reason ("No unsaved changes", "Nothing to undo", "The shell is not running", "No file is open"); `Keywords` are plain synonyms ("lint, validate" for Check; "restart" for Reload shell; "appearance" for Theme). Reasons and keywords are proposals #needs-verification-as-design-choice. The palette does not list itself. Its own menu entry (View, Command palette..., Ctrl+Shift+P; no existing shortcut of the application uses P) is a proposal to the owner, not part of [[Config App Layout]] yet.

## Tooltip and overlay behavior

Rows carry no tooltip; a truncated title shows its full text in a tooltip on the title ([[ADR-0004 Tooltip rule]]); the field and the glass carry none. The palette is a modal layer with its own scrim, one at a time, above every non-modal overlay; opening removes a visible tooltip and closes popups. A command that opens a [[Dialog]] does so after the palette has closed, so no layer stacks. Inert background, required: (1) the layer blocks pointer, wheel and key input to everything beneath (the engine's modal layer, as the Dialog); (2) Tab and F6 never leave the field; (3) the window's own shortcuts do not run while it is open, except the open chord; (4) for assistive technology the layer carries the `modal` flag ([[UXREQ-003 Accessibility set size, position, mixed, orientation and modal]]), so the window beneath is inactive; until the engine has it, whether the nodes beneath are hidden from the tree is not verified #needs-verification. Escape is the exit that makes the focus hold acceptable (WCAG 2.2 SC 2.1.2).

## Motion

Open: the container and the scrim fade in over `short3` (150 ms, [[Motion]]), no slide; close is instant; the list changes with no animation. Reduced motion: instant open #needs-verification-as-design-choice (proposed ADR: command palette motion).

## Accessibility

- The container has role `dialog` named "Command palette" and the `modal` flag. The field has role `textbox` today and `combobox` when the engine has it (not in [[UXREQ-004 Accessibility roles]], a request #needs-verification), a name "Command", the placeholder as description, `expanded` true, `haspopup` listbox, `controls` the listbox and `active_descendant` of the active row, as [[Autocomplete]] and [[Active Descendant]] (engine support TRE-REQ-023 not checked with a screen reader).
- The list has role `listbox` named "Commands" (role from [[UXREQ-004 Accessibility roles]]); rows are `option`s named by the title; the description is the group label then the `Description` (the reason for a disabled row), the shortcut is the key shortcut where the engine has it, else the end of the description #needs-verification; a disabled row exposes `disabled`. Headers are visual only and hidden from the tree; the group is read in the description.
- Count: a polite announcement 300 ms after the last edit, once: "5 results", "1 result", "No commands match"; an emptied query announces "{n} commands" once; moving the active row announces only the row (by `active_descendant`), never the count ([[Autocomplete]] AC-ACP-9).
- Contrast: title, group label, shortcut, reason and placeholder at least 4.5 to 1 on the container; the focus ring 3 to 1; the matched run is weight, not color ([[Color Roles]]).
- Targets: rows at least 24 dp high; no keyboard trap beyond the escapable modal (WCAG 2.2 SC 2.1.2, 2.4.3, 4.1.3).

## Dark and light

All colors are roles and follow the scheme ([[Theme Following the System]]); the scrim is `scrim` at 32 percent in both.

## Defaults

Open chord Ctrl+Shift+P (the host's, and it must be free); `Placeholder` "Type a command"; `Max_Results` 8; 5 recents kept in memory; empty notes "No commands match" and "No commands available"; width 560, 480, 420 dp with the top edge at 10 percent of the window height.

## Acceptance criteria

- [ ] AC-CMD-1 (geometry check, size and place): the container is 560, 480, 420 dp wide at default, compact, dense and window width less 16 dp when narrower; its center is the window center within 0.5 dp; its top edge is clamp(10 percent of the window height, 24, 96) dp; its height is at most 60 percent of the window height at windows of 300, 700 and 1400 dp high and it stays 8 dp inside every window edge. Pass: rectangles equal.
- [ ] AC-CMD-2 (token test, type and shape): the container is `surface_container_high`, radius 28 dp, elevation level 3; field 40, 32, 28 dp; rows 40, 32, 24 dp (60, 48, 40 with a reason line); headers 32, 28, 24 dp; text `body_medium`, `body_medium`, `body_dense`; padding 8 dp; divider 1 dp `outline_variant`. Pass: values equal at scale 1.0 and 2.0.
- [ ] AC-CMD-3 (scripted input, open): the host chord moves focus to the empty field, makes the first enabled row active, shows the scrim at 32 percent and gives 0 handler calls to the window beneath for presses, wheel and keys; a second open with a Dialog open does nothing; an open popup is closed first; the chord again closes it with 0 `On_Run` calls. Pass: focus owner, active row, layer count, call counts.
- [ ] AC-CMD-4 (scripted input, matching): with the items Save (keywords "write, store"), Save as, Reload shell and Go to: Files, "sa" lists Save and Save as; "sh rel" and "REL SH" list Reload shell only (any order, any case); "store" lists Save by keyword; "zz", "@sa" and ":10" list nothing and show "No commands match". Pass: listed titles equal.
- [ ] AC-CMD-5 (scripted input, ranking): with the titles Redo, Reload shell, Format result, Check (keyword "re-run") and Undo, the query "re" lists Redo and Reload shell (prefix), Format result (word start), Check (keyword), Undo not at all, in that order; after Reload shell was run, it precedes Redo; equal ranks keep the supplied order. Pass: order equal.
- [ ] AC-CMD-6 (pixel check, emphasis): the matched runs of "sh re" in "Reload shell" are weight 500 and the rest 400 with the same text color role; a keyword-only match emphasizes no character; the title text color pixels equal with and without the match. Pass: run weights and color equal.
- [ ] AC-CMD-7 (scripted input, empty query): after running 6 distinct commands the empty query shows a Recent header, the last 5 most recent first, then group headers in order of first appearance with the rest, ungrouped commands under "Other", no command twice; headers are skipped by every key and are not in the accessibility tree. Pass: row sequence equal.
- [ ] AC-CMD-8 (scripted input, keys): Down and Up wrap over reachable rows (headers skipped); Page Down and Page Up move by viewport minus one row without wrap; Home and End move the active row with an empty query and the caret with a query, leaving the active row; focus stays on the field after every key. Pass: active row, caret, focus owner after each key.
- [ ] AC-CMD-9 (scripted input, run): Enter on an enabled active row and separately a press on one each close the palette, restore focus to the opener, and call `On_Run` once with that item in the same frame; Enter twice in one frame calls it once; with no rows Enter does nothing; a command that moves focus to another control leaves focus there. Pass: call count, call argument, focus owner.
- [ ] AC-CMD-10 (scripted input, Escape and inert keys): Escape and a press on the scrim close the palette with 0 `On_Run` calls and focus on the opener, the press consumed (0 calls beneath); Tab, Shift+Tab, F6 and Ctrl+Enter, 20 presses each, change neither focus, active row nor layer count. Pass: values equal.
- [ ] AC-CMD-11 (scripted input, disabled): a disabled command is drawn at 38 percent with its reason line ("Not available" when blank), is reached by Down, and Enter and a press on it give 0 `On_Run` calls and leave the palette open; its option has `disabled` and the reason as description. Pass: pixels, call count, layer count, properties.
- [ ] AC-CMD-12 (AT tree assertion): the container is a `dialog` named "Command palette" with `modal`; the field has role `textbox` (or `combobox`), `expanded`, `haspopup` listbox, `controls` the listbox and `active_descendant` equal to the active row ([[Autocomplete]] AC-ACP-8); the list is a `listbox`; rows are `option`s with the title as name and group and description as description; headers are absent. Pass: property equality for 30 commands.
- [ ] AC-CMD-13 (scripted input, announcement): typing "re" and then "rel" within 300 ms queues one polite announcement after the pause ("2 results" or "1 result" as the data says); "zz" queues "No commands match"; emptying the query queues "{n} commands"; 10 keys in 1 s queue at most one; arrow keys queue none ([[Autocomplete]] AC-ACP-9). Pass: announcement count and text.
- [ ] AC-CMD-14 (scripted input, scroll): with 30 commands and `Max_Results` 8 the list shows 8 single-line rows and a scrollbar thumb; with 3 matches it shows 3 and no scrollbar; `Max_Results` 3 shows 3; Down 40 times keeps the active row fully visible; the container never exceeds 60 percent of the window and no row paints outside it. Pass: row counts, thumb presence, rectangles.
- [ ] AC-CMD-15 (geometry check, row layout): the shortcut is right-aligned and never truncated; a long title ends in an ellipsis and shows a tooltip with the full text; with a query the group label is hidden before the title is cut; with no `Icon` on any item there is no icon column and with one item having it every title aligns. Pass: rectangles and tooltip text equal.
- [ ] AC-CMD-16 (scripted input, typing): each committed edit changes the list in the frame of the key; an injected IME pre-edit string changes nothing and its commit updates once; the query is empty at the next open. Pass: update count and query text.
- [ ] AC-CMD-17 (contrast script): title, group label, shortcut, reason and placeholder on the container are at least 4.5 to 1 and the focus ring at least 3 to 1 in Light, Dark and High_Contrast. Pass: ratios at or above the limits.
- [ ] AC-CMD-18 (scripted input, config app source): the configuration application's palette holds one item per menu entry of [[Config App Layout]] and no other; each has the menu's group, shortcut text and, at every step of a script that edits, saves, checks and reloads, the menu's enabled state ([[Config App Layout]] AC-CFG-11). Pass: items and states equal.
- [ ] AC-CMD-19 (static check, scope): the code has no handler for a leading `@` or `:`, none for Ctrl+Enter, and the host's keyboard map has exactly one action on the open chord. Pass: zero extra handlers, zero duplicates.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-ui | `tess-ui:src/tess_ui/palette.py` (`PaletteModel`, matching, `geometry`), `tess-ui:src/tess_ui/palette_controls.py`, `tess-ui:src/tess_ui/views/CommandPalette_View.tdl`, `tess-ui:src/tess_ui/views/CommandPalette_Stylesheet.tdl`, `tess-ui:src/tess_ui/composed.py` (`_wire_palettes`), `tess-ui:docs/components/command-palette.md`, tests `tess-ui:tests/test_command_palette.py` (read at `github/main`, not run; PR 498). The command source in `tess-ui:apps/shell_config/src/tess_shell_config/commands.py` is not wired to it | Partly meets. Built and asserted: AC-CMD-1 and AC-CMD-2 (width by density, centered, top edge, 60 percent height cap, rows, field, divider, container fill, radius 28), AC-CMD-4 to AC-CMD-9 (matching, ranking, emphasis runs at the model, Recent and group headers, wrap and Page keys, Enter and press run once), AC-CMD-10 (Escape and scrim press close, Tab and F6 inert), AC-CMD-11 (38 percent opacity, reason line, "Not available"), AC-CMD-12 (`dialog` "Command palette" modal, `textbox` field with `expanded`, `haspopup`, `controls`, `active_descendant`, rows `option`), AC-CMD-13 (one polite count 300 ms after the last edit), AC-CMD-14 (rows shown, scroll, active row inside), AC-CMD-15, AC-CMD-16 (IME pre-edit changes nothing), AC-CMD-17 (contrast), AC-CMD-19 (no `@`, `:` or Ctrl+Enter handling). AC-CMD-3 in part: focus, empty field, first enabled row and the scrim at 32 percent asserted; the open chord is the host's and not built, and the scrim fades in over 500 ms where the spec says 150 ms (the container does not fade). Not built: refusal to open while a [[Dialog]] is open, closing an open popup first, the engine blocking window shortcuts other than the chord, AC-CMD-18 (no config app source), Go to modes, recents kept across runs, a pixel check at scale 2.0 (per `docs/components/command-palette.md`). Emphasis weight 500 is asserted on the model runs; a pixel check is not seen #needs-verification |
| tess-shell | none (read at `origin/main`: `git grep -i palette` in `src` and `docs` finds only icon names in `tess-shell:src/tess_shell/shipped/Icons/mdi.json`); the [[Launcher]] is a different element | absent |
| tre | `tre:docs/reference/layers.md` (modal layers block input), roles per [[UXREQ-004 Accessibility roles]] | not applicable as a component; `combobox` and the `modal` flag are requests |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| An element MD3 lacks (a command palette) | keyboard-first command access on the desktop; the MD3 search view searches content | [[ADR-0006 MD3 baseline with named Expressive adoptions]] |
| The first enabled row is active while typing, and Up and Down wrap ([[Autocomplete]]: none active, no wrap) | the palette runs the best match by Enter | [[ADR-0006 MD3 baseline with named Expressive adoptions]] |
| Disabled rows are reachable by keys ([[Menu]], [[List]], [[Autocomplete]] skip them) | the reason must be readable by keyboard and screen reader | none |
| Scrim and container fade 150 ms, not the 500 ms of the [[Dialog]] | a keyboard-first overlay opens often | none |
| Text 14/20 at default density ([[ADR-0029 Desktop density and type scale]] gives body 16/24) | an overlay of dense rows, 40 dp high | [[ADR-0029 Desktop density and type scale]] |

## Sources

- WAI-ARIA Authoring Practices combobox pattern (focus stays on the field, `aria-activedescendant`, Down and Up, Enter, Escape): `https://www.w3.org/WAI/ARIA/apg/patterns/combobox/`; modal dialog pattern (focus returns to the invoker): `https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/`.
- WCAG 2.2 SC 2.1.2 No Keyboard Trap, 2.4.3 Focus Order, 2.5.8 Target Size, 4.1.3 Status Messages: `https://www.w3.org/TR/WCAG22/`.
- Code: `tess-ui:apps/shell_config/src/tess_shell_config/commands.py`. The matching, ranking and size values are Tesserae design choices, not read from a source #needs-verification-as-design-choice.
