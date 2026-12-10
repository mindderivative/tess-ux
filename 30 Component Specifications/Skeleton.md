---
title: Skeleton
type: component
status: draft
owner: phil
created: 2026-12-08
updated: 2026-12-09
tags: [component, communication, loading, placeholder]
related: ["[[Loading States]]", "[[Progress Indicator]]", "[[Empty States]]", "[[Error States]]", "[[List Item]]", "[[List]]", "[[Text]]", "[[Data Table]]", "[[Image]]", "[[Card]]", "[[Divider]]", "[[Shape]]", "[[Motion]]", "[[Color Roles]]", "[[Typography]]", "[[Elevation]]", "[[Spacing and Density]]", "[[Keyboard Navigation]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[10 Layout Overflow and Scrolling]]", "[[UXREQ-004 Accessibility roles]]", "[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0006 MD3 baseline with named Expressive adoptions]]", "[[ADR-0020 The engine never blocks the design]]", "[[ADR-0029 Desktop density and type scale]]"]
depends_on: ["[[Loading States]]", "[[Color Roles]]", "[[Shape]]", "[[Spacing and Density]]", "[[Typography]]"]
---

# Skeleton

> [!info] Summary
> A still placeholder drawn in the bounds of content that is loading: gray bars for text, a block, a circle, a list row or table rows, replaced in place when the content arrives. A Tesserae element; Material Design 3 has no skeleton component (its loading guidance is the [progress indicator](https://m3.material.io/components/progress-indicators/overview)). The rules for when it shows are in [[Loading States]]. Source of truth in code: see Status in code.

## Purpose

Show the shape of what is coming so the layout does not jump when it arrives, without moving, flashing or asking for attention. It is the indicator for a region wait of 200 ms to about 3 s ([[Loading States]], decision table).

## When to use and not

- Use when: a region of known shape (paragraph, card, [[List]] row, [[Data Table]] body) waits for its first content for more than 200 ms and the owner can say how many lines or rows to expect.
- Do not use when: the share done is known (use a determinate [[Progress Indicator]]); the wait is for a button action (the button spinner, [[Loading States]] rule 4); the result is empty ([[Empty States]]); the load failed ([[Error States]]); the wait is under 200 ms (show nothing, [[Loading States]] rule 1); the region is refreshed in the background (no indicator on the content, `busy` only); the shape is unknown and the wait is long (a centered circular indicator, [[Loading States]] decision table).
- An image has its own placeholder at its final size ([[Image]]); a skeleton does not replace it.

## Anatomy

1. Region (host, not part of the skeleton): the container that owns the wait; it keeps its role, name and `busy` flag.
2. Bar: a rounded rectangle one text line wide and `Width` long, in `surface_container_highest`.
3. Block: a rectangle with the corner radius of the content it stands for.
4. Circle: an avatar or icon placeholder.
5. Row: a circle and two bars, the shape of a two-line [[List Item]].
6. Table row: one bar per column in the row height of a [[Data Table]], with the row divider.

Keys (tess-ui TDL style, proposed): `Variant` (`TEXT`, `BLOCK`, `CIRCLE`, `ROW`, `TABLE`; default `TEXT`), `Lines` (default 3, minimum 1), `Count` (rows of `ROW` and `TABLE`, default 3, minimum 1), `Width`, `Height`, and for `TABLE` the column widths in `Columns` (comma separated dp numbers, supplied by the [[Data Table]]). `TABLE` is an addition to the four variants named by the owner, #needs-verification-as-design-choice, proposed ADR: skeleton variants.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Text | paragraphs, titles, descriptions | `Lines` bars stacked on line boxes of the body role; every bar fills `Width` except the last, which is 60 percent of it; with `Lines` 1 the one bar is 100 percent |
| Block | a picture, a chart, a card body, any rectangle | one rectangle of `Width` by `Height`; corner radius from the content's [[Shape]] token |
| Circle | an avatar or an icon | a disc; diameter is `Height` (also `Width`), default the avatar size of the density |
| Row | a list of entities ([[List Item]]) | `Count` rows of the two-line row: a circle, a headline bar at 60 percent and a supporting bar at 40 percent of the text column |
| Table | the body of a [[Data Table]] | `Count` rows of the table row height; one bar per column, 70 percent of the cell content width; the 1 dp row divider is drawn |

A project may compose these in a host layout (a card skeleton is a Block plus a Text). No other variant exists; there is no shimmer, wave, pulse or fade variant (see Motion).

## States

A skeleton takes no focus, no pointer events and has no hover, pressed, selected, disabled or error state.

| State | Visual change | Token values |
|---|---|---|
| Waiting under 200 ms | nothing is drawn; the region is `busy` | none |
| Shown | the shapes in the bounds of the content, fully opaque, still | `surface_container_highest` fill |
| Minimum display | once shown it stays at least 400 ms, then it is replaced when the content has arrived | [[Loading States]] rule 1 |
| Replaced | content (or an error or empty state) occupies the bounds in the same frame; the skeleton is removed | [[Loading States]] rule 5 |
| Slow (over 10 s) | the skeleton stays; the region adds "Still loading" and Cancel ([[Loading States]] rule 7) | `body_medium` |
| Reduced motion | identical to Shown: the skeleton never moves | [[Motion]] |
| High contrast | each shape also has a 1 dp `outline` border | [[Color Roles]] |

## Tokens used

Color: `surface_container_highest` for every shape ([[Loading States]] rule 11; [[Image]] placeholders use the same role), `outline` for the high contrast border, `outline_variant` for the table row divider. Shape: `extra_small` for bars, the host's content shape for a block (default `small`), `full` for a circle. Typography: the body role of the density gives the line box, nothing is drawn with it. Elevation: level 0. Motion: none. See [[Color Roles]], [[Shape]], [[Typography]], [[Elevation]], [[Motion]], [[Spacing and Density]].

## Sizing and density

| Level | Text line box | Text bar | Circle | Row (two lines) | Table row | Gap (circle to text) |
|---|---|---|---|---|---|---|
| default | 20 dp | 12 dp | 40 dp | 60 dp | 40 dp | 8 dp |
| compact | 20 dp | 12 dp | 32 dp | 48 dp | 32 dp | 8 dp |
| dense | 18 dp | 10 dp | 24 dp | 40 dp | 24 dp | 4 dp |

- Line boxes are the body role of the density: `body_medium` 14/20 at default and compact, `body_dense` 13/18 at dense ([[ADR-0029 Desktop density and type scale]]). Lines stack with no gap, so `Lines` lines are exactly as tall as that many wrapped text lines; the bar is the line box minus 8 dp, centered, which leaves the visible gap between bars.
- Circle sizes equal the [[List Item]] avatar; a circle that replaces an icon takes the icon size through `Height` (24, 20, 20 dp).
- The Row variant has the two-line [[List Item]] geometry: headline line box 24, 20, 20 dp and supporting line box 20, 16, 16 dp, plus the row padding, so a skeleton row and the real row have the same height.
- Table rows have the row height, cell padding and divider of [[Data Table]]; the header row is not a skeleton and stays.
- Nothing here is a target, so the 24 dp floor of [[ADR-0002 Desktop density levels and target sizes]] does not apply; a bar is never narrower than 24 dp.

## Dimensions and defaults

Line boxes follow the type roles; bar heights, widths and the circle-to-text gap are Tesserae choices #needs-verification-as-design-choice (proposed ADR: skeleton geometry). Row and table values equal [[List Item]] and [[Data Table]].

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| text lines | height | `body_medium`, `body_dense` | 20 | 20 | 18 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (line box of one line) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| text lines | font | `body_medium`, `body_dense` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (sets the line box, no glyph is drawn) | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: n/a: the skeleton draws no text |
| text lines | gap | `space.0` | 0 | 0 | 0 | [[Skeleton]] Sizing and density, [[Text]] (stacked line boxes) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| text lines | padding | `space.0` | 0 0 0 0 | 0 0 0 0 | 0 0 0 0 | [[Spacing and Density]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| text lines | margin | - | N/A: the host region places the skeleton | N/A: as in Default | N/A: as in Default | [[Spacing and Density]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (margin) |
| text bar | height | - | 12 | 12 | 10 | [[Spacing and Density]], design choice, proposed ADR: skeleton geometry (line box minus 8) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| text bar | min width | - | 24 | 24 | 24 | [[Spacing and Density]], design choice, proposed ADR: skeleton geometry | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| text bar | corner radius | `shape.extra_small` | 4 | 4 | 4 | [[Shape]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| block | height | `density.control_height` | 40 | 32 | 28 | [[Spacing and Density]] (used only when the host gives no `Height`) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| block | min height | - | 8 | 8 | 8 | [[Spacing and Density]], design choice, proposed ADR: skeleton geometry | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (min_height) |
| block | corner radius | `shape.small` | 8 | 8 | 8 | [[Shape]] (default; the host passes the radius of the content it stands for) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| circle | height | - | 40 | 32 | 24 | [[List Item]] (leading avatar), [[Spacing and Density]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| circle | corner radius | `shape.full` | 20 | 16 | 12 | [[Shape]] (half the diameter) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| circle | icon size | - | N/A: the circle draws no glyph; one that replaces an icon takes the icon size through its height | N/A: as in Default | N/A: as in Default | [[Iconography]], [[List Item]] | tess-ui: n/a: the skeleton holds no icon; tess-shell: n/a: element absent in tess-shell; tre: n/a: the skeleton holds no icon |
| row | height | - | 60 | 48 | 40 | [[List Item]] Sizing and density (two lines) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| row | padding | `density.row_padding_x` | 8 12 8 12 | 6 8 6 8 | 2 4 2 4 | [[List Item]] Dimensions and defaults, [[Spacing and Density]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| row | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| row headline bar | height | - | 16 | 12 | 12 | [[List Item]] (headline line box 24, 20, 20 minus 8), design choice, proposed ADR: skeleton geometry | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| row supporting bar | height | - | 12 | 8 | 8 | [[List Item]] (supporting line box 20, 16, 16 minus 8), design choice, proposed ADR: skeleton geometry | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| table row | height | `density.row_height` | 40 | 32 | 24 | [[Data Table]], [[Spacing and Density]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| table row | min height | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], [[ADR-0002 Desktop density levels and target sizes]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (min_height) |
| table cell | padding | `density.row_padding_x` | 0 12 0 12 | 0 8 0 8 | 0 4 0 4 | [[Data Table]], [[Spacing and Density]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| table cell bar | height | - | 12 | 12 | 10 | [[Spacing and Density]], design choice, proposed ADR: skeleton geometry | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| table row divider | border width | - | 1 | 1 | 1 | [[Divider]], [[Data Table]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| table row divider | border color | `outline_variant` | `outline_variant` | `outline_variant` | `outline_variant` | [[Color Roles]], [[Data Table]] (decorative divider) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| shapes | border width | - | 0 | 0 | 0 | [[Skeleton]] States (no border; high contrast draws 1 dp, see Dark and light) | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| shapes | border color | - | N/A: no border outside high contrast, where the role is `outline` | N/A: as in Default | N/A: as in Default | [[Skeleton]] Dark and light, [[Color Roles]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| shapes | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: yes (style key, planned); tess-shell: n/a: element absent in tess-shell; tre: yes (shadows) |

## Layout and overflow

- The skeleton fills the bounds of the content it replaces ([[Loading States]] rule 5). Width defaults to 100 percent of the region; `Width` and `Height` accept dp or a percentage of the region. A region that wants no shift on arrival reserves its size (an owner `Min_Height`, or `Lines` and `Count` that match the real content).
- Bars and blocks are clipped to the region; a narrow region shortens bars (never below 24 dp) and never wraps, scrolls or adds a scrollbar ([[10 Layout Overflow and Scrolling]]).
- Right-to-left: bars start at the start edge, the Row circle sits at the start edge, the table columns follow the table.
- Skeletons do not nest: a region has one skeleton for one wait, and a skeleton child never carries a spinner ([[Loading States]] rule 6).
- A skeleton never replaces a header, a toolbar or any control that is already known; only the content region is a skeleton ([[Empty States]] rule 1 holds for loading too).

## Behavior

- Timeline, from [[Loading States]] rules 1 and 2. At 0 ms the region sets `busy` true. Nothing is drawn until 200 ms. At 200 ms the skeleton appears at once (no fade) and stays at least 400 ms, so a wait that ends at 250 ms still shows it until 600 ms. [[Progress Indicator]] keeps its own 300 ms and 500 ms values for a ring or bar; a region wait uses this timeline.
- Arrival: in one frame the content (or the error or empty state) takes the bounds, the skeleton is removed and `busy` is cleared. There is never a frame with both, or with neither. When the content has the declared `Lines` or `Count`, the siblings below move at most 0.5 dp. When it has fewer or more, the region changes size once, in that frame.
- An error replaces the skeleton in the same frame ([[Error States]] rule 9); an empty result shows the empty state only after loading ended ([[Empty States]] rule 6).
- A skeleton outlasting 3 s stays (replacing it by a ring would flash); at 10 s the region adds "Still loading" and Cancel ([[Loading States]] rule 7). Neither is part of the skeleton.
- Pointer: the skeleton is hit-test transparent; a press passes to the element beneath, if any.
- Keyboard ([[Keyboard Navigation]]): the skeleton is never focusable, is not in the Tab order and handles no key. Its appearance and removal never move focus. If focus was inside content that a skeleton replaces, focus moves to the region container when the content is removed.
- Touch: none.

## Tooltip and overlay behavior

No tooltip ([[ADR-0004 Tooltip rule]] applies to controls; a skeleton is not one). No overlay.

## Motion

None. The skeleton is drawn still at every preference: no shimmer, no wave, no pulse, no fade in or out. It therefore needs no reduced-motion branch, and nothing in it can flash ([[Motion]] rule 4, [[14 Accessibility Basics]]). [[Loading States]] rule 11 names "no shimmer under reduced motion"; this note is stricter and removes it for all users in v1, which keeps the element calm and safe by construction.

Not in v1: a slow opacity fade (100 to 60 percent over 1.2 s, off under reduced motion). It would need [[Loading States]] rule 11 to allow it and a row in the table of [[Motion]]; until then it does not exist and no key enables it.

## Accessibility

- The skeleton nodes are hidden from assistive technology and have no role and no name ([[Loading States]] rule 11): tess-ui `hidden`, tre `a11y_hidden`.
- The region carries the state: `busy` true from 0 ms to the frame the wait ends ([[Loading States]] rule 2), so a reader hears busy even while nothing is drawn.
- One polite announcement "Loading" is made by the region (`window.announce` with `polite`, or a polite `status` once [[UXREQ-004 Accessibility roles]] lands) when the skeleton first appears, so at 200 ms and never for a wait under 200 ms. It is made once per wait, never repeated by a refresh, and the skeleton makes none when it is removed: the end of a long action follows [[Loading States]] rule 9 and a new empty result follows [[Empty States]] rule 7 (design choice, #needs-verification-as-design-choice, proposed ADR: skeleton announcement). Assertive is never used.
- The region's content is not announced while `busy` ([[Loading States]]).
- No keys, no focus stop, no input: a screen reader user reaches the region's own controls as before.
- Contrast: the shapes are decorative placeholders; the state is carried by `busy`, by the "Loading" announcement and by their shape, never by color alone, so the 3 to 1 non-text rule does not apply to them (WCAG 2.2 SC 1.4.11 covers what is needed to identify a control or state; here the information is not in the color) #needs-verification. In high contrast each shape has an `outline` border (Dark and light).
- Nothing moves, so SC 2.2.2 and SC 2.3.1 are met by construction.

## Dark and light

Roles only. `surface_container_highest` is darker than `surface` in light and lighter in dark, so the shapes read as a quiet tonal step in both ([[Color Roles]], [[Theme Following the System]]). High contrast adds a 1 dp `outline` border to bars, blocks and circles so that the shapes stay visible; the table divider keeps `outline_variant`.

## Defaults

`Variant` `TEXT`, `Lines` 3, `Count` 3, `Width` 100 percent of the region, `Height` from the density (block 40, 32, 28 dp; circle 40, 32, 24 dp), still, no border, shown after 200 ms for at least 400 ms, `busy` on the region from the start.

## Acceptance criteria

- [ ] AC-SKL-1 (token test): line boxes 20, 20, 18 dp; bars 12, 12, 10 dp; circles 40, 32, 24 dp; rows 60, 48, 40 dp; table rows 40, 32, 24 dp; row and circle gaps 8, 8, 4 dp at default, compact and dense. Pass: values equal.
- [ ] AC-SKL-2 (geometry check): `Variant` `TEXT` with `Lines` 3 is 3 line boxes high (60 dp at default, 54 dp at dense); bars 1 and 2 are the full `Width`, bar 3 is 60 percent of it (0.5 dp); `Lines` 1 draws one bar of 100 percent; `Lines` 0 or below is treated as 1. Pass: heights and widths equal.
- [ ] AC-SKL-3 (token test): defaults without keys are `TEXT`, `Lines` 3, `Count` 3; a `BLOCK` with no `Height` is 40, 32, 28 dp high; a `CIRCLE` with no `Height` is 40, 32, 24 dp; an unknown `Variant` is refused. Pass: values equal; error raised.
- [ ] AC-SKL-4 (token test): every shape fills with the role `surface_container_highest`, has border width 0 and elevation level 0; bars use `shape.extra_small`, a block uses the passed shape token (default `shape.small`), a circle `shape.full`. Pass: role references equal; no hex literal in the style.
- [ ] AC-SKL-5 (scripted input): with a simulated clock, a wait of 150 ms draws no skeleton; a wait of 250 ms draws it at 200 ms (within 1 frame) and keeps it until 600 ms. Pass: visibility equals the timeline.
- [ ] AC-SKL-6 (scripted input): content arriving at 900 ms removes the skeleton, sets the content visible and clears `busy` in one frame; no frame shows both or neither. Pass: frame sequence equal.
- [ ] AC-SKL-7 (geometry check): a region declared with `Lines` 3 and then filled with 3 lines of real text, and a table with `Count` 5 filled with 5 rows, move their siblings by at most 0.5 dp, and the region bounds change by at most 0.5 dp. Pass: offsets at most 0.5 dp.
- [ ] AC-SKL-8 (scripted input): over 30 frames, and over 2 s, with `reduced_motion` true and false, a shown skeleton renders identical frames (opacity, position and color unchanged). Pass: frame diff 0 in all four runs.
- [ ] AC-SKL-9 (AT tree assertion): skeleton nodes are absent from the tree (hidden, no role, no name); the region has `busy` true in the first frame of the wait and false in the frame after it ends, and its role and name are unchanged. Pass: flags and tree equal.
- [ ] AC-SKL-10 (scripted input): a wait of 5 s produces exactly one polite "Loading" announcement, at the frame the skeleton appears; a wait of 150 ms produces none; removal of the skeleton produces none from the skeleton; a second wait produces one more. Pass: announce queue equals.
- [ ] AC-SKL-11 (scripted input): Tab and Shift+Tab pass through a shown skeleton without stopping on it; Enter, Space and arrow keys reach no skeleton handler; a pointer press passes to the element beneath; focus is unchanged when the skeleton appears and is removed. Pass: focus owner and event counts equal.
- [ ] AC-SKL-12 (scripted input): when focus was inside content that the skeleton replaced, focus is on the region container after the removal. Pass: focus owner equals the region.
- [ ] AC-SKL-13 (geometry check): the Row variant has the bounds of a two-line [[List Item]] at each density (height, circle, headline bar at 60 percent and supporting bar at 40 percent of the text column); replacing it by a real two-line row moves nothing by more than 0.5 dp. Pass: bounds equal.
- [ ] AC-SKL-14 (geometry check): the Table variant draws `Count` rows of the [[Data Table]] row height with the 1 dp `outline_variant` divider, one bar per `Columns` width at 70 percent of the cell content width, and leaves the header row untouched. Pass: row bounds and bar widths equal.
- [ ] AC-SKL-15 (geometry check): in a region narrower than the bar, bars are clipped to the region and never narrower than 24 dp; no scrollbar appears; in right-to-left the bars and the Row circle start at the right edge. Pass: bounds inside the region.
- [ ] AC-SKL-16 (scripted input): a region with a skeleton has no spinner or progress indicator in any child for the same wait; an error replaces the skeleton in the same frame; the empty state does not show while the skeleton does. Pass: indicator count 1 or 0; frames equal.
- [ ] AC-SKL-17 (contrast script): in high contrast each shape has a 1 dp `outline` border with at least 3 to 1 against its surface; in light and dark no border is drawn. Pass: ratio at or above 3; border width 0 outside high contrast.
- [ ] AC-SKL-18 (review): no animation, shimmer, pulse or fade is defined in the style, the keys or the code of the element, and no key enables one. Pass: static check finds none.

## Status in code

| Project | Path | Status per spec |
|---|---|---|
| tess-ui | `tess-ui:src/tess_ui/skeleton.py` (rules and `wire`), `tess-ui:src/tess_ui/views/Skeleton_View.tdl`, `tess-ui:src/tess_ui/views/Skeleton_Stylesheet.tdl`, `tess-ui:docs/components/skeleton.md`, tests `tess-ui:tests/test_skeleton.py` (read at `github/main`, not run; PR 486) | Meets in part by reading the assertions, none run. Built: variants TEXT, BLOCK, CIRCLE, ROW, TABLE; no spinner inside; AC-SKL-1 (sizes at three densities, asserted), AC-SKL-2 (bars 100 percent and the last 60 percent, one line gives 100, geometry asserted), AC-SKL-3 (defaults, circle and block heights, unknown variant refused), AC-SKL-4 (every shape `surface_container_highest`, no border, no shadow, shape tokens, no color literal), AC-SKL-5 (150 ms draws nothing; drawn at 200 ms, kept to 600 ms), AC-SKL-6 (frames never show both or neither), AC-SKL-7 (content takes the skeleton bounds within 0.5 dp), AC-SKL-8 (identical frames over time and at both motion preferences), AC-SKL-9 (shapes `a11y_hidden`, no role or label; region `busy` true in the first frame and false after), AC-SKL-10 (one polite "Loading", none under 200 ms, one per wait), AC-SKL-11 (Tab passes through, shapes not hit-testable or focusable), AC-SKL-12 (focus from replaced content lands on the region), AC-SKL-13 (Row has the bounds of a two-line list item, bars at 60 and 40 percent), AC-SKL-14 (Table rows, 1 dp `outline_variant` divider, bars at 70 percent, header untouched), AC-SKL-15 in part (bars clipped and at least 24 dp, no scroll view; right-to-left not asserted), AC-SKL-16 in part (no progress node in any variant; error replacing the skeleton and the empty state not asserted), AC-SKL-17 (1 dp `outline` border in high contrast only, outline at least 3 to 1), AC-SKL-18 (static check for animation words). Not verified: whether any app or example uses it #needs-verification |
| tess-shell | `tess-shell:src/tess_shell/shipped/Image/Image_Module.tdl` | absent as a Skeleton: no hit for skeleton in `src` or `docs`; the Image module `Placeholder` (a color or an icon at the final size) is the closest and covers one case of [[Loading States]] rule 5 |
| tre | `tre:docs/reference/node.md` (`busy`, `a11y_hidden`, `live`), `window.announce`, `window.after` | not applicable: the engine supplies the flags, the announcement and the timer for the 200 ms and 400 ms rule; it has no skeleton node and needs no hook |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| The element exists although MD3 has no skeleton component | desktop regions wait for content and need a shape placeholder with no layout jump | none (Tesserae element) |
| No shimmer or pulse, a still placeholder for everyone | calm, no flashing, safe under reduced motion by construction; stricter than [[Loading States]] rule 11 | [[ADR-0006 MD3 baseline with named Expressive adoptions]] |
| Text bar height, circle sizes and row heights follow the desktop densities | rows must equal the rows they replace (40, 32, 24 dp lists, [[ADR-0029 Desktop density and type scale]] text) | [[ADR-0002 Desktop density levels and target sizes]] |
| One polite "Loading" announcement when the skeleton appears | the reader should hear that something is loading when something is drawn; MD3 gives no rule | none; design choice |

## Sources

- [[Loading States]] rules 1, 2, 5, 6, 7, 11 and the decision table; [[Progress Indicator]], [[Empty States]], [[Error States]], [[List Item]], [[Text]], [[Data Table]], [[Shape]], [[Motion]].
- [WCAG 2.2 SC 2.2.2 Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html), [SC 2.3.1 Three Flashes](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html), [SC 4.1.3 Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html), [SC 1.4.11 Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html); [WAI-ARIA 1.2 `aria-busy`](https://www.w3.org/TR/wai-aria-1.2/#aria-busy).
- MD3 has no skeleton component; the shape placeholder and its timings are not from a source: #needs-verification-as-design-choice (proposed ADR: skeleton geometry).
- Code (read only): `tess-ui:src/tess_ui/views/Button_View.tdl`, `tess-ui:src/tess_ui/a11y.py`, `tess-shell:src/tess_shell/shipped/Image/Image_Module.tdl`, `tre:docs/reference/node.md`.
