---
title: Code Editor
type: component
status: draft
owner: phil
created: 2026-12-06
updated: 2026-12-08
tags: [component, input, editor, code, keyboard]
related: ["[[Text Editor]]", "[[Text Field]]", "[[Scrollbar and Scroll Container]]", "[[Text Selection]]", "[[Focus Ring]]", "[[State Layers]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Iconography]]", "[[Spacing and Density]]", "[[Keyboard Navigation]]", "[[Accessibility Tree]]", "[[Config App Layout]]", "[[Tooltip]]", "[[14 Accessibility Basics]]", "[[ADR-0003 Scrollbar rule]]", "[[ADR-0029 Desktop density and type scale]]"]
depends_on: ["[[Text Editor]]", "[[Color Roles]]", "[[ADR-0029 Desktop density and type scale]]"]
---

# Code Editor

> [!info] Summary
> A multi-line text editor for source text with a left gutter (line numbers and fold arrows), folding of `Name { }` blocks, a subtle full-width highlight of the caret line, syntax colors for TDL, an I-beam mouse cursor over the text and a blinking caret. It builds on the [[Text Editor]] and the [[Text Field]]; it is Tesserae-specific (Material Design 3 has no code editor). Status in code: not built (planned for the configuration application, 2026-12-06; read at `origin/main` of tess-ui, not run).

## Purpose

The Editor tab of the configuration application edits TDL files by hand ([[Config App Layout]]). A person reads structure, not just text: where a block starts and ends, which line an error is on, what a word is. The gutter, folding, the caret-line highlight and syntax colors give that structure; the cursor and the caret behave as in every other code editor so nothing has to be learned.

This note specifies the component, not an application. The first host is the configuration application; a standalone code editor application is planned (owner idea, 2026-12-07, relayed by bot:Orchestrator), and both use the same component. So the component holds its own state (text, selection, folds, undo history), its settings (the keys of Anatomy) and its commands (folding, editing, go to line), and receives everything that belongs to a host as input: the text and its language, the settings and their persistence, the menu entries and shortcuts that call its commands, and the Problems list. Nothing in the component knows about a TDL file list, a Structure tree or a Properties panel. Where this note names the configuration application, it is an example of a host.

## When to use and not

- Use when: the text is source code or a structured file that a person edits and navigates by line (TDL, JSON-like text).
- Do not use when: the text is prose or a note ([[Text Editor]]); one short line ([[Text Field]]); the text is shown and not edited ([[Text Editor]] read-only, or a [[Text Field]] read-only); the output of a program ([[Terminal]]).

## Anatomy

1. Container: the editor surface, role `surface`, with the vertical scrollbar and, when `Wrap` is `NONE`, the horizontal scrollbar ([[ADR-0003 Scrollbar rule]]).
2. Gutter: a column on the left of the text; it scrolls vertically with the text and never horizontally.
3. Line number: the number of a line, right-aligned in the gutter, in `on_surface_variant` (the caret line in `on_surface`).
4. Fold arrow: a chevron in the fold column of the gutter at the first line of a foldable block; down while the block is open, right while it is folded.
5. Text area: the lines of text with syntax colors, the selection and the caret.
6. Current-line highlight: a full-width band behind the line the caret is on.
7. Folded marker: after the text of a folded block's first line, the text `...` (three full stops, preceded by a space) in `on_surface_variant`, in a rounded chip, that expands the block when pressed.
8. Indent guide (optional): a 1 dp vertical line at each indent level.
9. Caret: a bar 2 dp wide and one line high in `primary`.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Code, `Language: TDL` | the configuration application's Editor tab | syntax colors for TDL, folding of `Name { }` blocks |
| Code, `Language: NONE` (default) | other source text | gutter and caret line, no syntax colors, folding by indentation is not offered |

Keys (TDL style, stable): `Language` (`TDL` or `NONE`, default `NONE`), `Line_Numbers` (BOOL, default true), `Folding` (BOOL, default true; it needs `Language: TDL`), `Highlight_Current_Line` (BOOL, default true), `Indent_Guides` (BOOL, default true), `Bracket_Colors` (BOOL, default false: optional, see Variants of colors), `Wrap` (`NONE` default, or `WORD`), `Read_Only` (BOOL, default false), `Tab_Size` (NUMBER, 2 to 8, default 2), `Insert_Spaces` (BOOL, default true; false inserts a tab character), `Auto_Close_Pairs` (BOOL, default true). The text, the selection, `On_Changed` and `On_Text_Commit` are those of the [[Text Editor]].

## States

State layers and the focus ring come from [[State Layers]] and [[Focus Ring]]; the editor draws the focus as the [[Text Field]] does for its container.

| State | Visual change | Token values |
|---|---|---|
| Rest | text per syntax roles, gutter numbers `on_surface_variant`, no caret | `surface` background |
| Focused | the caret shows and blinks; the caret line number is `on_surface`; the container takes the focus indicator of the [[Text Field]] (a 2 dp `primary` line at the edge of the editor, not around the gutter alone) | [[Text Field]] |
| Caret line | the band behind the caret's line in the role `surface_container` (shell name `surface_raised`); in High_Contrast a 1 dp `outline` line above and below the line instead, because `surface_container` equals `surface` there | [[Color Roles]] |
| Selection | role `primary` at 30 percent behind the text, text colors unchanged; over the caret-line band it adds to it | [[Text Field]] selection rule |
| Folded block | the first line shows the folded marker; the hidden lines take no room and no line number; the fold arrow points right | |
| Hover over a fold arrow or the folded marker | the pointer cursor and an 8 percent `on_surface` state layer on the arrow box | [[State Layers]] |
| Syntax error | the wrong token in `syntax.error` with a wavy underline 1 dp in `error`; the message is the tooltip and the accessible description of the line, never a modal | [[Tooltip]] |
| Read-only | no caret, selection and copy work, the gutter works | [[Text Field]] read-only |
| Disabled | text, gutter and band at 38 percent of `on_surface`; no focus | [[State Layers]] |

The caret line band never hides or reduces the contrast of the text: every syntax role keeps at least 4.5:1 on it (see Dark and light).

## Tokens used

- Colors: roles in the State table and the syntax roles of the Dark and light section ([[Color Roles]], Tesserae extensions).
- Type: a monospace family at the body role of the density: `body_large` 16/24 at default, `body_medium` 14/20 at compact, `body_dense` 13/18 at dense; the line height is the row height. The family is the engine's monospace font (`tre`, Hack in the bundled faces #needs-verification); numbers in the gutter use the same size ([[Typography]], [[ADR-0029 Desktop density and type scale]]).
- Shape: the folded marker corner 4 dp (`shape.extra_small`); the editor corner follows the [[Text Field]].
- Spacing and density: [[Spacing and Density]].

## Sizing and density

| Measure | default | compact | dense |
|---|---|---|---|
| Row height (line height) | 24 | 20 | 18 |
| Line number text | 16/24 | 14/20 | 13/18 |
| Fold column width | 20 | 16 | 16 |
| Gutter padding left and right | 8 | 8 | 4 |
| Gutter width, 3 digit numbers | 8 + 3 x 10 + 20 + 8 = 66 | 8 + 3 x 8 + 16 + 8 = 56 | 4 + 3 x 8 + 16 + 4 = 48 |
| Caret | 2 wide, row height high | same | same |
| Indent guide | 1 | 1 | 1 |

The gutter is as wide as the largest line number needs and at least 3 digits wide; it grows by one digit width at 1000 lines and never changes while the person scrolls within the same digit count. Digit widths (10 and 8 dp) assume a monospace advance of 0.6 em, rounded #needs-verification-as-design-choice. The fold arrow box is the fold column wide and one row high, so its hit area is at least 16 by 18 dp; the whole gutter row is also a target (a press selects the line), and no two hit areas overlap. The row is at least 24 dp high at default; at dense 18 dp rows rely on the equivalent keyboard control for folding (Ctrl+Shift+[ and ]) as the tree rows of [[Spacing and Density]] do for their chevrons #needs-verification.

## Dimensions and defaults

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| editor | height | - | N/A: the owner sets the size; the editor fills its zone and scrolls | N/A: as in Default | N/A: as in Default | [[Config App Layout]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| editor | min width | - | 240 | 240 | 240 | design choice, [[ADR-0029 Desktop density and type scale]] (gutter, 8 characters and the scrollbar) #needs-verification-as-design-choice | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| editor | min height | `density.row_height` | 40 | 32 | 24 | [[Spacing and Density]] (one row at least) | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (min_height) |
| editor | padding | `space.0` | 0 8 0 0 | 0 8 0 0 | 0 4 0 0 | design choice, [[ADR-0029 Desktop density and type scale]] (the gutter pads itself; the text area keeps 8 dp, 4 at dense, to the right edge) | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| editor | margin | - | N/A: the parent zone places the editor | N/A: as in Default | N/A: as in Default | [[Config App Layout]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (margin) |
| editor | gap | - | N/A: the gutter and the text area touch | N/A: as in Default | N/A: as in Default | [[Text Editor]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| editor | border width | - | 1 (2 when focused) | 1 (2 when focused) | 1 (2 when focused) | [[Text Field]] outlined container | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| editor | border color | `outline` | `outline` (`primary` when focused) | `outline` (`primary` when focused) | `outline` (`primary` when focused) | [[Text Field]], [[Color Roles]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| editor | corner radius | `shape.extra_small` | 4 | 4 | 4 | [[Shape]], [[Text Field]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| editor | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (shadows) |
| text | font | `density.font_body` | 16/24/400/0.5 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (monospace family; tracking 0 in a monospace face) | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| gutter | min width | - | 66 | 56 | 48 | [[Code Editor]] Sizing and density (3 digit numbers), design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| gutter | padding | `density.row_padding_x` | 0 8 0 8 | 0 8 0 8 | 0 4 0 4 | [[Spacing and Density]], design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| gutter | gap | `space.0` | 0 | 0 | 0 | design choice, [[ADR-0029 Desktop density and type scale]] (numbers and the fold column abut) | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| line number | font | `density.font_body` | 16/24/400/0.5 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]], same size as the text | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, line_height) |
| fold arrow | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[Iconography]] (`chevron-down`, `chevron-right` of the tess-ui icon set #needs-verification), glyph 16 dp inside the fold column | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (width, height of the svg node) |
| fold arrow | height | `density.row_height` | 40 | 32 | 24 | [[Spacing and Density]] (box height equals the row height: 24, 20, 18 here) #needs-verification-as-design-choice | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| folded marker | padding | `space.1` | 0 4 0 4 | 0 4 0 4 | 0 2 0 2 | design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| folded marker | corner radius | `shape.extra_small` | 4 | 4 | 4 | [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| caret line band | border width | - | 0 (1 above and below in High_Contrast) | 0 (1 above and below in High_Contrast) | 0 (1 above and below in High_Contrast) | design choice, [[ADR-0029 Desktop density and type scale]]; the High_Contrast lines are `outline` | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| caret | min width | - | 2 | 2 | 2 | [[Text Field]] caret, design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| indent guide | border width | - | 1 | 1 | 1 | design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| indent guide | border color | `outline_variant` | `outline_variant` | `outline_variant` | `outline_variant` | [[Color Roles]] (decorative, below 3:1 by design; the active guide uses `outline`) | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |

## Layout and overflow

- Rows are one text line high; the gutter and the text area share the row grid, so a line number is on the same baseline as its line. Line numbers follow logical lines (the lines of the text, counted from 1), never the wrapped rows: with `Wrap: WORD` the number and the fold arrow sit on the first visual row of a line and the continuation rows have none, and the next line has the next number.
- Long lines (`Wrap: NONE`): the text area scrolls sideways with a horizontal bar and the gutter stays; nothing wraps or truncates. The caret stays in view ([[Text Field]] rule).
- User choice: the editor itself only has the `Wrap` key; an application that edits text for the user offers it as a command "Word wrap" (a check item in its View menu, default off, so `Wrap: NONE`) that sets `Wrap` live, and keeps the choice in its settings ([[Config App Layout]] Menu map). Switching changes only the layout: caret, selection, undo history, fold state and the visibility of the caret line are kept.
- The text area never draws under the gutter and the gutter never overlaps the vertical scrollbar.
- Folding hides whole rows: the rows below move up and the vertical extent shrinks; the scroll position keeps the first visible line when a fold is above it.
- A tab character is drawn to the next tab stop: its width is the distance from its column to the next multiple of `Tab_Size` columns, never a fixed width (section Editing standards, AC-CED-43).

## Behavior

Folding (language TDL):

- A foldable block starts at a line whose last significant character is `{` (comments and quoted strings ignored), which is the line of `Name {`, and ends at the line with its matching `}`. A block is foldable when at least one line lies between those two lines. `Shell { }`, `Monitor { }` and `Children { }` are examples. A block opened and closed on one line, or with nothing between, has no fold arrow. A block with an unmatched brace has none either (the error token is marked instead).
- Folding hides the lines after the first line up to, and not including, the closing line; the first line gets the folded marker `...` (a space and three full stops) after its text and the closing line stays visible, as in the common editors. Unfolding shows them again. Nested folds keep their own state: unfolding an outer block leaves inner folded blocks folded.
- Pointer: a press on a fold arrow toggles that block; a press on the folded marker unfolds it; a press on the text of a folded line only places the caret.
- Fold state is a view state: it is not written to the file, it is kept while the file stays open in the editor and it is dropped when another file opens.
- The caret never rests on a hidden line. Moving Down from a folded line goes to the closing line; a Problems row, a find result or a go-to-line that targets a hidden line unfolds the blocks that hide it, then places the caret ([[Config App Layout]] AC-CFG-6). Typing at a folded first line edits that line only. A selection that spans a folded block includes the hidden text in cut, copy and delete.
- An edit that changes the block structure (a brace added or removed) recomputes the ranges: a fold whose block no longer exists is dropped; a fold whose block still starts on its line stays.

Gutter:

- A press on a line number selects the whole line (with its line end); Shift extends to the pressed line; a press-drag from a number selects lines; a press on the empty part of the fold column does nothing.
- Line numbers count real lines from 1; a hidden line keeps its number, so the visible numbers jump over folded ones.

Mouse cursor:

- Over the text area, the I-beam (text) cursor, also over empty space to the right of a line and below the last line; over the line numbers and the empty fold column the default arrow; over a fold arrow and over the folded marker the pointer (hand); over a scrollbar the default arrow ([[Scrollbar and Scroll Container]]). Over a selected text that can be dragged the arrow is not used: the I-beam stays in v1.
- While the editor is disabled the cursor is the default arrow.

Caret:

- The caret blinks while the editor has keyboard focus: visible for 530 ms, hidden for 530 ms, repeating. It is drawn solid (no blink) while the editor is not focused (no caret is drawn) and, under reduced motion ([[14 Accessibility Basics#Reduced motion|Reduced Motion]]), it is drawn solid and does not blink at all. Every key press, caret move and mouse press that moves the caret restarts the cycle with the caret visible. The caret does not blink during an active selection drag.
- A read-only editor draws no caret.

Keyboard (the editing and navigation keys of the section Editing standards replace the keys of the [[Text Editor]] where both define one; the folding keys are):

| Keys | Result |
|---|---|
| Ctrl+Shift+[ | fold the innermost open block that contains the caret line (the block that starts on the caret line when it has one) |
| Ctrl+Shift+] | unfold the folded block that starts on the caret line, else the innermost folded block that contains it |
| Ctrl+G | go to line (optional; a small popup with one number field; Enter goes, Escape closes) |
| Tab | indents (AC-CED-43, AC-CED-44); it does not leave the editor. F6 and Shift+F6 and the shortcuts of [[Config App Layout]] are the ways out (AC-CED-56). |
| Ctrl+M | toggles the mode "Tab moves focus": while it is on, Tab and Shift+Tab move focus out of the editor like in any other control and do not indent; the mode is off when the editor gets focus for the first time and again after a restart, and it is a state of the editor view, not a saved setting (AC-CED-57) |

Ctrl+Shift+[ and Ctrl+Shift+] work with the editor focused, are shown in the Edit menu entries "Fold block" and "Unfold block" when the application has them ([[Menu Bar]]), and are the keyboard equivalent of the fold arrows. Fold all and unfold all are not in v1.

Highlight, guides and brackets:

- The caret line band follows the caret on every move and edit within one frame; with a selection that spans lines the band is not drawn (the selection is the highlight) #needs-verification-as-design-choice.
- Indent guides (`Indent_Guides` true): one guide per indent level of the nesting of `{ }` blocks, from the line after a block's first line to the line before its closing line, in `outline_variant`; the guide of the block that contains the caret is drawn in `outline`. Optional: a project may turn them off.
- Bracket-pair colors (`Bracket_Colors`, default false, optional): the braces of nested blocks cycle through three colors by depth: `syntax.number`, `syntax.constant` and `syntax.block` in that order, instead of `syntax.punctuation`; the pair matching the brace next to the caret gets a 1 dp `outline` box around both. Both are optional extras; the contrast rule holds for the colors used.

## Editing standards

Source of this section: the owner's standards guide for code editors (owner, 2026-12-06, relayed by bot:Orchestrator; section numbers 1 to 6 are the guide's). The guide becomes the standard for the Tesserae code editor. Linux with KDE is the only platform now ([[ADR-0031 Platform scope, Linux only until the frameworks are stable]]): the guide also lists macOS shortcuts (Option and Command variants); they are kept in the guide and are deferred here, not specified. Each rule below is an acceptance criterion with a phase tag: P1 (sections 2 and 3, delete word and delete line, selection state in undo, the first click after a file loads), P2 (section 1, the line operations of section 4, line copy, line endings), P3 (section 5, toggle comment, jump to bracket, bracket block expansion), P4 (multi-cursor and its clipboard).

Every navigation command of the movement table also extends the selection when Shift is held (AC-CED-27).

Ownership (decision of bot:Orchestrator, delegated by the owner, 2026-12-06):

| Owner | What | Keys and ACs |
|---|---|---|
| Engine (tre, `text_input`, a code mode or properties) | pure text mechanics: grapheme caret movement, word and subword boundaries by token class, word and line deletion, smart Home, sticky goal column, page keys, direction-aware collapse, Shift+click, double, triple and quadruple click and drag by word or line, gutter click support, undo coalescing with the selection before and after, line ending normalization, line cut and copy, move, duplicate, insert and delete line, Tab and Shift+Tab, soft and hard tabs with tab stops, smart Backspace, auto-indent on Enter, multi-cursor | AC-CED-23 to AC-CED-27, AC-CED-29 to AC-CED-41, AC-CED-43 to AC-CED-46, AC-CED-51 to AC-CED-54 |
| Toolkit (tess-ui), on two engine APIs | the parts that need the syntax of the document: toggle line comment (TDL `#`), auto-close, overtype, pair deletion, selection wrapping, bracket block expansion, jump to bracket | AC-CED-28, AC-CED-42, AC-CED-47 to AC-CED-50 |
| Engine, first, for the toolkit | (a) a cancellable key and text hook: the handler of a key or an inserted text can mark the event handled; (b) a range edit API: replace a range with undo grouping, set the selection, from Python | the shape is designed by tess-re and reported before building |

Settings. The element keys are `Tab_Size`, `Insert_Spaces`, `Auto_Close_Pairs` and `Wrap` (see Anatomy); an application that edits text for a person stores them with its other settings and offers them to the person. Decided (owner, 2026-12-06, relayed by bot:Orchestrator): the configuration application offers `Wrap` as the Word wrap command and the other three in a View, Editor submenu next to it (Tab size, Indent using spaces, Auto-close brackets), all persisted like Word wrap ([[Config App Layout]] AC-CFG-16, AC-CFG-17). Everything else in this section is not configurable. Subword navigation has no default key; the binding is optional (a project may bind it).

### Movement (guide section 2)

| Command | Keys (Linux, KDE) | Rule |
|---|---|---|
| Character left and right | Left, Right | one grapheme cluster (an emoji or a letter with a combining mark never splits); at a line start or end the caret wraps to the neighboring line |
| Word left and right | Ctrl+Left, Ctrl+Right | Right skips whitespace and stops at the end of the next token run; Left skips whitespace and stops at the start of the previous token run; the runs are an identifier (letters, digits, underscore), a run of punctuation characters, and whitespace (decided, owner, 2026-12-06) |
| Subword | optional binding | stops inside camelCase and snake_case: `my`, `Var`, `Name` |
| Smart Home | Home | first press: the first character that is not whitespace; again: column 0; each press toggles between the two; at column 0 of a line with no indentation it stays |
| Line end | End | immediately before the line break |
| Up and Down | Up, Down | sticky goal column: the widest column reached by horizontal movement or a click is kept through shorter and empty lines until a horizontal move or an edit resets it |
| Page Up and Page Down | Page Up, Page Down | scroll by one viewport and keep the caret at the same screen row |
| Document start and end | Ctrl+Home, Ctrl+End | line 1 column 0; the last line end |
| Jump to bracket | Ctrl+Shift+\ | from an opening bracket `( [ {` to its match and back; with no bracket at or before the caret nothing happens; strings and comments are ignored (toolkit) |

Folded lines are skipped by Up, Down and the page keys (the caret never rests on a hidden line, Behavior above).

### Selection and mouse (guide section 3)

- A selection is an anchor and a head; the caret is at the head.
- Left with a selection and no Shift collapses to the smaller end; Right collapses to the larger end; neither moves further.
- A press snaps to the nearest character boundary by the midpoint of each glyph; a press past the end of a line goes to the end of that line; a press below the last line goes to the end of the text.
- Double click selects the word or the whitespace run under the pointer (the token runs of Word left and right); dragging after it grows by whole words. Triple click selects the line with its line break; dragging grows by whole lines. Quadruple click and Ctrl+A select the whole text. Shift+click keeps the anchor and moves the head to the pressed offset (also from the keyboard selection). The press on a line number selects its line and dragging over numbers selects whole lines (Behavior, Gutter).
- The first press after a file has loaded, or another file has opened, places the caret and gives the editor focus like any other press (no earlier click or key is needed).
- Multi-cursor (P4): Alt+click adds a caret, and Ctrl+click is a second binding that does the same (KWin may take Alt+click for moving windows on the person's desktop, #needs-verification; the Ctrl+click binding is the owner's decision of 2026-12-06 for that case); Ctrl+Alt+Up and Ctrl+Alt+Down add one on the line above or below; Ctrl+D selects the word under an empty caret, or adds the next occurrence of the selected text; Escape collapses to the primary caret. After every move or edit the selections are sorted and overlapping or touching ones are merged, so no two carets share an offset.

### Editing and lines (guide section 4)

| Action | Keys | Rule |
|---|---|---|
| Delete character | Backspace, Delete | one grapheme cluster back or forward; a non-empty selection is deleted instead |
| Delete word | Ctrl+Backspace, Ctrl+Delete | back or forward to the token boundary of Word left and right |
| Delete line | Ctrl+Shift+K | removes the whole line with its break; the clipboard is untouched |
| Cut and copy with no selection | Ctrl+X, Ctrl+C | act on the whole current line and mark the clipboard entry as a line copy; pasting a line copy inserts it as a full line above the caret line; pasting it with a selection replaces the selection as plain text |
| Move line | Alt+Up, Alt+Down | swaps the caret line, or every line a selection touches, with the line above or below; the selection is kept on the same text |
| Duplicate line | Shift+Alt+Up, Shift+Alt+Down | copies the line or the selected lines above or below |
| Insert line below | Ctrl+Enter | a new auto-indented line below, caret there, from any column |
| Insert line above | Ctrl+Shift+Enter | a new auto-indented line above, caret there |
| Toggle line comment | Ctrl+/ | comments or uncomments the line or all selected lines with `#` at the smallest shared indentation (toolkit) |

Alt+Up and Alt+Down also belong to Move block up and Move down of the Structure menu ([[Config App Layout]] Menu map). Decided (owner, 2026-12-06): the focused panel decides. With the Editor focused they move lines; with the Structure panel focused they are the block commands ([[Config App Layout]] AC-CFG-18).

### Indentation and whitespace (guide section 1)

- `Insert_Spaces` true: Tab inserts spaces up to the next multiple of `Tab_Size` (at column 1 with a size of 4 it inserts 3); false: Tab inserts a tab character, drawn to the next tab stop.
- Tab with a selection that spans lines adds one indent level to every touched line and keeps the selection; Shift+Tab removes up to one level of leading whitespace from the line or every touched line, wherever the caret is on it.
- Backspace with only spaces between the line start and the caret (soft tabs) deletes back to the previous tab stop.
- Enter copies the leading whitespace of the line; when the line ends in `{`, `[` or `(` it adds one level. Enter between a bracket pair `{|}` puts the opener on its line, the caret one level deeper on the next line, and the closer on a third line at the first line's indentation (toolkit).

### Auto-closing pairs (guide section 5; toolkit; `Auto_Close_Pairs` true)

- Typing `(`, `[`, `{`, a double quote, an apostrophe or a backtick inserts the pair with the caret between; a quote is not paired directly after a letter or digit (`don't`).
- Typing the closing character directly before the same auto-closed character moves past it instead of inserting a second one.
- Backspace inside an empty auto-closed pair deletes both characters.
- With a selection the typed opener wraps the selected text and keeps the inner text selected.

### Undo, clipboard and line endings (guide section 6)

- Continuous typing is one undo step. A new step begins at a space or a line break, at a caret move by key or pointer, when a deletion changes direction (Backspace to Delete or back), and after a pause of 400 ms between key presses (decided, owner, 2026-12-06).
- Every undo and redo step stores the selection before and after the change and restores it.
- Multi-cursor clipboard (P4): copying with N carets joins the N texts with a line feed; pasting N lines into N carets puts line i at caret i; any other count pastes the whole text at every caret.
- Incoming text is normalized to line feeds, so a caret index never falls between a carriage return and a line feed; the file keeps the line ending it was loaded with (LF or CRLF) when saved. A new file uses LF.

## Syntax roles (TDL)

TDL has the lexical kinds Word, String, Number, Percent, Call, List, Slot and Template and the punctuation `---`, `#`, `{ }`, `:`, `[ ]`, `,` and `<| |>` ([[Color Roles]] names the roles; the language is defined in the Tesserae Shell vault, `shell-vault:41 TDL Reference/TDL Language.md`, read for this note, not re-checked in the parser #needs-verification).

| Role | Applies to | Examples |
|---|---|---|
| `syntax.block` | the Word before `{`: a block name; the `TDL`, `Name` and version lines of the head stay `syntax.key` | `Shell`, `Monitor`, `Children`, `Rule` |
| `syntax.key` | the Word before `:` | `Name`, `Corner_Radius`, `Exclusive_Zone` |
| `syntax.string` | a quoted String, and an unquoted Word value that is a style token or free text | `"Battery"`, `$color.on_surface` |
| `syntax.number` | a Number or a Percent, including the digits of a Length | `16`, `0.9`, `50%` |
| `syntax.constant` | `true`, `false`, `null`, an upper-case Enum word and the name of a Call | `true`, `LEFT`, `EXPAND`, `rgba` |
| `syntax.comment` | from `#` to the end of the line; the `---` head lines are `syntax.punctuation` | `# a comment` |
| `syntax.punctuation` | `{ } [ ] : , ---` and the delimiters of a Slot `<|` and `|>` | `<|`, `|>` |
| `syntax.error` | a token the reader cannot parse: an unterminated string, a stray `}`, an unclosed `{` at its line | |
| `syntax.keyword` | the words `If`, `Else`, `For`, `In` and `Key` of the control blocks | `For`, `In`, `Key` |
| `syntax.expression` | the text inside a Slot `<| |>`, distinct from a String; the expression language itself is not parsed further in v1 | `battery.percent`, `a + 1` |
| default text (`on_surface`) | identifiers (such as the loop variable after `For`), the unquoted text of a Template and function names in an expression | `item` |

A token has one role; roles never change the font weight or style (no italic, no bold) so the text keeps its width and alignment in a monospace grid. Color is not the only cue for structure: the nesting is also the indentation and the fold arrows, and an error is also the wavy underline and the Problems list ([[14 Accessibility Basics]], WCAG 1.4.1).

## Tooltip and overlay behavior

No tooltip on the editor. A syntax error token shows a tooltip with its message after 500 ms and on keyboard focus of the caret line ([[Tooltip]]); the fold arrow shows none (it has an accessible name instead). Go to line opens a [[Popup]] anchored under the top edge of the editor.

## Motion

The caret blink is described above; folding changes the layout in one frame with no animation; reduced motion changes nothing else here ([[14 Accessibility Basics#Reduced motion|Reduced Motion]]).

## Accessibility

- The editor is one multi-line `textbox` named by its label ("Editor") with the text as its value; the gutter, the line numbers, the indent guides, the band and the syntax colors are not separate accessibility nodes, so a screen reader reads the text and not the numbers. Line numbers are hidden from reading by default; the caret position (line and column) is exposed as the node's description, updated on caret move, not announced as a live region #needs-verification (screen reader support unchecked).
- Fold state: each fold arrow is a node with role `button`, the name `Fold block` or `Unfold block` followed by the block name and its line count (for example `Fold Children, 3 lines`) and `expanded` true or false. The arrows are not Tab stops; the keys above are the keyboard path, and the Edit menu entries exist where the application has a menu bar. A folded block is read with its hidden text only when the caret enters it (it unfolds).
- A syntax error is the description of its line ("Error: unclosed brace") and a polite announcement when the caret reaches the line, not on every keystroke.
- Keys: Tab leaves the editor (WCAG 2.1.2); F6 and Shift+F6 leave it too ([[Keyboard Navigation]]).
- Contrast: every syntax role 4.5:1 against `surface` and against the caret line band in the three schemes; `on_surface_variant` numbers 4.5:1; the caret 3:1; indent guides are decorative.
- Target size: fold arrow boxes and the gutter rows at least 16 by 18 dp, with the keyboard equivalent as the justification below 24 dp ([[ADR-0032 Resize handle hit region of 4 px]] argues the same for resize handles) #needs-verification.

## Dark and light

The editor follows the scheme ([[Theme Following the System]]). The syntax roles are Tesserae color extensions with a value per scheme (Color Roles, Tesserae extensions). The values below are design choices #needs-verification-as-design-choice; the ratios were computed with the WCAG formula from the hex values and the shell `surface` and `surface_raised` values, not measured on a render.

| Role | Dark | Light | High_Contrast | Ratio dark | Ratio light | Ratio high |
|---|---|---|---|---|---|---|
| `syntax.block` | #7FB6E8 | #1F5F99 | #8CC4F2 | 8.37 | 6.19 | 11.29 |
| `syntax.key` | #E4A0B8 | #A3365F | #FFB3D0 | 8.59 | 6.01 | 12.61 |
| `syntax.string` | #8CCB9A | #2E6B34 | #8CCB9A | 9.54 | 5.98 | 11.12 |
| `syntax.number` | #E6BB6A | #8A5A00 | #FFD27F | 10.02 | 5.51 | 14.78 |
| `syntax.constant` | #C3A6F0 | #6A3FB0 | #D9C2FF | 8.60 | 6.62 | 13.11 |
| `syntax.comment` | #8E9EB0 | #56646F | #C0C8D0 | 6.58 | 5.66 | 12.41 |
| `syntax.punctuation` | #B4C0CD | #3E4C59 | #FFFFFF | 9.74 | 8.20 | 21.00 |
| `syntax.error` | #F2958C | #B3261E | #F2958C | 8.11 | 6.08 | 9.45 |
| `syntax.keyword` | #F0A27A | #A0480F | #FFB38A | 8.71 | 5.70 | 12.07 |
| `syntax.expression` | #7FD0D0 | #0B6E6E | #8FE3E3 | 10.15 | 5.63 | 14.26 |

The ratios are against the shell `surface` (#12171D dark, #F4F7FA light, #000000 High_Contrast), the editor background. Against the caret line band (`surface_raised`: #1B222B in dark, #FFFFFF in light) the lowest ratios are 5.85 in dark (`syntax.comment`) and 5.93 in light (`syntax.number`); in High_Contrast the band is not drawn as a fill, so the ratios above hold. The line numbers in `on_surface_variant` (shell `on_surface_muted`) measure 7.96 dark and 6.70 light on `surface`, and 7.08 and 7.20 on the band; the caret in `primary` measures 5.76 dark and 5.29 light on `surface`. `syntax.string`, `syntax.number` and `syntax.error` reuse the values of the shell `success`, `warning` and `error` in Dark and Light. Status colors are not used for state here: they mark syntax classes, and the cue for an error is the underline.

## Defaults

| Setting | Default |
|---|---|
| `Language` | `NONE` (the config application sets `TDL`) |
| `Line_Numbers`, `Folding`, `Highlight_Current_Line`, `Indent_Guides` | true |
| `Bracket_Colors` | false |
| `Wrap` | `NONE` |
| `Tab_Size` | 2 (the TDL files of the configuration application are indented by 2 spaces, read in `Main_View.tdl` at `origin/main`) |
| `Insert_Spaces`, `Auto_Close_Pairs` | true |
| Caret blink | 530 ms on, 530 ms off, none under reduced motion |
| Level | the application level (compact in the config application) |

## Acceptance criteria

- [ ] AC-CED-1 (geometry check, gutter): at default, compact and dense the row height is 24, 20 and 18 dp; the gutter is 66, 56 and 48 dp wide for a file of 99 lines and one digit wider at 1000 lines; the numbers are right-aligned to the fold column and share the baseline of their lines within 0.5 dp. Pass: rectangles and baselines equal at scale 1.0 and 2.0.
- [ ] AC-CED-2 (scripted input, line numbers): a 7 line TDL text shows 1 to 7; folding lines 3 to 4 leaves the numbers 1, 2, 3, 5, 6, 7 visible; the gutter does not scroll sideways with `Wrap: NONE` and a 300 character line. Pass: visible numbers and gutter offset equal.
- [ ] AC-CED-3 (scripted input, fold ranges): for the text `Shell {`, `Monitor {`, `Children {`, `Label: a`, `}`, `}`, `}` the lines 1 to 3 have fold arrows and the others none; for `Shell { }` on one line and for `A {` directly followed by `}` there is no arrow; a text with an unclosed `{` has no arrow for it and the line shows `syntax.error`. Pass: arrows per line equal.
- [ ] AC-CED-4 (scripted input, fold and unfold): pressing the arrow of line 3 folds it: the first line shows the marker `...`, the hidden line takes no room, the closing line stays; pressing the folded marker unfolds it; folding line 2 then unfolding it leaves line 3 folded. Pass: visible lines and arrow states after each step.
- [ ] AC-CED-5 (scripted input, keys): with the caret on line 3 Ctrl+Shift+[ folds that block; Ctrl+Shift+] unfolds it; with the caret on a line inside a block, Ctrl+Shift+[ folds the innermost open block that contains it; Home, End, Page Up and Page Down act as in the [[Text Editor]]. Pass: fold state after each key.
- [ ] AC-CED-6 (scripted input, caret and hidden lines): with line 4 hidden, Down from the folded line 3 puts the caret on line 5; a Problems row for line 4 unfolds the block and places the caret on line 4; a selection from line 2 to line 5 copies the hidden text. Pass: caret line, fold state and clipboard text equal.
- [ ] AC-CED-7 (scripted input, gutter click): a press on the number 2 selects line 2 with its line end; Shift plus a press on number 4 selects lines 2 to 4; a press on the empty fold column changes nothing. Pass: selection ranges equal.
- [ ] AC-CED-8 (pixel check, caret line): with the caret on line 5 the band spans the full width of the text area and the gutter row of line 5 in `surface_container`; moving the caret to line 6 moves it in the same frame; in High_Contrast no fill is drawn and a 1 dp `outline` line is drawn above and below; with `Highlight_Current_Line` false nothing is drawn. Pass: pixels within 2 channel values.
- [ ] AC-CED-9 (scripted input, cursor): the cursor name over text, over empty space right of a line and below the last line is `text`; over a line number and the empty fold column `default`; over a fold arrow and the folded marker `pointer`; over a scrollbar `default`; a disabled editor shows `default` everywhere. Pass: cursor name at each probe point.
- [ ] AC-CED-10 (scripted input, caret blink): with a fake clock the focused editor draws the caret at 0 ms, hides it at 530 ms, draws it at 1060 ms; a key press at 700 ms draws it and the next hide is at 1230 ms; an unfocused editor draws no caret; with reduced motion the caret is drawn at every instant and no timer runs. Pass: caret visibility at each instant.
- [ ] AC-CED-11 (token test, syntax roles): the TDL text `Shell { Name: "a", Size: 16, Dock: LEFT, Wide: true, Text: <| a + 1 |>  # c }` and `For item In <| items |> Key <| item.id |> { }` classify `Shell` as `syntax.block`; `Name`, `Size`, `Dock`, `Wide`, `Text` as `syntax.key`; `For`, `In`, `Key` as `syntax.keyword`; `"a"` as `syntax.string`; `16` as `syntax.number`; `LEFT` and `true` as `syntax.constant`; `a + 1`, `items` and `item.id` (the text inside a slot) as `syntax.expression`; the comment as `syntax.comment`; braces, colons, commas and the slot delimiters `<|` and `|>` as `syntax.punctuation`; an unterminated string as `syntax.error`; the identifier `item` after `For` and unquoted text in a Template in the default text color. Pass: role per token equal.
- [ ] AC-CED-12 (contrast script): each syntax role against `surface` and against the caret line band in Light, Dark and High_Contrast is at least 4.5:1; the numbers in `on_surface_variant` at least 4.5:1. Pass: all pairs at or above the limit (the values of the Dark and light table).
- [ ] AC-CED-13 (review, no font change): no syntax role changes the font weight, style or size; the text of a line has the same width with and without colors. Pass: measured widths equal.
- [ ] AC-CED-14 (scripted input, indent guides): with `Indent_Guides` true a block of depth 3 shows three guides from its second line to the line before its closing line; the guide of the block that contains the caret is `outline`, the others `outline_variant`; with the key false none is drawn. Pass: guide count and roles.
- [ ] AC-CED-15 (scripted input, bracket colors): with `Bracket_Colors` true the braces of depth 1, 2, 3 and 4 use `syntax.number`, `syntax.constant`, `syntax.block` and `syntax.number`; with it false all use `syntax.punctuation`; the pair of the brace at the caret is boxed in both cases only when the key is true. Pass: roles per brace.
- [ ] AC-CED-16 (AT tree assertion): the editor is one `textbox` with the label as name and the text as value; the gutter and its numbers are not in the accessibility tree; each fold arrow is a `button` named `Fold Children, 3 lines` or `Unfold Children, 3 lines` with `expanded` equal to the state; the arrows are not Tab stops. Pass: property equality for a 7 line text.
- [ ] AC-CED-17 (scripted input, keyboard trap): Tab leaves the editor to the next stop, Shift+Tab to the previous, and F6 moves to the next pane; no key sequence is required to leave. Pass: focus owner after each key.
- [ ] AC-CED-18 (scripted input, error tooltip): an unclosed `{` shows a wavy underline in `error` on its line; hovering it for 500 ms shows one tooltip with the message and the caret reaching that line sets the line description; no modal and no toast appear. Pass: underline pixels, tooltip count, layer count 0.
- [ ] AC-CED-19 (scripted input, fold state lifetime): fold a block, edit another line, fold state stays; delete the block's opening brace, the fold is dropped; open another file, the folds of the first file are dropped; the file text on disk is unchanged by folding. Pass: fold state and file bytes.
- [ ] AC-CED-20 (geometry check, wrap and numbers): with `Wrap: WORD` a 200 character line wraps into several rows; the line number and the fold arrow are on the first row only, the wrapped continuation rows have none; the next line carries the next logical number (a text of 3 lines of which the second wraps to 3 rows shows 1, 2, 3 at rows 1, 2 and 5); the caret line band covers all rows of the line. Pass: rows per line, numbers and band height.
- [ ] AC-CED-21 (review): the editor uses roles for every color (no hex literal in the stylesheet) except the syntax role values, which are theme entries; the module or view file sets no size that a density token provides. Pass: reviewer finds none.
- [ ] AC-CED-22 (scripted input, user wrap toggle): the host's Word wrap command sets `Wrap` to `WORD` and back to `NONE` live, without a restart or a reload of the file; after each switch the same text keeps its caret and selection, the folds keep their state, the gutter numbers are the logical numbers of AC-CED-20, the caret line band covers all rows of the caret line, and the horizontal scrollbar exists only with `Wrap: NONE` (absent from the tree and the layout, not hidden) while the vertical scrollbar stays. Pass: caret, selection, fold state, numbers, band height and scrollbar presence equal after each switch.
- [ ] AC-CED-23 (P1, scripted input, characters): in the text `a`, the code point U+1F600 (an emoji outside the Basic Multilingual Plane), `e` and U+0301 (a combining acute) Right moves 1, 2, then 3 graphemes and never stops inside the emoji or between `e` and its mark; Left from a line start goes to the end of the line above and Right from a line end to the start of the next. Pass: caret offsets equal.
- [ ] AC-CED-24 (P1, scripted input, words): in `foo_bar === (x)  y` Ctrl+Right from the start stops at the end of `foo_bar`, of `===`, of `(`, of `x`, of `)`, of `y`; Ctrl+Left from the end stops at the start of `y`, `)`, `x`, `(`, `===`, `foo_bar`; whitespace runs are skipped. Pass: offsets equal.
- [ ] AC-CED-25 (P1, scripted input, Home and End): on the line `    x` Home from the end goes to column 4, Home again to column 0, Home again to column 4; End goes to the end; on a line with no indentation Home goes to column 0 and stays. Pass: columns equal.
- [ ] AC-CED-26 (P1, scripted input, vertical): from column 40 of a 60 character line, Down through an empty line to a 50 character line puts the caret at column 40 again; a Left press resets the goal; Page Down keeps the caret on the same screen row and scrolls by the viewport height; Ctrl+Home and Ctrl+End go to the document start and end. Pass: line, column and screen row equal.
- [ ] AC-CED-27 (P1, scripted input, Shift with movement): every key of the movement table with Shift held keeps the anchor and moves the head to the place the key without Shift goes to; Shift+Home from an indented caret selects to the first non-whitespace character. Pass: anchor and head per key equal.
- [ ] AC-CED-28 (P3, scripted input, jump to bracket): in `a { b ( c ) } "}"` Ctrl+Shift+\ with the caret on the opening `{` goes to its matching `}` and, pressed again there, back to the `{`; on `(` it goes to its `)`; the `}` inside the quoted string is ignored; with no bracket at the caret nothing moves. Pass: caret offsets equal.
- [ ] AC-CED-29 (P1, scripted input, collapse): with the selection head left of the anchor, Left collapses to the head and Right to the anchor; with the head right of the anchor, Left collapses to the anchor and Right to the head; the caret does not move further; with Shift held the selection extends instead. Pass: caret offset and anchor equal.
- [ ] AC-CED-30 (P1, scripted input, hit-testing): a press on the left half of a glyph puts the caret before it and on the right half after it; a press right of a line's end goes to that line's end; a press below the last line goes to the text end; the first press after a file has loaded or another file has opened places the caret and focus at once, and a typed character then appears there. Pass: offset, focus owner and text equal.
- [ ] AC-CED-31 (P1, scripted input, multi-click): double click on `foo_bar` selects the whole word and on a whitespace run selects the run; double click then drag to the right grows the selection by whole words; triple click selects the line with its break and a drag grows it by lines; quadruple click and Ctrl+A select everything. Pass: selection ranges equal.
- [ ] AC-CED-32 (P1, scripted input, Shift+click): with the anchor at offset 10 and the head at 20, Shift+click at offset 5 gives anchor 10 and head 5; Shift+click with no selection extends from the caret. Pass: anchor and head equal.
- [ ] AC-CED-33 (P1, scripted input, gutter selection): a press on a line number selects that line with its break; a press-drag over three numbers selects those three lines; Shift+press extends from the anchor line to the pressed line; with a folded block among them the hidden text is included. Pass: selection ranges equal.
- [ ] AC-CED-34 (P4, scripted input, multi-cursor): Alt+click adds a caret and so does Ctrl+click (a second click on an existing caret removes it); Ctrl+Alt+Down clones the caret to the line below and Ctrl+Alt+Up to the line above (clamped at the ends); Ctrl+D with an empty caret selects the word and again adds the next occurrence, wrapping at the end of the text; Escape returns to the primary caret; typing and Backspace act at every caret. Pass: selection list equal after each step.
- [ ] AC-CED-35 (P4, scripted input, selection merging): two carets moved onto the same offset, or two selections that overlap or touch, become one after the move or edit; the list stays sorted by offset. Pass: selection list equal.
- [ ] AC-CED-36 (P1, scripted input, delete character and word): Backspace and Delete remove one grapheme cluster (the emoji of AC-CED-23 in one press); with a selection they remove the selection; Ctrl+Backspace and Ctrl+Delete remove back and forward to the boundaries of AC-CED-24, skipping a whitespace run first. Pass: text and caret equal.
- [ ] AC-CED-37 (P1, scripted input, delete line): Ctrl+Shift+K removes the caret line with its break (the last line removes the break before it), leaves the caret at the same column on the line that follows, and does not change the clipboard; with a multi-line selection it removes every touched line. Pass: text, caret and clipboard equal.
- [ ] AC-CED-38 (P2, scripted input, line copy): with no selection Ctrl+C then Ctrl+V on line 3 inserts a copy of line 3 as a new line above it and the caret keeps its column on the original line; Ctrl+X removes the line and puts it on the clipboard as a line copy; pasting a line copy over a selection pastes it as plain text; text copied from a selection is not a line copy. Pass: text, caret and clipboard flag equal.
- [ ] AC-CED-39 (P2, scripted input, move line): Alt+Down on line 2 swaps it with line 3 and the caret goes with it; with lines 2 to 4 selected Alt+Up moves those three lines above the old line 1, so they become lines 1 to 3, and the selection still covers the same text; at the first line Alt+Up and at the last line Alt+Down do nothing. Pass: text and selection equal.
- [ ] AC-CED-40 (P2, scripted input, duplicate line): Shift+Alt+Down on line 2 inserts a copy below and puts the caret on the copy; Shift+Alt+Up puts the copy above and the caret stays on the original; a selection of lines is duplicated as a block. Pass: text and selection equal.
- [ ] AC-CED-41 (P2, scripted input, insert line): Ctrl+Enter in the middle of an indented line adds a line below with the same indentation and puts the caret at its end, leaving the split line unchanged; Ctrl+Shift+Enter adds one above likewise. Pass: text and caret equal.
- [ ] AC-CED-42 (P3, scripted input, toggle comment): Ctrl+/ on `  a: 1` gives `  # a: 1`; on lines 1 to 3 with indentations 4, 2 and 4 it puts `# ` at column 2 of all three; applying it to a block whose non-blank lines are all commented removes one `# ` from each; blank lines stay blank; the selection is kept on the same text. Pass: text and selection equal.
- [ ] AC-CED-43 (P2, scripted input, tabs and tab stops): with `Insert_Spaces` true and `Tab_Size` 4, Tab at column 1 inserts 3 spaces and at column 4 inserts 4; with `Insert_Spaces` false Tab inserts one tab character, and `a`, tab, `b` draws `b` at column 4 while `abc`, tab, `b` also draws it at column 4 (a tab is drawn to the next stop, not a fixed width). Pass: text and glyph columns equal.
- [ ] AC-CED-44 (P2, scripted input, indent and outdent): with a selection that spans lines 2 to 4 Tab adds one level to each of the three lines and keeps the selection; Shift+Tab removes up to one level from each (a line with 1 space loses 1; a line with none is unchanged) wherever the caret is; Shift+Tab with no selection acts on the caret line. Pass: text and selection equal.
- [ ] AC-CED-45 (P2, scripted input, smart Backspace): with `Insert_Spaces` true, `Tab_Size` 4 and the caret after 8 spaces of leading whitespace, Backspace leaves 4 spaces, then 0; after 6 spaces it leaves 4; with text before the caret in the line, or with `Insert_Spaces` false, it deletes one character. Pass: text equal.
- [ ] AC-CED-46 (P2, scripted input, auto-indent): Enter at the end of `    a: 1` gives a new line with 4 spaces; Enter after `Block {` gives 4 spaces more than the line (one `Tab_Size` level); Enter after `x: [` and `f(` likewise; Enter in the middle of a line moves the rest to the new line with the indentation. Pass: text and caret equal.
- [ ] AC-CED-47 (P3, scripted input, bracket block expansion): Enter with the caret between `{` and `}` gives three lines: the opener line, a line one level deeper holding the caret, and the closer at the indentation of the first line; the same for `[]` and `()`. Pass: text and caret equal.
- [ ] AC-CED-48 (P3, scripted input, auto-close): with `Auto_Close_Pairs` true typing `(` gives `()` with the caret inside, likewise `[`, `{`, a double quote, an apostrophe and a backtick; typing an apostrophe right after `n` in `don` gives one apostrophe; with the key false nothing is inserted but the typed character. Pass: text and caret equal.
- [ ] AC-CED-49 (P3, scripted input, overtype and pair deletion): typing `(` then `)` leaves `()` with the caret after it (the `)` moved past the auto-inserted one, not a second one); typing `)` with the caret before a `)` that was not auto-inserted (loaded or pasted text) inserts one; Backspace inside `()` removes both; Backspace inside `(a)` removes only `a`. Pass: text and caret equal.
- [ ] AC-CED-50 (P3, scripted input, selection wrapping): with `abc` selected, typing `(` gives `(abc)` with `abc` still selected; typing a double quote then gives `"(abc)"` around the selection; with the key false typing `(` replaces the selection. Pass: text and selection equal.
- [ ] AC-CED-51 (P1, scripted input, undo grouping): typing `hello world` and pressing Ctrl+Z three times removes `world`, then the space, then `hello` (a new step begins at a space); an arrow key between two typed runs starts a new step; Backspace then Delete are two steps; typing, a pause of 450 ms and typing again are two steps. Pass: text after each undo equal.
- [ ] AC-CED-52 (P1, scripted input, undo selection): select `world` in `hello world`, type `x`, Ctrl+Z: the text is `hello world` with `world` selected again; Ctrl+Y: `hello x` with the caret after `x`; for a move-line step undo restores the selection of the moved lines. Pass: text, anchor and head equal.
- [ ] AC-CED-53 (P4, scripted input, multi-cursor clipboard): copying with 3 carets puts three texts joined by line feeds on the clipboard; pasting 3 lines into 3 carets puts line 1 at caret 1, line 2 at caret 2, line 3 at caret 3; pasting 2 lines into 3 carets pastes both lines at every caret. Pass: text equal.
- [ ] AC-CED-54 (P2, scripted input, line endings): a file with CRLF line breaks loads with every caret offset counting a break as one position (Right at a line end moves to the next line in one press); pasted text with CR or CRLF is stored with line feeds; saving writes CRLF back for a file that had it and LF for a file that had LF and for a new file. Pass: offsets and saved bytes equal.
- [ ] AC-CED-55 (P2, scripted input, settings): changing `Tab_Size`, `Insert_Spaces`, `Auto_Close_Pairs` or `Wrap` while the editor has a file takes effect at once with no reload (existing tab characters redraw to the new stops, the text is unchanged); the host keeps the last values across a restart. Pass: text bytes equal, drawn columns equal, values after a restart equal.
- [ ] AC-CED-56 (scripted input, no keyboard trap): with the mode "Tab moves focus" off, Tab in the editor indents and never moves focus; F6 moves focus out to the next panel and Shift+F6 back; the application's Go to menu entries move focus to the editor and away; the accessible description of the editor, or the menu entry that opens the shortcuts list when the application has one, names F6 and Ctrl+M as the ways out (WCAG 2.1.2). Pass: focus owner after each key equal.
- [ ] AC-CED-57 (scripted input, Tab moves focus): Ctrl+M turns the mode on: Tab then moves focus to the next control and Shift+Tab to the previous one with the text unchanged, and a status or accessible description names the mode; Ctrl+M again turns it off and Tab indents again (AC-CED-43); the mode is off on first focus and after a restart; Ctrl+M inserts no text. Pass: focus owner, text and mode after each key equal.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-ui | `tess-ui:src/tess_ui/code_gutter.py` (line numbers, current line band, fold arrows, fold chords, built by `ComposedView` from `Line_Numbers`, `Highlight_Current_Line`); `tess-ui:apps/shell_config/src/tess_shell_config/syntax.py` (TDL token colors, fold ranges); `tess-ui:apps/shell_config/src/tess_shell_config/Views/Main_View.tdl` (the Editor panel); tests `tess-ui:tests/test_code_gutter.py`, `tess-ui:tests/test_text_input_syntax_spans.py`, `tess-ui:tests/test_text_input_caret.py`, `tess-ui:apps/shell_config/tests/test_shell_config_syntax.py`, `tess-ui:apps/shell_config/tests/test_shell_config_wrap.py` | partly meets (read at `github/main`, not run). Built: gutter with numbers (wrapped line has one number), current line band via the engine's `current_line_fill`, fold arrows and Ctrl+Shift+[ and ] folding with the text unchanged and a stale fold dropped, syntax colors with a dark and a light variant, I-beam and blinking caret, the Word wrap command (View menu, Alt+Z, remembered). Tests name one AC only (AC-CED-22). A test name suggests coverage, asserts not read, for AC-CED-2, 3, 4, 5, 8, 10, 11, 19, 20, 22 (10 only as I-beam and blink at round 8); confirm each assert when CI runs. Failing or absent: AC-CED-9 (cursor over empty space unread), 12 (contrast script), 14 and 15 (no indent guides or bracket colors found), 18 (no error underline found); AC-CED-1, 6, 7, 13, 16, 17, 21 cannot be decided without running. Editing standards AC-CED-23 to 57: no tess-ui code or test found; only Alt+Up and Alt+Down exist, for the block tree in the config app. Counts for 1 to 22: 10 with a suggesting test name, 5 absent (9, 12, 14, 15, 18), 7 undecided (1, 6, 7, 13, 16, 17, 21); 23 to 57: 0 confirmed, 35 undecided #needs-verification |
| tess-shell | none | not applicable: element absent in tess-shell |
| tre | `tre:crates/engine-core/src/tree/text_editing.rs`, `tre:crates/engine-core/src/node.rs`, `tre:crates/engine-py/src/node_props.rs`, `tre:docs/reference/node.md` (`text_input`), read at `github/main` by symbol search | partly meets: `syntax_spans`, `folded_ranges`, `caret_blink`, `fold_marker`, `style_spans`, `current_line_fill`, `line_rect` and `text_scroll` exist in the engine sources, and tess-ui uses them. Word class motion (`word_start_after`, `word_start_before`) and Tab handling (`tab_navigates`) exist. No search hit for undo grouping, comment toggle, indent or dedent, auto-close, move or duplicate line, so AC-CED-23 to 57 are engine-unconfirmed #needs-verification (the audit requested from tess-re is not read) |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| A code editor with gutter, folding, syntax colors and a caret line band, which MD3 does not have | the configuration application edits TDL by hand; owner request 2026-12-06 | none (owner request relayed by bot:Orchestrator) |
| Syntax roles `syntax.block`, `key`, `keyword`, `string`, `number`, `constant`, `expression`, `comment`, `punctuation` and `error` as Tesserae color extensions | MD3 has no code colors; the roles keep 4.5:1 in the three schemes | [[ADR-0029 Desktop density and type scale]] |
| Fold arrow boxes 16 by 18 dp, below the 24 dp target, with the keyboard folding keys as the equivalent control | a gutter column cannot be 24 dp wide at the density of a code editor | [[ADR-0032 Resize handle hit region of 4 px]] (the same argument for resize handles) |

## Open questions

- A standalone Code Editor application (several files, a file tree, tabs of open files, find and replace, languages other than TDL) is planned once the Editor tab of the configuration application is stable (owner idea, 2026-12-07). It is not specified here. Open: whether the file tabs, find and the language list become component keys or stay in the host; to be decided when that application is designed. Until then the component keeps to the host-independent rule above, and the engine hooks and the range edit API of the Editing standards are checked against a host that is not TDL and has several files (request to tess-re and tess-ui).

## Sources

- Owner request and reference screenshot (VS Code, JSON text: line numbers, fold arrows, a folded block shown as `{ …`, the caret line highlight, bracket colors, indent guides), 2026-12-06, relayed by bot:Orchestrator.
- TDL lexical kinds and punctuation: `shell-vault:41 TDL Reference/TDL Language.md` (read for this note).
- Caret blink period and the keys for folding follow the common editor convention (530 ms is the figure of the Monaco and Visual Studio Code editors #needs-verification); WAI-ARIA Authoring Practices textbox; WCAG 2.2 SC 1.4.1, 1.4.3, 2.1.2, 2.5.8.
- [[Text Editor]], [[Text Field]], [[Color Roles]], [[14 Accessibility Basics]].
