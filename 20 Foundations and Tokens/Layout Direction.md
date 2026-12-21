---
title: Layout Direction
type: foundation
status: draft
owner: phil
created: 2026-12-21
updated: 2026-12-21
tags: [foundation, direction, rtl, i18n]
related: ["[[ADR-0033 Text translation and locale in the toolkit]]", "[[11 Interaction]]", "[[Iconography]]", "[[Scrollbar and Scroll Container]]", "[[Keyboard Navigation]]", "[[Spacing and Density]]", "[[15 Writing]]", "[[14 Accessibility Basics]]", "[[Menu]]", "[[Breadcrumb]]", "[[Progress Indicator]]", "[[Slider]]", "[[Tabs]]", "[[Radio Button]]"]
depends_on: ["[[ADR-0033 Text translation and locale in the toolkit]]"]
---

# Layout Direction

> [!info] Summary
> How the interface runs when the language runs right to left (Arabic, Hebrew, Persian, Urdu): which way layout starts, what mirrors and what never does, what the arrow keys do, and how a component note states its own rule. Material Design 3 has a bidirectionality page (not readable by tools, #needs-verification); this note is the Tesserae rule set, made possible by the engine's `direction` support ([[ADR-0033 Text translation and locale in the toolkit]] no longer defers right to left). Status in code: see the section near the end.

## Purpose

A person who reads right to left expects the start of everything on the right: the first item of a row, the back arrow, the scrollbar, the order of steps. One rule set keeps every component note short: a component note says only where it differs from this note.

## Direction model

- Every node has a direction: left to right (`ltr`), right to left (`rtl`) or from its text (`auto`). It is inherited; the root sets it for the whole window; a subtree can set its own (a code sample stays left to right inside a right-to-left page).
- The window's direction follows the locale of the language the interface is shown in ([[ADR-0033 Text translation and locale in the toolkit]]): right to left for Arabic, Hebrew, Persian and Urdu, left to right otherwise. A project can fix it. Proposed key of the root `Window` block of [[Application Window]]: `Direction` (`LOCALE` default, `LTR`, `RTL`) #needs-verification-as-design-choice.
- `auto` is for user content only: a text field, a note body or a list of names typed by a person decides its own direction from the first strong character. Chrome (menus, buttons, toolbars) never uses `auto`: it follows the window, so a Hebrew file name in an English menu does not flip the menu.
- Code, TDL text, file paths, numbers with units and URLs stay left to right inside a right-to-left line (a left-to-right run in a right-to-left paragraph). The [[Code Editor]] is always left to right.

## Rules

| Area | Rule |
|---|---|
| Layout order | rows and grid columns start at the start edge: the first item is on the right in `rtl`; padding, margin and inset are written with start and end, never left and right, except for things that stay physical (below) |
| Text | aligned to the start edge; a mixed line follows the bidirectional algorithm; line numbers and fold arrows of a code gutter stay on the left |
| Icons that point or imply motion | mirror: back, forward, chevrons, arrows, undo, redo, "send", list indent, progress arrows; the icon set marks which icons mirror |
| Icons that do not mirror | media transport (play, fast forward: the timeline direction is physical), clocks, check marks, plus, search (the handle side stays), logos, text-style icons (bold, italic), and any icon of a physical object |
| Vertical scrollbar | on the end edge, which is the left edge in `rtl` |
| Horizontal scrolling | starts at the right edge in `rtl`; offset 0 is the start; the wheel moves the content the way the gesture looks |
| Progress and sliders | a linear progress bar fills from the start edge; a slider's value grows from the start edge, so Right Arrow decreases it in `rtl` unless the note says it is a physical control (a volume or equalizer slider keeps its visual meaning as a design choice of its note) |
| Steppers, breadcrumbs, pagination, tabs | the first step, crumb, page or tab is at the start edge; their previous and next arrows mirror |
| Popups and menus | open toward the end side of the opener: a submenu opens to the left in `rtl`; anchored placement uses start and end, not left and right |
| Window frame | the OS draws the title bar and its buttons for the platform; framework-drawn window controls follow the platform order, not the direction ([[Title Bar]]) |
| Numbers | digits keep their shape (Western or locale digits are a locale choice, not a direction rule); a number with a unit reads in one left-to-right run |
| Shadows, light and elevation | stay physical: light comes from the top, not from a side |
| Animation | a slide-in comes from the end edge; a swipe gesture that means next follows the picture |

## Keyboard

- Horizontal arrows are visual: Left Arrow moves toward the left in every direction. In a group whose items run along the row (tabs, a toolbar, radio buttons, a menu bar), Left Arrow therefore moves to the next item in `rtl`, and Right Arrow to the previous one ([[11 Interaction]], Right-to-left row).
- Where the arrow means a structural step and not a place (expand and collapse a tree row, open and close a submenu): Right Arrow expands in `ltr` and Left Arrow in `rtl`, because the child lies toward the end. The component notes ([[Menu]], [[Tree]]) already say so.
- Home and End are logical: Home is the start edge (the right in `rtl`), End the end edge. Page Up and Page Down do not depend on direction. Tab order follows the visual reading order of the container.
- A text field moves the caret by what is drawn: Left Arrow moves the caret left, also inside a left-to-right run of a right-to-left line. Ctrl and Shift variants follow the same visual rule.
- Shortcut keys never mirror (a shortcut is a key, not a place).

## How a component note states its rule

A note names its direction behavior in one line of its Layout section or Behavior section: either "as [[Layout Direction]]" or the exception. It lists the keys that change in the Keyboard section (and writes both arrows when they swap) and carries one acceptance criterion in the form of AC-DIR-3 for its own layout. Physical exceptions are written out: what stays on the left or the right and why.

## Acceptance criteria

- [ ] AC-DIR-1 (scripted input, root direction): a window whose locale is Hebrew or Arabic resolves the root direction to `rtl`, an English locale to `ltr`, and a project that fixes `Direction` keeps it; changing the locale at run time changes the direction without reopening the window. Pass: the resolved direction of the root before and after equal.
- [ ] AC-DIR-2 (geometry check, row and padding): a horizontal row of three 100 dp boxes with 20 dp start padding in a 400 dp container lies at x = 20, 120, 220 in `ltr` and at x = 280, 180, 80 in `rtl`; a physical left padding stays on the left in both. Pass: rectangles equal.
- [ ] AC-DIR-3 (geometry check, component mirror): for every component note with a horizontal layout, rendering it in `rtl` gives the mirror image of the `ltr` layout about the container's vertical center line, except the parts its note lists as physical. Pass: each rectangle's mirrored position equals its `rtl` position within 0.5 dp.
- [ ] AC-DIR-4 (pixel check, icons): in `rtl` the icons marked as mirroring are drawn flipped and the others are not; a media transport icon and a check mark are identical in both directions. Pass: pixel difference zero for the non-mirroring icons, mirrored for the others.
- [ ] AC-DIR-5 (geometry check, scrolling): in `rtl` the vertical scrollbar is at the left edge; a horizontal scroll view shows its right end at offset 0, Home goes there and End to the left end; the wheel moves the content as the gesture looks. Pass: scrollbar rectangle, visible content and offsets equal.
- [ ] AC-DIR-6 (scripted input, arrows in a row group): in a tab list, radio group and toolbar in `rtl`, Left Arrow moves to the next item and Right Arrow to the previous one, Home goes to the right-most item and End to the left-most; in `ltr` the reverse. Pass: focus owner after each key equal.
- [ ] AC-DIR-7 (scripted input, structural arrows): in `rtl` Left Arrow opens a closed Tree branch and a submenu and Right Arrow closes it; in `ltr` the reverse. Pass: open state after each key equal.
- [ ] AC-DIR-8 (scripted input, text caret): in a right-to-left line with a left-to-right run, Left Arrow moves the caret to the left on screen at every step, and Shift extends the selection to the left on screen. Pass: caret positions on screen equal.
- [ ] AC-DIR-9 (geometry check, progress and slider): a linear progress bar at 30 percent fills the right 30 percent of its track in `rtl`; a slider's thumb at 30 percent sits 30 percent from the right edge in `rtl`, Right Arrow lowers it, and a note-declared physical slider is the exception. Pass: fill and thumb rectangles equal.
- [ ] AC-DIR-10 (scripted input, popups): a menu opened from a button in `rtl` has its submenu at the left of the item and a tooltip, popup or menu placed at the end of its opener lies at the opener's left; physical placements do not change. Pass: popup rectangles equal.
- [ ] AC-DIR-11 (scripted input, auto): a text field with `auto` direction flips to `rtl` when its first strong character is Hebrew, not for digits or punctuation alone, and a password field never changes direction from what it holds; a menu or toolbar never uses `auto`. Pass: resolved direction after each input equal.
- [ ] AC-DIR-12 (review, notes): every component note with a horizontal layout or horizontal arrow keys contains the direction line described above and a statement of its physical exceptions. Pass: a reviewer finds none missing (the list of notes to be adapted is in Status in code).

## Status in code

| Project | Path | Status |
|---|---|---|
| tre | `tre:docs/guide/nodes-and-layout.md` (Right-to-left layout), `tre:docs/api/python.md` (`direction`, `resolved_direction`, `padding_start`, `mirror_in_rtl`), `tre:docs/guide/layers.md` | built on main as reported by bot:Orchestrator (PRs 429 to 455) and read in the docs of `origin/main`: `direction` `ltr`, `rtl` or `auto` (inherited), flex rows and grid columns mirror, start and end names for padding, margin and inset, anchored placement and the scrollbar side follow the direction, horizontal scrolling starts at the right edge, `mirror_in_rtl` flips an icon, text direction by run. Not built in tre: arrow keys of widgets (the guide says the app reads `resolved_direction` and chooses the key), sticky nodes pin to the left edge. Not run |
| tess-ui | none found for `direction` or `mirror_in_rtl` in `tess-ui:src` and `docs/components` at `github/main` | absent: no root direction, no mirrored icons, no direction-aware keys; component notes already say "mirrors in right-to-left" in places ([[Menu]], [[Menu Bar]], [[Breadcrumb]], [[Progress Indicator]], [[Radio Button]]) without a test |
| tess-shell | none | not applicable until a locale mechanism exists ([[ADR-0033 Text translation and locale in the toolkit]]) |

Notes that state a direction rule today, to be aligned with this note: [[Menu]], [[Menu Bar]], [[Breadcrumb]], [[Banner]], [[Bluetooth Module]], [[Checkbox]], [[Radio Button]], [[Progress Indicator]], [[Resource Meter]], [[Scrollbar and Scroll Container]], [[Date Range Picker]], [[Calendar Popup]] (not specified). The other horizontal components have no line yet.

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| Direction follows the locale at the window root and `auto` is limited to user content | chrome must not flip because of a file name; MD3 bidirectionality page not read | [[ADR-0033 Text translation and locale in the toolkit]] |
| Horizontal arrows are visual in row groups | the engine and the person see the picture; tre says widgets choose their own keys | none |

## Sources

- tre guide `tre:docs/guide/nodes-and-layout.md`, section Right-to-left layout, and `tre:docs/api/python.md` (read at `origin/main`, not run).
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) keyboard interaction for tabs, tree and menu (arrow keys swap in right-to-left languages) #needs-verification; [Unicode bidirectional algorithm](https://www.unicode.org/reports/tr9/).
- Owner and Orchestrator decision 2026-12-21: right to left is no longer deferred ([[ADR-0033 Text translation and locale in the toolkit]]).
