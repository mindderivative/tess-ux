---
title: Code Editor
type: component
status: draft
owner: phil
created: 2026-12-06
updated: 2026-12-06
tags: [component, input, editor, code, keyboard]
related: ["[[Text Editor]]", "[[Text Field]]", "[[Scrollbar and Scroll Container]]", "[[Text Selection]]", "[[Focus Ring]]", "[[State Layers]]", "[[Colour Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Iconography]]", "[[Spacing and Density]]", "[[Keyboard Navigation]]", "[[Accessibility Tree]]", "[[Config App Layout]]", "[[Tooltip]]", "[[14 Accessibility Basics]]", "[[ADR-0003 Scrollbar rule]]", "[[ADR-0029 Desktop density and type scale]]"]
depends_on: ["[[Text Editor]]", "[[Colour Roles]]", "[[ADR-0029 Desktop density and type scale]]"]
---

# Code Editor

> [!info] Summary
> A multi-line text editor for source text with a left gutter (line numbers and fold arrows), folding of `Name { }` blocks, a subtle full-width highlight of the caret line, syntax colors for TDL, an I-beam mouse cursor over the text and a blinking caret. It builds on the [[Text Editor]] and the [[Text Field]]; it is Tesserae-specific (Material Design 3 has no code editor). Status in code: not built (planned for the configuration application, 2026-12-06; read at `origin/main` of tess-ui, not run).

## Purpose

The Editor tab of the configuration application edits TDL files by hand ([[Config App Layout]]). A person reads structure, not just text: where a block starts and ends, which line an error is on, what a word is. The gutter, folding, the caret-line highlight and syntax colors give that structure; the cursor and the caret behave as in every other code editor so nothing has to be learned.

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

Keys (TDL style, stable): `Language` (`TDL` or `NONE`, default `NONE`), `Line_Numbers` (BOOL, default true), `Folding` (BOOL, default true; it needs `Language: TDL`), `Highlight_Current_Line` (BOOL, default true), `Indent_Guides` (BOOL, default true), `Bracket_Colors` (BOOL, default false: optional, see Variants of colors), `Wrap` (`NONE` default, or `WORD`), `Read_Only` (BOOL, default false). The text, the selection, `On_Changed` and `On_Text_Commit` are those of the [[Text Editor]].

## States

State layers and the focus ring come from [[State Layers]] and [[Focus Ring]]; the editor draws the focus as the [[Text Field]] does for its container.

| State | Visual change | Token values |
|---|---|---|
| Rest | text per syntax roles, gutter numbers `on_surface_variant`, no caret | `surface` background |
| Focused | the caret shows and blinks; the caret line number is `on_surface`; the container takes the focus indicator of the [[Text Field]] (a 2 dp `primary` line at the edge of the editor, not around the gutter alone) | [[Text Field]] |
| Caret line | the band behind the caret's line in the role `surface_container` (shell name `surface_raised`); in High_Contrast a 1 dp `outline` line above and below the line instead, because `surface_container` equals `surface` there | [[Colour Roles]] |
| Selection | role `primary` at 30 percent behind the text, text colors unchanged; over the caret-line band it adds to it | [[Text Field]] selection rule |
| Folded block | the first line shows the folded marker; the hidden lines take no room and no line number; the fold arrow points right | |
| Hover over a fold arrow or the folded marker | the pointer cursor and an 8 percent `on_surface` state layer on the arrow box | [[State Layers]] |
| Syntax error | the wrong token in `syntax.error` with a wavy underline 1 dp in `error`; the message is the tooltip and the accessible description of the line, never a modal | [[Tooltip]] |
| Read-only | no caret, selection and copy work, the gutter works | [[Text Field]] read-only |
| Disabled | text, gutter and band at 38 percent of `on_surface`; no focus | [[State Layers]] |

The caret line band never hides or reduces the contrast of the text: every syntax role keeps at least 4.5:1 on it (see Dark and light).

## Tokens used

- Colors: roles in the State table and the syntax roles of the Dark and light section ([[Colour Roles]], Tesserae extensions).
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
| editor | border color | `outline` | `outline` (`primary` when focused) | `outline` (`primary` when focused) | `outline` (`primary` when focused) | [[Text Field]], [[Colour Roles]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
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
| indent guide | border color | `outline_variant` | `outline_variant` | `outline_variant` | `outline_variant` | [[Colour Roles]] (decorative, below 3:1 by design; the active guide uses `outline`) | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |

## Layout and overflow

- Rows are one text line high; the gutter and the text area share the row grid, so a line number is on the same baseline as its line. Line numbers follow logical lines (the lines of the text, counted from 1), never the wrapped rows: with `Wrap: WORD` the number and the fold arrow sit on the first visual row of a line and the continuation rows have none, and the next line has the next number.
- Long lines (`Wrap: NONE`): the text area scrolls sideways with a horizontal bar and the gutter stays; nothing wraps or truncates. The caret stays in view ([[Text Field]] rule).
- User choice: the editor itself only has the `Wrap` key; an application that edits text for the user offers it as a command "Word wrap" (a check item in its View menu, default off, so `Wrap: NONE`) that sets `Wrap` live, and keeps the choice in its settings ([[Config App Layout]] Menu map). Switching changes only the layout: caret, selection, undo history, fold state and the visibility of the caret line are kept.
- The text area never draws under the gutter and the gutter never overlaps the vertical scrollbar.
- Folding hides whole rows: the rows below move up and the vertical extent shrinks; the scroll position keeps the first visible line when a fold is above it.
- Tab characters are shown as the engine draws them; the tab width is the engine's #needs-verification.

## Behaviour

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

Keyboard (in addition to the keys of the [[Text Editor]]; Home, End, Page Up and Page Down are unchanged):

| Keys | Result |
|---|---|
| Ctrl+Shift+[ | fold the innermost open block that contains the caret line (the block that starts on the caret line when it has one) |
| Ctrl+Shift+] | unfold the folded block that starts on the caret line, else the innermost folded block that contains it |
| Ctrl+G | go to line (optional; a small popup with one number field; Enter goes, Escape closes) |
| Tab | leaves the editor, as in the [[Text Editor]] (F6 and the shortcuts of [[Config App Layout]] are the other ways out); an indent key is not defined in v1 |

Ctrl+Shift+[ and Ctrl+Shift+] work with the editor focused, are shown in the Edit menu entries "Fold block" and "Unfold block" when the application has them ([[Menu Bar]]), and are the keyboard equivalent of the fold arrows. Fold all and unfold all are not in v1.

Highlight, guides and brackets:

- The caret line band follows the caret on every move and edit within one frame; with a selection that spans lines the band is not drawn (the selection is the highlight) #needs-verification-as-design-choice.
- Indent guides (`Indent_Guides` true): one guide per indent level of the nesting of `{ }` blocks, from the line after a block's first line to the line before its closing line, in `outline_variant`; the guide of the block that contains the caret is drawn in `outline`. Optional: a project may turn them off.
- Bracket-pair colors (`Bracket_Colors`, default false, optional): the braces of nested blocks cycle through three colors by depth: `syntax.number`, `syntax.constant` and `syntax.block` in that order, instead of `syntax.punctuation`; the pair matching the brace next to the caret gets a 1 dp `outline` box around both. Both are optional extras; the contrast rule holds for the colors used.

## Syntax roles (TDL)

TDL has the lexical kinds Word, String, Number, Percent, Call, List, Slot and Template and the punctuation `---`, `#`, `{ }`, `:`, `[ ]`, `,` and `<| |>` ([[Colour Roles]] names the roles; the language is defined in the Tesserae Shell vault, `shell-vault:41 TDL Reference/TDL Language.md`, read for this note, not re-checked in the parser #needs-verification).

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

## Tooltip and overlay behaviour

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

The editor follows the scheme ([[Theme Following the System]]). The syntax roles are Tesserae color extensions with a value per scheme (Colour Roles, Tesserae extensions). The values below are design choices #needs-verification-as-design-choice; the ratios were computed with the WCAG formula from the hex values and the shell `surface` and `surface_raised` values, not measured on a render.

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

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-ui | `tess-ui:apps/shell_config/src/tess_shell_config/Views/Main_View.tdl` (the Editor panel, a multi-line `TextInput`); `tess-ui:apps/shell_config/src/tess_shell_config/tdl.py` (a TDL reader that never raises on a syntax error) | not built: no gutter, no folding, no caret line band, no syntax colors; the owner reports that the I-beam cursor and the caret blink are missing (2026-12-06, relayed by bot:Orchestrator); read at `origin/main`, not run. The engine hooks for these exist or are being built (tre row below) |
| tess-shell | none | not applicable: element absent in tess-shell |
| tre | `tre:docs/reference/node.md` (`text_input`), reported by tess-re through bot:Orchestrator (2026-12-06), not read from code, not run | exist: `syntax_spans` (color ranges), `folded_ranges`, `caret_blink` and the cursor property. Being built (not yet available): `fold_marker`, `style_spans` (weight and italic ranges; this spec uses none, AC-CED-13), `current_line_fill` and `line_rect` / `text_scroll` for aligning the gutter with the text. No UXREQ is needed. The gutter itself is made of toolkit nodes (numbers and fold arrows), not of the engine |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| A code editor with gutter, folding, syntax colors and a caret line band, which MD3 does not have | the configuration application edits TDL by hand; owner request 2026-12-06 | none (owner request relayed by bot:Orchestrator) |
| Syntax roles `syntax.block`, `key`, `keyword`, `string`, `number`, `constant`, `expression`, `comment`, `punctuation` and `error` as Tesserae color extensions | MD3 has no code colors; the roles keep 4.5:1 in the three schemes | [[ADR-0029 Desktop density and type scale]] |
| Fold arrow boxes 16 by 18 dp, below the 24 dp target, with the keyboard folding keys as the equivalent control | a gutter column cannot be 24 dp wide at the density of a code editor | [[ADR-0032 Resize handle hit region of 4 px]] (the same argument for resize handles) |

## Sources

- Owner request and reference screenshot (VS Code, JSON text: line numbers, fold arrows, a folded block shown as `{ …`, the caret line highlight, bracket colors, indent guides), 2026-12-06, relayed by bot:Orchestrator.
- TDL lexical kinds and punctuation: `shell-vault:41 TDL Reference/TDL Language.md` (read for this note).
- Caret blink period and the keys for folding follow the common editor convention (530 ms is the figure of the Monaco and Visual Studio Code editors #needs-verification); WAI-ARIA Authoring Practices textbox; WCAG 2.2 SC 1.4.1, 1.4.3, 2.1.2, 2.5.8.
- [[Text Editor]], [[Text Field]], [[Colour Roles]], [[14 Accessibility Basics]].
