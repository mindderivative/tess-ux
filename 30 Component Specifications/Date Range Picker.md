---
title: Date Range Picker
type: component
status: draft
owner: phil
created: 2026-12-08
updated: 2026-12-08
tags: [component, picker, input, grid, range]
related: ["[[Date Picker]]", "[[Calendar Popup]]", "[[Time Input]]", "[[Text Field]]", "[[Popup]]", "[[Button]]", "[[Icon Button]]", "[[Tooltip]]", "[[Form Row]]", "[[Forms and Settings]]", "[[Validation]]", "[[Keyboard Navigation]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[State Layers]]", "[[Focus Ring]]", "[[Iconography]]", "[[UXREQ-004 Accessibility roles]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0006 MD3 baseline with named Expressive adoptions]]", "[[ADR-0009 State layer percentages]]", "[[ADR-0013 Focus and pressed state layer 10 percent]]", "[[ADR-0029 Desktop density and type scale]]"]
depends_on: ["[[Date Picker]]", "[[Text Field]]", "[[Popup]]", "[[Color Roles]]", "[[Spacing and Density]]", "[[State Layers]]", "[[Focus Ring]]"]
---

# Date Range Picker

> [!info] Summary
> A pair of date fields with a popup calendar in which the user picks a start date and an end date (an inclusive period), with a typed mode, a highlighted range band, a hover preview and optional preset ranges: the range variant of the Material Design 3 [date pickers](https://m3.material.io/components/date-pickers/overview), built on the base rules of [[Date Picker]]. This note replaces the line "Range: not specified" of the Date Picker. Status in code: absent (read at `github/main`, not run).

## Purpose

Choose a period (a report interval, a log filter, a booking) with one control: see both months at once and click two days, or type two dates. The element returns two dates as text in the form `year-month-day` (as the Date Picker) and never a time.

## When to use and not

- Use when: the value is a start and an end date that belong together and the period is near today or within a few months.
- Do not use when: one date is needed ([[Date Picker]]); the two dates are unrelated (two Date Pickers); a time is needed ([[Time Input]]); a shell flyout only shows a month ([[Calendar Popup]]); the period is a count of days (a spin box with a unit).

## Anatomy

Field pair (always visible):

1. Start field: an outlined [[Text Field]] named "Start date", typed `####-##-##` as in the Date Picker.
2. Separator: an en dash, `on_surface_variant`, not focusable.
3. End field: an outlined Text Field named "End date".
4. Calendar button: an [[Icon Button]] (`calendar_month`) after the End field; it opens the popup.
5. Error line (only while invalid): one line under the pair, `body_small`, `error`, as in [[Validation]].

Popup (a [[Popup]] Flyout anchored under the pair, docked form of the Date Picker):

6. Presets column (only when `Presets` is set): a column of text [[Button]]s on the leading side, a 1 dp `outline_variant` divider after it.
7. Month panels: one or two, side by side. Each panel has a month title (`title_small`, `on_surface_variant`), a weekday row and a day grid of 6 rows by 7 columns. The previous-month button sits at the leading end of the first panel's title row, the next-month button at the trailing end of the last panel's.
8. Day cell: as the Date Picker (a circle with the number), plus the range band behind the cells of the range.
9. Range band: a strip as high as the day pitch, with a 2 dp bar along its bottom edge (the bar carries the range when the fill is not seen, see Accessibility).

## Variants

| Variant | Use | Differences |
|---|---|---|
| Two months (default) | a window wide enough, see Layout | two panels, consecutive months, one grid for the keyboard |
| One month (narrow) | a narrow window or a touch context | one panel; presets move above it as a wrapping row of buttons |
| Typed | the user knows both dates | the two fields are always editable; the popup is optional; no mode button |
| With presets | frequent periods | a column of buttons beside the calendar; opt-in by `Presets` |

## States

State layers per [[State Layers]] ([[ADR-0009 State layer percentages]], [[ADR-0013 Focus and pressed state layer 10 percent]]): hover 8, focus 10, pressed 10 percent. Fields take the states of the outlined [[Text Field]], preset buttons those of a text [[Button]]; day cells those of the [[Date Picker]] table (normal, today, outside, disabled, focused) with the rows below added.

| State of a day cell | Container | Mark | Number |
|---|---|---|---|
| Range start, range end | filled circle `primary` | the circle; the band reaches from the circle's center toward the other end | `on_primary` |
| Single-day range (start equals end) | filled circle `primary` | the circle, no band, no bar | `on_primary` |
| In range | band `surface_container_highest` | 2 dp bar `primary` along the bottom edge of the band; rounded cap at the first and last cell of a row | `on_surface` |
| Preview (end not chosen, day hovered or focused) | band `surface_container_highest` from the start to that day (either side) | dashed bar (4 dp on, 4 dp off, 2 dp high) `primary`; the previewed day has a 1 dp `primary` outline instead of a fill | `on_surface` |
| Start chosen, end not chosen | filled circle `primary` on the start day | no band until a day is hovered or focused | `on_primary` |
| Disabled by `Min`, `Max` or `Max_Span_Days` | none | none; no preview | `on_surface` at 38 percent |

Today and in-range are never carried by color alone: the bar and the cap shapes mark the range, the filled circles mark start and end ([WCAG 1.4.1](https://www.w3.org/TR/WCAG22/#use-of-color)). Today keeps its 1 dp `primary` outline inside the band. The focus ring (3 dp, offset 2 dp, `secondary`) is painted over the band.

## Tokens used

[[Color Roles]] (roles above; popup `surface_container_high`), [[Shape]] (popup `large` 16 dp, field `extra_small`, day and band ends `shape.full`), [[Typography]] (fields and days `body_medium`, `body_dense` at dense; month title `title_small`, `title_dense` at dense; weekdays `label_medium`; error `body_small`), [[Elevation]] (popup level 3), [[Motion]], [[Spacing and Density]], [[State Layers]], [[Focus Ring]], [[Iconography]].

## Sizing and density

The day pitch equals the control height of the level (rule of [[Date Picker]]). Panel width is 7 pitches; popup width is the panels, the panel gaps, the presets column and twice the padding; height is 8 pitches (title row, weekday row, 6 rows) plus twice the padding. The one-month width and the height equal the [[Calendar Popup]] sizes. All sizes are Tesserae design choices #needs-verification-as-design-choice (proposed ADR: Date Range Picker layout).

| Level | Pitch | Panel | Panel gap | Padding | Two months | One month | Presets column and gap | Height |
|---|---|---|---|---|---|---|---|---|
| default | 40 | 280 | 24 | 16 | 616 | 312 | 128 and 24 (two months 768) | 352 |
| compact | 32 | 224 | 16 | 12 | 488 | 248 | 112 and 16 (two months 616) | 280 |
| dense | 28 | 196 | 12 | 8 | 420 | 212 | 96 and 12 (two months 528) | 240 |

- Hit area of a day: the pitch square, at least 24 by 24 dp ([WCAG 2.2 SC 2.5.8](https://www.w3.org/TR/WCAG22/#target-size-minimum)); the band cells touch so the band is continuous. In a touch context the pitch is 48 dp and only one month shows.
- The fields are as high as the control height (40, 32, 28); text is `body_medium` at default and compact, `body_dense` at dense ([[ADR-0029 Desktop density and type scale]]); this is lower than the `body_large` of the [[Date Picker]] days at default (Deviations).

## Dimensions and defaults

Field values follow [[Text Field]], popup values the docked [[Date Picker]]; the layout sizes are design choices (#needs-verification-as-design-choice). The element is not built in any project.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| pair | height | `density.control_height` | 40 | 32 | 28 | [[Spacing and Density]], [[Text Field]] | tess-ui: yes (style height, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| pair | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] (between a field and the separator, and between the End field and the calendar button) | tess-ui: yes (style gap, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| field | min width | - | 112 | 104 | 96 | [[Date Picker]] typed form (ten characters) plus padding, design choice, proposed ADR: Date Range Picker layout | tess-ui: yes (style min_width, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| field | padding | `density.field_padding_x` | 8 12 8 12 | 6 8 6 8 | 4 8 4 8 | [[Text Field]], [[Spacing and Density]] | tess-ui: yes (style padding, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| field | border width | - | 1 | 1 | 1 | [[Text Field]] (2 when focused) | tess-ui: yes (style border_width, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| field | border color | `outline` | `outline` | `outline` | `outline` | [[Text Field]] (`primary` focused, `error` invalid) | tess-ui: yes (style border_color, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| field | corner radius | `shape.extra_small` | 4 | 4 | 4 | [[Shape]], [[Text Field]] | tess-ui: yes (style corner_radius, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| field | font | `body_medium` / `body_dense` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| calendar button | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[Spacing and Density]], [[Icon Button]] (container 40, 32, 28) | tess-ui: via widget icon size; tess-shell: n/a: element absent in tess-shell; tre: yes (width, height of the svg node) |
| popup | height | - | 352 | 280 | 240 | [[Spacing and Density]], Sizing table (8 pitches plus 2 paddings); design choice, proposed ADR: Date Range Picker layout | tess-ui: yes (style height, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| popup (two months) | min width | - | 616 | 488 | 420 | [[Spacing and Density]], Sizing table; design choice, proposed ADR: Date Range Picker layout | tess-ui: yes (style min_width, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| popup (one month) | min width | - | 312 | 248 | 212 | Sizing table, equal to [[Calendar Popup]] | tess-ui: yes (style min_width, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| popup | padding | `space.5` / `space.4` / `space.3` | 16 16 16 16 | 12 12 12 12 | 8 8 8 8 | [[Date Picker]] docked paddings, [[Spacing and Density]] | tess-ui: yes (style padding, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| popup | margin | `space.6` | 24 | 24 | 24 | window edge margin of the [[Date Picker]] dialog, applied to this popup; design choice, proposed ADR: Date Range Picker layout | tess-ui: yes (style margin, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (margin) |
| popup | gap | `space.6` / `space.5` / `space.4` | 24 | 16 | 12 | gap between panels and before the presets column; design choice, [[ADR-0002 Desktop density levels and target sizes]] | tess-ui: yes (style gap, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| popup | corner radius | `shape.large` | 16 | 16 | 16 | [md-comp-date-picker-docked](https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-comp-date-picker-docked.scss) | tess-ui: yes (style corner_radius, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| popup | elevation | `elevation.level3` | 3 | 3 | 3 | [md-comp-date-picker-docked](https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-comp-date-picker-docked.scss) | tess-ui: yes (style elevation, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (shadows) |
| month title row | height | `density.control_height` | 40 | 32 | 28 | [[Date Picker]] month bar | tess-ui: yes (style height, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| month title | font | `title_small` / `title_dense` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [md-comp-date-picker-modal](https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-comp-date-picker-modal.scss) (range month subhead `title_small`) | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| nav button | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[Spacing and Density]], [[Icon Button]] | tess-ui: via widget icon size; tess-shell: n/a: element absent in tess-shell; tre: yes (width, height of the svg node) |
| day cell | height | `density.control_height` | 40 | 32 | 28 | [[Date Picker]] day pitch rule | tess-ui: yes (style height, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| day cell | min height | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], WCAG 2.5.8 | tess-ui: yes (style min_height, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (min_height) |
| day cell | corner radius | `shape.full` | 20 | 16 | 14 | [[Shape]] (half the pitch) | tess-ui: yes (style corner_radius, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| day cell | font | `body_medium` / `body_dense` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| day cell | border width | - | 1 | 1 | 1 | [md-comp-date-picker-modal](https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-comp-date-picker-modal.scss) (today outline; also the preview end day) | tess-ui: yes (style border_width, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| day cell | border color | `primary` | `primary` | `primary` | `primary` | [md-comp-date-picker-modal](https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-comp-date-picker-modal.scss) | tess-ui: yes (style border_color, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| range band | height | `density.control_height` | 40 | 32 | 28 | [md-comp-date-picker-modal](https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-comp-date-picker-modal.scss) (range indicator height 40 equals the date container) | tess-ui: yes (style height, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| range band | corner radius | `shape.full` | 20 | 16 | 14 | [md-comp-date-picker-modal](https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-comp-date-picker-modal.scss) (range indicator shape full; caps at row ends) | tess-ui: yes (style corner_radius, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| range band bar | border width | - | 2 | 2 | 2 | [[Color Roles]], design choice, proposed ADR: range band color and bar (the shape cue that is not color alone) | tess-ui: yes (style border_width, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| range band bar | border color | `primary` | `primary` | `primary` | `primary` | [[Color Roles]], design choice, proposed ADR: range band color and bar | tess-ui: yes (style border_color, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| presets column | min width | - | 128 | 112 | 96 | [[Spacing and Density]], Sizing table (longest label "Last 30 days"); design choice, proposed ADR: Date Range Picker layout | tess-ui: yes (style min_width, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| preset button | height | `density.control_height` | 40 | 32 | 28 | [[Button]] (text variant), [[Spacing and Density]] | tess-ui: yes (style height, element not built); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |

## Layout and overflow

- Pair: Start field, separator, End field and calendar button in one row; the two fields share the width equally above their minimum. When the container is narrower than two minimum fields plus separator, gaps and button, the fields stack (End below Start, 8 dp apart, no separator) #needs-verification-as-design-choice.
- Popup: opens below the pair, left-aligned with the Start field, above when there is no room; it keeps the window margin of the table. Two panels show when the window width minus 2 times 24 dp is at least the two-month width of the level (with the presets column when set); otherwise one panel. At default that is a window of 664 dp (816 dp with presets).
- Two panels show consecutive months: the first panel's month, then the next. The previous and next buttons move both by one month. Days outside a panel's month are blank cells (the neighboring panel shows them); in the one-month form too, so a day is never drawn twice.
- The popup opens on the month of `Start`, else of today. A range that continues past the second panel is reached with the next button; the band ends at the last visible day.
- The popup never scrolls; its height is the same for every month (6 rows). Presets in the one-month form wrap above the panel, a line per control height plus 4 dp.
- Right-to-left layout: the band, the start-end order of the fields and the arrows mirror; not specified further #needs-verification.

## Behavior

Keys of the element (values are text, `year-month-day`, empty for none):

| Key | Default | Meaning |
|---|---|---|
| `Start`, `End` | empty | the range, inclusive; both set or both empty. A value set from code with only one date, or with `End` before `Start`, is ignored with one warning |
| `Min`, `Max` | none | earliest and latest selectable day (the `earliest` and `latest` of [[Date Picker]]) |
| `Max_Span_Days` | none | optional largest length of the range counted in days, both ends included (3 March to 9 March is 7 days) |
| `Presets` | empty | comma separated names from `TODAY`, `LAST_7_DAYS`, `LAST_30_DAYS`, `THIS_MONTH`; an unknown name is ignored with one warning; order as written |
| `First_Day_Of_Week` | locale, else `MONDAY` | `SUNDAY`, `MONDAY` or `SATURDAY`; name differs from `Week_Starts` (tess-ui Date Picker) and `Week_Start` ([[Calendar Popup]]) #needs-verification |
| `On_Change` | none | runs once per completed change, see Events |

- Selection order (pointer and keys): the first selection sets the start and clears the end (the draft); the second sets the end; a second selection before the start swaps them (the earlier day becomes `Start`, the first day `End`); the same day twice gives a one-day range; a selection after a complete range starts a new draft. A reversed range therefore cannot be produced in the popup. The popup opened from the End field with a `Start` set begins with the end to choose and keeps `Start`.
- Preview: while the start is set and the end is not, the band previews from the start to the day under the pointer, else to the focused day (before the start too). Leaving the grid removes it. The preview changes no value.
- Limits: days outside `Min` and `Max` are disabled. While the end is to choose and `Max_Span_Days` is set, every day more than that many days from the start (either side) is disabled. A preset whose range breaks `Min`, `Max` or `Max_Span_Days` is disabled (never clipped), with the reason as its description.
- Commit: the second selection commits and closes the popup (docked rule of the [[Date Picker]]); the draft start alone is never written. A preset commits at once and closes. Escape, a press outside and window focus loss close without writing and drop the draft.
- Presets (with today the current day): `TODAY` is today to today; `LAST_7_DAYS` is today minus 6 days to today; `LAST_30_DAYS` is today minus 29 days to today; `THIS_MONTH` is the first to the last day of the current month. Labels: "Today", "Last 7 days", "Last 30 days", "This month".
- Typed mode ([[Validation]]): a field is checked on commit (Enter, Tab, focus leaving), not per key; after an error it re-validates on every change. A valid pair commits; the text never coerces. Messages sit in the error line and name the other field: invalid or out-of-range text "Enter a date as year-month-day between {Min} and {Max}" (as the Date Picker); end before start "End date must be on or after the start date {start}" (or "Start date must be on or before the end date {end}" when Start was changed last); too long "The period is at most {Max_Span_Days} days"; one field empty "Enter an end date, or clear both dates" (or start). Only the field changed last shows the error state. Both empty is a valid empty range when the element is optional; a required row ([[Form Row]]) reports "Enter a start and an end date". The typed text stays on error and `Start` and `End` keep their last valid values.
- Keyboard: Tab order: Start field, End field, calendar button; Alt+Down in either field opens the popup (the button opens it with Enter and Space). In the popup the order is presets (one Tab stop, Up and Down move, Enter and Space apply), previous month, next month, the grid (one Tab stop across both panels); Tab wraps inside the popup, Escape closes and returns focus to the opener.
- Grid keys are those of the [[Date Picker]] table (AC-DTP-3): the focused day moves across the border between the panels and the shown months shift by one when it leaves the outer panel; Page Up and Page Down move both panels by a month with the clamp rule; Shift+Page Up and Shift+Page Down by a year; Home and End go to the first and last day of the week (per `First_Day_Of_Week`); Enter and Space select the focused day as above. Initial focus: the start day, else today, else the nearest enabled day.
- Touch: a tap selects; tap targets are 48 dp.
- Events: `On_Change` runs once with `Start` and `End` after the second selection, a preset, or a valid typed commit (also when both are cleared); not after the first selection, not on Escape, not when code sets `Start` or `End`.

## Tooltip and overlay behavior

- The popup is a [[Popup]] Flyout (not modal, focused); it closes on Escape, a press outside, window focus loss and after a commit. Focus on open: the focused day (see Behavior); on close: the field or button that opened it.
- Tooltips ([[ADR-0004 Tooltip rule]], [[Tooltip]]): the calendar button "Choose dates", the previous and next buttons "Previous month" and "Next month", 500 ms after hover and at once on keyboard focus. Fields, day cells, preset buttons (visible labels) and the band carry none.

## Motion

The popup opens and closes per [[Popup]] and the docked [[Date Picker]] (no slide). Months change in one frame; the band and the preview change in one frame with the pointer, no animation. State layers follow [[State Layers]]; color changes at most 150 ms (`short3`, [[Motion]]). Reduced motion: no fades ([[14 Accessibility Basics]]).

## Accessibility

- Pair: a `group` named by the row label, else "Date range"; fields are `textbox` named "Start date" and "End date" with the description "Year-month-day, for example 2026-03-03"; invalid and the error description as in [[Validation]]; the calendar button is a `button` named "Choose dates".
- Popup: role `dialog`, name "Choose date range", not modal. Each panel is a `grid` named by its month title with `columnheader` cells with full weekday names, a `row` per week and a `gridcell` per real day; blank cells are not exposed; one gridcell across both panels has tab index 0. The grid roles are an engine request ([[UXREQ-004 Accessibility roles]]; tre has none today).
- Day name: the full date as the [[Date Picker]] ("Tuesday, 3 March 2026"), then ", range start", ", range end" or ", in range"; start and end have `selected` true, in-range days do not (tre has no range state, the name carries it, candidate request #needs-verification); today has `current` date; disabled days have `disabled` and the description "Outside the allowed dates" or "More than {Max_Span_Days} days from the start".
- Presets: a `group` named "Quick ranges"; each button is named by its label and described by its range ("March 3 to March 9").
- Announcements (polite, once each): after the first selection "Start date March 3, choose an end date"; when the range changes (second selection, preset, typed commit) "March 3 to March 9, 7 days" ("March 3, 1 day" for one day; "Date range cleared" when emptied); a change of the shown months once as the new titles ("April 2026 and May 2026"). Typing in a field and moving the preview announce nothing beyond the focused day's name.
- Contrast: day numbers (including in-range) against the container and the band at least 4.5 to 1; `on_primary` against `primary` at least 4.5 to 1; the bar, the start and end circles and the focus ring against the container at least 3 to 1 ([WCAG 1.4.11](https://www.w3.org/TR/WCAG22/#non-text-contrast)); the band fill alone is not required to reach 3 to 1 because the bar and the circles carry the range.
- Targets: Sizing section; see [[14 Accessibility Basics]] and [[Accessibility Rules]].

## Dark and light

All roles; follows the scheme ([[Theme Following the System]]). AC-DRP-16 runs in both.

## Defaults

Two-month popup under the pair, density from the container, `Start` and `End` empty (optional), no `Min`, `Max`, `Max_Span_Days` or `Presets`, `First_Day_Of_Week` from the locale (else Monday), no `On_Change`, popup on the month of today.

## Acceptance criteria

- [ ] AC-DRP-1 (token test): field and day heights, popup padding, panel gap, popup width for two months and for one month, popup height and presets column width equal the Sizing table at each level (default 40, 16, 24, 616, 312, 352, 128; compact 32, 12, 16, 488, 248, 280, 112; dense 28, 8, 12, 420, 212, 240, 96). Pass: all values equal.
- [ ] AC-DRP-2 (geometry check): at default density a window 664 dp wide shows two panels and 663 dp wide shows one; with `Presets` the limit is 816 dp; with one panel the presets sit above it; each panel has 6 rows by 7 columns and the popup height equals the table. Pass: panel counts, bounds and heights equal.
- [ ] AC-DRP-3 (scripted input): selection order: click 5 March then 9 March gives `Start` 5 March and `End` 9 March; click 9 then 5 gives the same pair; click 5 twice gives a one-day range; a third click starts a new draft with `End` empty; the popup closes only after the second click. Pass: values and popup state equal at each step.
- [ ] AC-DRP-4 (scripted input): preview: with the start chosen, hovering 12 March (and focusing it by keys) shows the band from the start to 12 March, hovering 2 March shows the band from 2 March to the start, leaving the grid removes it; no value changes. Pass: the set of days with the preview state equals the expected list.
- [ ] AC-DRP-5 (pixel check): start and end days are filled `primary` circles with `on_primary` numbers; in-range days carry the band `surface_container_highest` and a 2 dp `primary` bar along the bottom; a row break gets rounded caps; a one-day range has circle only; with the band fill painted as the container color the bar still marks every in-range day. Pass: pixels equal within 1 per 8-bit channel.
- [ ] AC-DRP-6 (scripted input): with `Min` and `Max` the days outside are disabled and skipped by arrows; with `Max_Span_Days` 7 and start 10 March while the end is to choose, 4 March and 16 March are enabled and 3 March and 17 March are disabled; a preset that breaks a limit is disabled. Pass: enabled state per day and per preset equals the expectation.
- [ ] AC-DRP-7 (scripted input): in the grid the keys of AC-DTP-3 work across both panels: Right from the last day of the first panel's month focuses the first day of the second panel's month; Right from the last day of the second panel shifts both panels by one month; Page Down shifts both by one month with the clamp rule. Pass: focused ISO date and shown months equal.
- [ ] AC-DRP-8 (scripted input): Enter on a focused day sets the start, then Enter on another focused day sets the end, commits and closes with focus on the opener; Escape after the first Enter closes and leaves `Start` and `End` as before the open. Pass: values, popup state and focus owner equal.
- [ ] AC-DRP-9 (scripted input): Tab order is Start field, End field, calendar button; Alt+Down opens the popup from either field; in the popup Tab visits presets (one stop, Up and Down move), previous, next, the grid (one stop for both panels), then wraps; opened from the End field with a `Start` set the next selection sets `End`. Pass: focus owner sequence and values equal.
- [ ] AC-DRP-10 (scripted input): with today 2026-03-15, the presets give `TODAY` 2026-03-15 to 2026-03-15, `LAST_7_DAYS` 2026-03-09 to 2026-03-15, `LAST_30_DAYS` 2026-02-14 to 2026-03-15, `THIS_MONTH` 2026-03-01 to 2026-03-31; a press commits once and closes; the buttons appear in the written order; an unknown name is ignored; with `Presets` empty no column exists. Pass: dates, order, counts and popup state equal.
- [ ] AC-DRP-11 (scripted input): typed mode: a valid pair commits once; End 2026-03-01 with Start 2026-03-05 shows "End date must be on or after the start date 2026-03-05" under the pair, only the End field in error, text kept, `Start` and `End` unchanged, no `On_Change`; correcting the text clears the error on the next change; a malformed or out-of-range date shows the Date Picker message; a span over `Max_Span_Days` shows its message. Pass: messages, error flags and values equal.
- [ ] AC-DRP-12 (scripted input): empty handling: both fields empty is valid when optional and runs `On_Change` once with empty values; one field filled shows "Enter an end date, or clear both dates" on commit and writes nothing; a required row shows "Enter a start and an end date". Pass: messages, values and event counts equal.
- [ ] AC-DRP-13 (scripted input): `On_Change` runs once after the second selection, once after a preset and once after a valid typed commit; it does not run after the first selection, after Escape, after an outside press or when code sets `Start` and `End`; code that sets `End` before `Start` or only one date is ignored with one warning. Pass: event counts and values equal.
- [ ] AC-DRP-14 (AT tree assertion): the pair is a `group`, the fields are `textbox` named "Start date" and "End date", the popup is a non-modal `dialog`; each panel is a `grid` named by its month; each real day is a `gridcell` named by the full date plus ", range start", ", range end" or ", in range"; only start and end are `selected`; today has current `date`; disabled days carry the description; blank cells are absent. Pass: all equal.
- [ ] AC-DRP-15 (AT tree assertion): live regions announce once, politely: "Start date March 3, choose an end date" after the first selection; "March 3 to March 9, 7 days" after the second; "Date range cleared" when emptied; the new month titles once per month change; typing a field announces nothing per key. Pass: announcement texts and counts equal.
- [ ] AC-DRP-16 (contrast script): light and dark, day numbers against the container and the band at least 4.5 to 1; `on_primary` against `primary` at least 4.5 to 1; bar, circles and focus ring against the container at least 3 to 1; state layers 0.08, 0.10, 0.10. Pass: ratios at or above the limits and opacities equal.
- [ ] AC-DRP-17 (scripted input): the popup opens below the pair (above when there is no room), closes on Escape, a press outside and window focus loss, returns focus to the opener; hover the calendar button 600 ms: exactly its tooltip shows; hover a day 1000 ms: none. Pass: bounds, popup state, focus owner and tooltip count equal.
- [ ] AC-DRP-18 (scripted input): `First_Day_Of_Week` `MONDAY`, `SUNDAY` and `SATURDAY` order the weekday row and set Home and End to the week's first and last day (Saturday 5 December 2026: Monday week 30 November and 6 December); month and weekday names follow the locale. Pass: strings and ISO dates equal.

## Status in code

| Project | Path | Status per spec |
|---|---|---|
| tess-ui | `tess-ui:src/tess_ui/views/DatePicker_View.tdl`, `tess-ui:docs/components/date-pickers.md` | absent: the Date Picker has a single `Selected` date, `Earliest`, `Latest` and `Week_Starts`; the docs list "Not built: a range picker"; searched `range` in the view (only the expression function `range(7)` and `range(42)` for the grid); no AC met |
| tess-shell | none | absent (searched `tess-shell` origin/main for "date range" and "DateRange": no hits) |
| tre | `tre:docs/reference/node.md` | not applicable: `selected`, `current` and live regions exist; no `grid`, `row`, `gridcell`, `columnheader` roles and no modal flag ([[UXREQ-004 Accessibility roles]]); no range state |

Read at `github/main` and `origin/main`, not run.

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| Range band `surface_container_highest` with a 2 dp `primary` bar and `on_surface` numbers (Material Web: `secondary_container` band, `on_secondary_container` numbers) | the band must not read as an accent and needs a shape cue that is not color alone; proposed ADR: range band color and bar #needs-verification-as-design-choice | [[ADR-0006 MD3 baseline with named Expressive adoptions]] |
| Docked field pair with a popup of two months; MD3 range picker is modal (not verified #needs-verification) | desktop forms, typed entry beside the calendar | [[ADR-0006 MD3 baseline with named Expressive adoptions]] |
| Text `body_medium` and `body_dense` (14/20 and 13/18) in the days; the Date Picker days use `body_large` | desktop type scale, two panels fit a window | [[ADR-0029 Desktop density and type scale]] |
| Pitch 40, 32, 28 dp (MD3 date 40 dp, docked 48 dp) | desktop density | [[ADR-0002 Desktop density levels and target sizes]] |
| Outside-month days are blank, no year list | two panels show neighbors; years by Shift+Page keys and typing | [[ADR-0006 MD3 baseline with named Expressive adoptions]] |
| Presets column; keys and range rules | MD3 gives none | [[ADR-0006 MD3 baseline with named Expressive adoptions]] |

## Sources

- Material Web tokens, [date picker modal](https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-comp-date-picker-modal.scss) (verified 2026-12-08): range indicator container height 40 px, color `secondary_container`, shape full, in-range number `on_secondary_container`, month subhead `title_small` `on_surface_variant`, range header 128 px; [docked](https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-comp-date-picker-docked.scss).
- [Material Components Android DatePicker](https://github.com/material-components/material-components-android/blob/master/docs/components/DatePicker.md): range variant. The m3.material.io page is unreadable by tools.
- [WAI-ARIA APG date picker dialog](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/examples/datepicker-dialog/) and [grid](https://www.w3.org/WAI/ARIA/apg/patterns/grid/); [WCAG 2.2](https://www.w3.org/TR/WCAG22/) SC 1.4.1, 1.4.11, 2.5.8, 3.3.1.
- Base rules: [[Date Picker]] (AC-DTP-3 keys), [[Calendar Popup]] (one-month sizes), [[Text Field]], [[Validation]] (rules 1 to 3, 10, 12).
- Code: `tess-ui:src/tess_ui/views/DatePicker_View.tdl`, `tess-ui:docs/components/date-pickers.md`, `tre:docs/reference/node.md`.
