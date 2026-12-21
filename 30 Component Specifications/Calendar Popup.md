---
title: Calendar Popup
type: component
status: draft
owner: phil
created: 2026-12-04
updated: 2026-12-04
tags: [component, popup, shell, module, calendar, grid, tesserae-specific]
related: ["[[Clock Module]]", "[[Date Picker]]", "[[Popup]]", "[[Popup Window]]", "[[Anchored Placement]]", "[[Icon Button]]", "[[Tooltip]]", "[[Keyboard Navigation]]", "[[Selection]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[State Layers]]", "[[Focus Ring]]", "[[Iconography]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[Deviations from MD3]]", "[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0025 Shell outline and high contrast status colors, accent never text]]", "[[ADR-0027 Shell popup and tooltip fade]]", "[[ADR-0029 Desktop density and type scale]]", "[[ADR-0031 Platform scope, Linux only until the frameworks are stable]]"]
depends_on: ["[[Popup]]", "[[Clock Module]]", "[[Date Picker]]", "[[Color Roles]]", "[[Spacing and Density]]", "[[Focus Ring]]", "[[ADR-0027 Shell popup and tooltip fade]]", "[[ADR-0029 Desktop density and type scale]]"]
---

# Calendar Popup

> [!info] Summary
> The popup the [[Clock Module]] opens: one month as a grid of 6 weeks by 7 days, with previous and next month buttons, in which the user moves by keyboard or pointer and picks a day. Counterpart: the docked variant of the Material Design 3 [date picker](https://m3.material.io/components/date-pickers/overview), specified in [[Date Picker]]; this note records every difference. Status in code: not built (planned, tess-shell, 2026-12-04); read at origin/main, not run.

## Purpose

The clock in the Bar shows the time and, in its tooltip, today's date. A person who wants to see which weekday the 19th falls on, or which week it is, presses the clock and reads the month. The popup is a quick look first and a day picker second: it opens on today, moves by the APG grid keys, and a selection tells the host which day was chosen. Linux only ([[ADR-0031 Platform scope, Linux only until the frameworks are stable]]).

## When to use and not

- Use when: the shell shows a month from the Clock Module, or a shell module needs a month grid in a [[Popup]].
- Do not use when: a date is a form value with typed entry, a modal dialog, an earliest/latest range or a footer with OK and Cancel ([[Date Picker]]); a time is needed (the Time Picker is not specified for the shell); events, alarms or an agenda are needed (not in v1).
- The popup is a flyout ([[Popup]] variant Flyout): non-modal, focused, closed by Escape or an outside press. It has no footer: a day press or Enter selects at once.

## Anatomy

1. Popup body: the [[Popup]] surface (`surface_container`, `shape.medium`, `elevation.level2`) that holds parts 2 to 5. Accessible role `dialog`, name "Calendar".
2. Header: month and year title (`title_small`, `on_surface`; "December 2026") at the leading edge, then a previous-month and a next-month [[Icon Button]] (`chevron_left`, `chevron_right`) at the trailing edge. Height = the control height of the density.
3. Weekday row: seven column headers, narrow names ("M T W T F S S", locale), `label_medium`, `on_surface_variant`; with `Show_Week_Numbers` a blank corner cell first.
4. Day grid: 6 rows of 7 day cells, always 42 cells; the first row is the week that holds the 1st of the shown month, so the last 1 to 13 cells show the next month. With `Show_Week_Numbers` an eighth column (leading) holds the week number of each row.
5. Day cell: a circle (diameter = the day pitch) with the day number (`density.font_body`), the state layer over the circle, and one of the marks of the States section. Days of the previous and next month are shown, in `on_surface_variant`.
6. Focus ring: 3 dp `secondary`, offset 2 dp, around the focused day ([[Focus Ring]]).

## Variants

| Variant | Use | Differences |
|---|---|---|
| Clock calendar (the shipped use) | opened by pressing or by Enter on the clock | opens on today; a selection closes the popup |
| `Show_Week_Numbers: true` | people who plan by week | one more column, one more pitch of width; the height does not change |
| `Week_Start` | `MONDAY`, `SUNDAY` or `SATURDAY` | order of the weekday row and of the days in every row; `Home` and `End` follow it; default from the locale (en_US SUNDAY, de_DE MONDAY, ar_EG SATURDAY), else `MONDAY` |

Differences from the [[Date Picker]] (docked and modal; each is also a row in Deviations):

| Aspect | [[Date Picker]] | Calendar Popup |
|---|---|---|
| Shape of the use | a form value, modal or docked under a field | a shell flyout opened from a module, never modal |
| Header | docked: month and year menu button plus arrows; modal: date headline and mode button | month and year title (no action in v1) plus arrows |
| Year list and typed mode | year list, typed entry | none; years move with Shift+PageUp and Shift+PageDown |
| Footer, `earliest`, `latest`, disabled days | Cancel and OK, range limits, disabled days skipped | none: every day is enabled; a selection acts at once |
| Commit | modal: OK; docked: selection | selection (Enter, Space, press) and close in the clock use |
| Today | 1 dp `primary` outline, number `primary` | 1 dp `primary` ring, number stays `on_surface` (accent never text, [[ADR-0025 Shell outline and high contrast status colors, accent never text]]), plus the accessible text "today" |
| Weekday initials | `body_large` | `label_medium` `on_surface_variant`, full name as the column header's name |
| Week numbers | none | optional column |
| Container | modal `surface_container_high`, 28 dp; docked 16 dp, level 3 | `surface_container`, `shape.medium` 8 dp, level 2 (the shell Popup) |
| Size | 40/32/28 pitch, width 328 or 280 | 40/32/28 pitch, width 312/248/212 |
| Start of week | the locale's, Sunday in tess-ui | `Week_Start` key |
| Motion | none for the docked picker beyond layers | fade 200 ms ([[ADR-0027 Shell popup and tooltip fade]]) |

## States

State layers: hover 8, pressed 10 percent, focus ring as [[Focus Ring]] ([[State Layers]]). Colors as the [[Date Picker]] day cell, with the changes above.

| State of a day cell | Container | Mark | Number | State layer color |
|---|---|---|---|---|
| Normal | none | none | `on_surface` | `on_surface_variant` |
| Outside the shown month | none | none | `on_surface_variant` | `on_surface_variant` |
| Today | none | ring 1 dp `primary` at the circle edge, and the accessible text "today" | `on_surface` | `primary` |
| Selected | filled circle `primary` | filled circle, and the `selected` state | `on_primary` | `on_primary` |
| Today and selected | filled circle `primary` | inset ring 1 dp `on_primary`, 3 dp inside the circle edge (a `primary` ring on a `primary` fill would not show) #needs-verification-as-design-choice | `on_primary` | `on_primary` |
| Focused (keys) | as the state | focus ring 3 dp `secondary`, offset 2 dp, painted over the neighbors; the ring marks the day the keys move | as the state | layer 10 percent |
| Hover, pressed | as the state | layer 8 and 10 percent | as the state | as the state |
| Nav button focused, hovered, pressed | as [[Icon Button]] | as [[Icon Button]] | `on_surface_variant` icon | [[State Layers]] |

Today and selected are never carried by color alone: today has the ring and the text "today", selected has the filled circle and the `selected` state ([WCAG 1.4.1](https://www.w3.org/TR/WCAG22/#use-of-color)). A day outside the month is dimmed and still a real day: it can be focused and selected.

## Tokens used

- Color: roles as in the States table ([[Color Roles]]); accent colors carry the ring, the circle and the focus ring, never text, except `on_primary` on its own fill.
- Type: title `title_small` (compact; `title_dense` at dense, default uses `title_small`), weekday and week number `label_medium`, day numbers `density.font_body` (`body_large`, `body_medium`, `body_dense`) ([[Typography]], [[ADR-0029 Desktop density and type scale]]).
- Shape: popup `shape.medium` (8 dp); day circle and nav buttons `shape.full` ([[Shape]]).
- Elevation: popup `elevation.level2` ([[Elevation]]).
- Motion: popup fade 200 ms, no slide ([[ADR-0027 Shell popup and tooltip fade]], [[Motion]]).
- Spacing and density: [[Spacing and Density]]; density is a property of the popup and equals the Clock module's ([[ADR-0029 Desktop density and type scale]]).

## Sizing and density

The day pitch equals `density.control_height`; the popup is seven pitches (eight with week numbers) plus twice the padding wide. The ring of the focused day reaches 5 dp (offset 2 plus width 3) beyond the circle, so the padding is at least 8 dp at every density and the ring is never clipped.

| Level | Day pitch (cell, circle, hit area) | Header height | Weekday row | Grid (6 rows) | Padding | Width | Height |
|---|---|---|---|---|---|---|---|
| default | 40 dp | 40 dp | 40 dp | 280 by 240 dp | 16 dp | 312 dp | 352 dp |
| compact (shell default) | 32 dp | 32 dp | 32 dp | 224 by 192 dp | 12 dp | 248 dp | 280 dp |
| dense | 28 dp | 28 dp | 28 dp | 196 by 168 dp | 8 dp | 212 dp | 240 dp |

- With `Show_Week_Numbers` the width grows by one pitch (352, 280, 240 dp); the height is the same.
- The height is the same for every month: the grid always has 6 rows, so the popup never changes height when the month changes.
- Hit area of a day: the pitch square (at least 24 by 24 dp, [WCAG 2.2 SC 2.5.8](https://www.w3.org/TR/WCAG22/#target-size-minimum)); cells touch and do not overlap. Hit area of a nav button: its container (40, 32, 28 dp).
- Placement: anchored to the Clock Module's rectangle ([[Anchored Placement]]), centered on it, shifted so that the popup keeps 8 dp from the screen edge ([[Popup]], [[ADR-0027 Shell popup and tooltip fade]]); opens below a top Bar and above a bottom Bar.
- The default density column is the touch size; the shell default is `compact` ([[ADR-0029 Desktop density and type scale]]). These sizes are Tesserae design choices #needs-verification-as-design-choice.

## Dimensions and defaults

Rows are for `Show_Week_Numbers: false`. Design choices carry #needs-verification-as-design-choice; the day pitch follows [[Date Picker]] (pitch = control height). The shell popup rules are [[Popup]].

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| popup | height | - | 352 | 280 | 240 | Sizing table: padding + header + weekday row + 6 pitches; design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via Density of the Clock module (not built); tre: n/a: element absent in tre |
| popup | min width | - | 312 | 248 | 212 | Sizing table: 7 pitches + 2 padding, +1 pitch with week numbers; design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via Density of the Clock module (not built); tre: n/a: element absent in tre |
| popup | padding | `space.5` / `space.4` / `space.3` | 16 16 16 16 | 12 12 12 12 | 8 8 8 8 | [[Date Picker]] docked paddings (16, 12, 8), [[Spacing and Density]], design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via Density of the Clock module (not built); tre: n/a: element absent in tre |
| popup | margin | `space.3` | 8 | 8 | 8 | edge margin to the screen, [[Popup]], [[ADR-0027 Shell popup and tooltip fade]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (popup edge margin setting of the shell, not built for this popup); tre: n/a: element absent in tre |
| popup | gap | `space.0` | 0 | 0 | 0 | [[Date Picker]] (header, weekday row and grid sit directly below each other) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | border width | - | 0 | 0 | 0 | [[Popup]] (the surface has no border; the shadow separates it) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | border color | - | N/A: the popup draws no border | N/A: as in Default | N/A: as in Default | [[Popup]], [[Color Roles]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | corner radius | `shape.medium` | 8 | 8 | 8 | [[Popup]] Flyout variant, [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | elevation | `elevation.level2` | 2 | 2 | 2 | [[Popup]], [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| header | height | `density.control_height` | 40 | 32 | 28 | [[Spacing and Density]], design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via Density of the Clock module (not built); tre: n/a: element absent in tre |
| header | gap | `space.0` | 0 | 0 | 0 | [[Icon Button]] (the two nav buttons touch; their 40, 32, 28 dp containers are the hit areas) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| header title | font | `title_small` / `title_dense` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| nav button | height | `density.icon_button_container` | 40 | 32 | 28 | [[Spacing and Density]], [[Icon Button]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via Density of the Clock module (not built); tre: n/a: element absent in tre |
| nav button | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[Spacing and Density]], [[Iconography]] (`chevron_left`, `chevron_right`) | tess-ui: n/a: element absent in tess-ui; tess-shell: via Density of the Clock module (not built); tre: n/a: element absent in tre |
| nav button | corner radius | `shape.full` | 20 | 16 | 14 | [[Icon Button]], [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| weekday row | height | `density.control_height` | 40 | 32 | 28 | Sizing table, design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via Density of the Clock module (not built); tre: n/a: element absent in tre |
| weekday row | font | `label_medium` | 12/16/500/0.5 | 12/16/500/0.5 | 12/16/500/0.5 | [[Typography]] (a narrow name of one character; the color is `on_surface_variant`) | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| week number column | min width | `density.control_height` | 40 | 32 | 28 | one pitch, only with `Show_Week_Numbers`; design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Show_Week_Numbers shows it, not built); tre: n/a: element absent in tre |
| day grid | gap | `space.0` | 0 | 0 | 0 | [[Date Picker]] (cells are one pitch wide and high and touch) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| day cell | height | `density.control_height` | 40 | 32 | 28 | [[Date Picker]] day pitch rule, design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via Density of the Clock module (not built); tre: n/a: element absent in tre |
| day cell | min width | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], [WCAG 2.2 SC 2.5.8](https://www.w3.org/TR/WCAG22/#target-size-minimum) | tess-ui: n/a: element absent in tess-ui; tess-shell: no hook (fixed by the module, not built); tre: n/a: element absent in tre |
| day cell | min height | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], [WCAG 2.2 SC 2.5.8](https://www.w3.org/TR/WCAG22/#target-size-minimum) | tess-ui: n/a: element absent in tess-ui; tess-shell: no hook (fixed by the module, not built); tre: n/a: element absent in tre |
| day cell | padding | `space.0` | 0 0 0 0 | 0 0 0 0 | 0 0 0 0 | [[Spacing and Density]] (the circle fills the cell; the number is centered) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| day cell | margin | - | N/A: cells touch; the grid sets the pitch | N/A: as in Default | N/A: as in Default | [[Date Picker]] | tess-ui: n/a: element absent in tess-ui; tess-shell: no hook (fixed by the module, not built); tre: n/a: element absent in tre |
| day cell | corner radius | `shape.full` | 20 | 16 | 14 | [[Shape]], [[Date Picker]] (circle) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| day cell | font | `density.font_body` | 16/24/400/0.5 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| day cell | border width | - | 1 | 1 | 1 | today ring, [[Date Picker]] today outline (1 dp); other days 0 | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| day cell | border color | `primary` | `primary` | `primary` | `primary` | today ring, [[Date Picker]]; `on_primary` inset ring when today is also selected | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| day cell | icon size | - | N/A: the day cell has no icon | N/A: as in Default | N/A: as in Default | [[Calendar Popup]] Anatomy | tess-ui: n/a: element absent in tess-ui; tess-shell: no hook (no icon in the cell, not built); tre: n/a: element absent in tre |
| day cell | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: no hook (fixed by the module, not built); tre: n/a: element absent in tre |
| day cell focus ring | border width | - | 3 | 3 | 3 | [[Focus Ring]] (offset 2 dp outward) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the shell's focus ring theme entry (not built); tre: n/a: element absent in tre |
| day cell focus ring | border color | `secondary` | `secondary` | `secondary` | `secondary` | [[Focus Ring]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the shell's focus ring theme entry (not built); tre: n/a: element absent in tre |

## Layout and overflow

- Header: title fills and starts at the popup padding; the two nav buttons are at the trailing edge, previous left of next. A title is never truncated: the longest English title ("September 2026") fits at 14 sp in the 280 dp grid width; a longer locale title ends in an ellipsis and its full text is the accessible name of the title.
- Columns: seven equal columns of one pitch; weekday row and grid share the columns. With `Show_Week_Numbers` the first column is the week number, then seven day columns.
- Week numbers: ISO 8601 week of the row's Thursday, for every `Week_Start` #needs-verification-as-design-choice (undecided: the week number rule for `SUNDAY` and `SATURDAY` weeks; the ISO rule is the proposed default).
- Day numbers are one or two digits and never truncate. The popup never scrolls: no scrollbar ([[ADR-0003 Scrollbar rule]] not applicable).
- Right-to-left layout, locale digit shapes: not specified #needs-verification.

## Behavior

- Pointer: a press on a day shows the pressed layer; release inside selects it and closes the popup in the clock use. A press on a day of the previous or next month selects it. A press on a nav button shows the month before or after, keeping the focused day number (clamped, see the rule below), and the popup stays open. A press on the title does nothing in v1. A press outside the popup closes it (no selection; focus goes where the press landed). A press on the clock while the popup is open closes it #needs-verification-as-design-choice.
- Keyboard: the grid follows the roving grid pattern of the [WAI-ARIA APG date picker dialog](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/examples/datepicker-dialog/) and [grid](https://www.w3.org/WAI/ARIA/apg/patterns/grid/). The keys act on the focused day, which is the one the focus ring shows:

| Key (grid focused) | Result | Example (focused day before, `Week_Start: MONDAY` unless stated) |
|---|---|---|
| Right, Left | next, previous day; across a month edge the grid shows the neighboring month | Right from 31 Dec 2026 goes to 1 Jan 2027; Left from 1 Dec 2026 goes to 30 Nov 2026 |
| Down, Up | same weekday in the next, previous week; across a month edge the month changes | Down from 28 Dec 2026 goes to 4 Jan 2027; Up from 3 Dec 2026 goes to 26 Nov 2026 |
| Page Down, Page Up | same day number in the next, previous month; if that month is shorter, its last day (the clamp rule) | Page Down from 31 Jan 2026 goes to 28 Feb 2026; Page Up from 31 Mar 2026 goes to 28 Feb 2026 |
| Shift+Page Down, Shift+Page Up | same month and day number in the next, previous year; if absent, the last day of that month (the clamp rule) | Shift+Page Down from 29 Feb 2028 goes to 28 Feb 2029; Shift+Page Up from 29 Feb 2028 goes to 28 Feb 2027 |
| Home, End | first and last day of the focused day's week (per `Week_Start`) | from Saturday 5 Dec 2026: MONDAY Home 30 Nov, End 6 Dec; SUNDAY Home 29 Nov, End 5 Dec; SATURDAY Home 5 Dec, End 11 Dec |
| Enter, Space | selects the focused day, sets `Selected`, raises the select event once; in the clock use the popup then closes and focus returns to the Clock Module | Enter on 5 Dec 2026: `Selected` is 2026-12-05, popup closed |
| Escape | closes without selecting; focus returns to the Clock Module | `Selected` unchanged |
| T | moves the focus to today (changing the month if needed); does not select | from 31 Jan 2026 with today 5 Dec 2026, T focuses 5 Dec 2026 and shows December 2026 |
| Tab, Shift+Tab | next, previous Tab stop: previous-month button, next-month button, the grid (one stop: the focused day); Tab from the grid wraps to the previous-month button and Shift+Tab from that button to the grid (the popup holds the focus until it closes) | |

- Clamp rule: moving by month or by year keeps the day number; when the target month has fewer days, the last day of the target month is used. The clamp is not remembered: Page Down twice from 31 Jan 2026 gives 28 Feb 2026, then 28 Mar 2026.
- Edge of time: the grid supports the proleptic Gregorian calendar from year 1 to 9999; at the first and last day a key that would leave the range does nothing #needs-verification-as-design-choice.
- Keys act on the grid only when the grid has focus; on a nav button Enter and Space press it, and T, Home and End do nothing.
- Opening focus: the popup opens on the month of today with today focused; if the shown month does not contain today (a host that opens another month), the selected day, else the 1st of the shown month.
- Selection in the clock use: `Selected` is a marker the host or the user sets; it is shown while it lies in the shown month. Opening a new popup starts with the `Selected` the host passes (none by default); the popup does not remember a selection by itself.
- Touch: a tap on the day cell selects; the hit area is the pitch square.
- Reduced motion, locale: see Motion and Layout.

## Tooltip and overlay behavior

- The popup is a [[Popup]] (Flyout) anchored to the Clock Module; it takes the keyboard on open, closes on Escape, on a selection and on an outside press, and releases the keyboard no later than the end of the close ([[ADR-0027 Shell popup and tooltip fade]]). Only one popup of the shell is open at a time.
- Tooltips: each nav button shows "Previous month" or "Next month" 500 ms after hover and at once on keyboard focus ([[ADR-0004 Tooltip rule]], the smallest control owns the tooltip). Day cells, the grid, the header and the popup carry none. The Clock Module's date tooltip is not shown while the popup is open #needs-verification-as-design-choice.
- Focus on open: today (see Behavior). Focus on close: the Clock Module, after Escape and after a selection; after an outside press the target of that press.

## Motion

- Open: `Animation: FADE`, 200 ms (`short4`), no slide; with reduced motion the popup appears at once ([[ADR-0027 Shell popup and tooltip fade]], [[14 Accessibility Basics]]).
- Close by selection, Escape or an outside press: at once, no fade-out ([[ADR-0027 Shell popup and tooltip fade]]).
- The month changes in one frame: no slide, no cross-fade, no change of height. State layers follow [[State Layers]]; color changes at most 150 ms (`short3`, [[Motion]]).

## Accessibility

- Popup: role `dialog`, name "Calendar", not modal; the keyboard is held until it closes.
- Title: a live region, polite; its text is the month and year ("December 2026"). The grid's accessible name is the title text.
- Grid: role `grid`; the weekday row is a `row` of `columnheader` cells whose names are the full weekday ("Monday"; the visible narrow letter is not the name); each week is a `row`; each day is a `gridcell` with the full date as its name and `selected` true on the selected day; roving focus: only the focused day has tab index 0.
- Day name: the full date in the locale, "Saturday, 5 December 2026", then ", today" on today and ", selected" on the selected day ("Saturday, 5 December 2026, today, selected"). Today's marker is also the `current` state with the value date. Message templates (translatable, one per state, never a base name plus a fragment): "{date}", "{date}, today", "{date}, selected" and "{date}, today, selected", where {date} is the locale's full date from the formatting helper, not a string built in code ([[ADR-0033 Text translation and locale in the toolkit]]). Whether a reader says "selected" twice (name and state) is #needs-verification (Orca on KDE, not run).
- Week numbers (when shown): a `rowheader` per row named "Week 49".
- Announcements: when the focus moves to a day the name above is read; when a move changes the month or the year (Page Up, Page Down, Shift+Page Up, Shift+Page Down, a boundary arrow, T, a nav button) the new month title is announced once, politely, after the day name; a move inside the month announces nothing but the day name.
- Nav buttons: role `button`, names "Previous month", "Next month".
- Keys: all by keyboard, one Tab stop for the grid, Escape always closes ([WCAG 2.1.1, 2.1.2](https://www.w3.org/TR/WCAG22/)).
- Contrast: `on_surface` and `on_surface_variant` day numbers on `surface_container` 4.5 to 1; `on_primary` on `primary` 4.5 to 1; selected circle, today ring and focus ring against `surface_container` 3 to 1 ([WCAG 1.4.3, 1.4.11](https://www.w3.org/TR/WCAG22/)).
- Target sizes: Sizing section. High contrast: today's ring and the focus ring keep their widths; status colors are not used here.
- See [[14 Accessibility Basics]] and [[Accessibility Rules]].

## Dark and light

All colors are roles; the popup follows the system theme ([[Theme Following the System]]); AC-CAL-23 runs in both.

## Defaults

- `Week_Start`: the locale's first weekday (en_US SUNDAY, de_DE MONDAY, ar_EG SATURDAY), else `MONDAY`.
- `Selected`: none.
- `Show_Week_Numbers`: false.
- Density: the Clock Module's (`compact` in the shell); opens on today's month with today focused; fade 200 ms; edge margin 8 dp.

## Acceptance criteria

- [ ] AC-CAL-1 (geometry check): with `Week_Start: MONDAY`, `Show_Week_Numbers: false`, the day pitch is 40, 32, 28 dp at default, compact, dense; the grid is 7 pitches wide and 6 pitches high; the popup is 312 by 352, 248 by 280, 212 by 240 dp; the header height equals the pitch. Pass: every value within 0.5 dp.
- [ ] AC-CAL-2 (geometry check): for each month of 2026 to 2028 and each `Week_Start`, the grid holds 42 day cells and the popup height is the same within 0.5 dp (February 2026, which fits 4 rows, and December 2026, which touches 6, included). Pass: 42 cells, one height.
- [ ] AC-CAL-3 (geometry check): `Show_Week_Numbers: true` adds one column; the popup width is 352, 280, 240 dp; the height is unchanged; each row's week number is the ISO 8601 week of its Thursday (row 30 Nov to 6 Dec 2026 shows 49). Pass: widths, heights and numbers equal.
- [ ] AC-CAL-4 (token test): the popup takes the density of the Clock Module: with the Clock at `dense` the popup, header, nav buttons (28 dp), day pitch (28 dp), fonts (`body_dense`, `title_dense`) and padding (8 dp) are the dense values; a popup opened from a `compact` Clock has the compact values. Pass: values equal at each density.
- [ ] AC-CAL-5 (geometry check): each day cell hit area is the pitch square, at least 24 by 24 dp, cells do not overlap; each nav button container is 40, 32, 28 dp with a 24, 20, 18 dp icon. Pass: sizes equal, zero overlap.
- [ ] AC-CAL-6 (geometry check): the popup is placed against the Clock Module and keeps at least 8 dp from every screen edge; with the Clock near the left and right screen edge it is shifted, not cut; below a top Bar and above a bottom Bar. Pass: margin 8 dp at least, popup fully on screen.
- [ ] AC-CAL-7 (pixel check): at compact, the selected day is a filled circle `primary` with its number `on_primary`; today is a 1 dp ring `primary` at the circle edge with the number `on_surface`; today and selected is a filled circle with a 1 dp `on_primary` ring 3 dp inside the edge; a day of the adjacent month has its number in `on_surface_variant`. Pass: sampled pixels equal the role colors.
- [ ] AC-CAL-8 (pixel check): the focused day shows a ring 3 dp wide `secondary` at 2 dp from the circle edge; the ring is not clipped at the first column, the last row or the popup edge (padding 8 dp at dense) and moves no cell by more than 0.5 dp. Pass: ring width, offset and zero clipped pixels.
- [ ] AC-CAL-9 (AT tree assertion): the popup has role `dialog` and name "Calendar"; the grid has role `grid`; the weekday row and each week are `row`; each day is a `gridcell` whose name is the full date; the weekday headers are `columnheader` named "Monday" to "Sunday" (not the narrow letters); the selected day has `selected` true; only the focused day has tab index 0. Pass: all properties equal.
- [ ] AC-CAL-10 (AT tree assertion): with today 5 Dec 2026 selected, its name is "Saturday, 5 December 2026, today, selected"; a day that is only today ends ", today"; a day that is only selected ends ", selected"; other days have the date only. Pass: names equal.
- [ ] AC-CAL-11 (scripted input): focus 31 Dec 2026: Right focuses 1 Jan 2027 and shows January 2027; Left from 1 Dec 2026 focuses 30 Nov 2026; Down from 28 Dec 2026 focuses 4 Jan 2027; Up from 3 Dec 2026 focuses 26 Nov 2026. Pass: focused dates and shown months equal.
- [ ] AC-CAL-12 (scripted input): Page Down from 31 Jan 2026 focuses 28 Feb 2026 (clamp to the last day of a month with 28 days); Page Down again focuses 28 Mar 2026 (the clamp is not remembered); Page Up from 31 Mar 2026 focuses 28 Feb 2026; Page Down from 30 Jan 2028 focuses 29 Feb 2028. Pass: dates equal.
- [ ] AC-CAL-13 (scripted input): Shift+Page Down from 29 Feb 2028 focuses 28 Feb 2029; Shift+Page Up from 29 Feb 2028 focuses 28 Feb 2027; Shift+Page Down from 5 Dec 2026 focuses 5 Dec 2027. Pass: dates equal.
- [ ] AC-CAL-14 (scripted input): from Saturday 5 Dec 2026, Home and End focus 30 Nov and 6 Dec with `MONDAY`, 29 Nov and 5 Dec with `SUNDAY`, 5 Dec and 11 Dec with `SATURDAY`. Pass: dates equal.
- [ ] AC-CAL-15 (scripted input): Enter and, separately, Space on 5 Dec 2026 set `Selected` to 2026-12-05, raise the select event once, close the popup and return focus to the Clock Module; Escape on any day closes with `Selected` unchanged, no select event, and focus on the Clock Module. Pass: values, call count and focus owner equal.
- [ ] AC-CAL-16 (scripted input): press T from 31 Jan 2026 (today 5 Dec 2026): the focus is 5 Dec 2026, December 2026 is shown, `Selected` is unchanged; T with focus on a nav button does nothing. Pass: dates and states equal.
- [ ] AC-CAL-17 (scripted input): opening the popup (press or Enter on the Clock Module) shows today's month with today focused; with a host that opens another month and `Selected` 2026-12-05 in it, the selected day is focused; with no selected day in it, the 1st. Pass: focused dates equal.
- [ ] AC-CAL-18 (scripted input): Tab order from the open state: previous-month button, next-month button, the grid (landing on the focused day, one stop), then wrap to the previous-month button; Shift+Tab reverses; Tab never leaves the popup while it is open; Tab inside the grid does not move between days. Pass: focus sequence equals.
- [ ] AC-CAL-19 (scripted input): pointer: a press on 10 Dec 2026 selects it and closes the popup; a press on 2 Jan 2027 shown in December selects it; a press on the month title changes nothing (no selection, no month change, popup open); a press on a nav button shows the neighboring month and keeps the day number with the clamp rule; a press outside closes the popup without selecting. Pass: `Selected`, shown month and popup state equal.
- [ ] AC-CAL-20 (scripted input): `Week_Start` unset: with locale en_US the first column is Sunday, with de_DE Monday, with ar_EG Saturday, with an unknown locale Monday; with the key set to `SATURDAY` the weekday row is Saturday to Friday. Pass: first column and order equal.
- [ ] AC-CAL-21 (scripted input): announcement queue: moving by Right inside December 2026 announces only the day name; Page Down announces the day name then "January 2027" once, with politeness polite; Shift+Page Down announces the new title once; a nav button press announces the new title once. Pass: queue contents and order equal.
- [ ] AC-CAL-22 (scripted input): Escape returns focus to the Clock Module in every state (grid focused, a nav button focused, after the month changed); with a screen reader off, the next Tab from the Clock Module goes to the module after it, not into the closed popup. Pass: focus owner equal.
- [ ] AC-CAL-23 (contrast script): in light, dark and the high contrast scheme, `on_surface` and `on_surface_variant` numbers on `surface_container` 4.5 to 1 or more; `on_primary` on `primary` 4.5 to 1 or more; `primary` fill, today ring and `secondary` focus ring against `surface_container` 3 to 1 or more. Pass: all ratios at or above the limits. (The `on_surface_variant` on `surface_container` ratio is #needs-verification in every scheme.)
- [ ] AC-CAL-24 (scripted input): motion: the popup opens with a 200 ms fade and closes at once; with reduced motion on it opens at once; a month change draws one frame with no slide and the popup height does not change. Pass: durations and frame counts equal.
- [ ] AC-CAL-25 (geometry check): hover on a nav button for 600 ms shows one tooltip with its name; hover on a day, the title and the grid shows none; keyboard focus on a nav button shows its tooltip at once ([[ADR-0004 Tooltip rule]]). Pass: tooltip counts and texts equal.
- [ ] AC-CAL-26 (token test): the stylesheet holds no literal color, no literal size outside the density tokens and `space.*`; the day pitch, header height and nav button size are read from `density.control_height` and `density.icon_button_container`. Pass: zero literals.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-shell | none yet; the module is not built (planned, tess-shell, 2026-12-04); built first as a plain version and restyled to this note; read at origin/main, not run | absent: all criteria not run |
| tess-shell | `tess-shell:src/tess_shell/shipped/Clock/Clock_Module.tdl` | the Clock Module is not focusable and opens no popup today ([[Clock Module]], Anatomy and States); this note needs the clock to take focus and Enter or a press; the [[Clock Module]] note is to be updated by its owner #needs-verification |
| tess-ui | none | not applicable |
| tre | none | not applicable |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| The element is a shell flyout from the Clock Module, not a date picker of a form | the shell needs a month view, not a form value | [[ADR-0006 MD3 baseline with named Expressive adoptions]] |
| Day pitch 40, 32, 28 dp; popup 312, 248, 212 dp wide (MD3 docked 360 dp, 48 dp cells) | desktop density | [[ADR-0029 Desktop density and type scale]] |
| Today's number stays `on_surface` (MD3: `primary`) | accent never text | [[ADR-0025 Shell outline and high contrast status colors, accent never text]] |
| Container `surface_container`, 8 dp corners, level 2 (MD3 docked: `surface_container_high`, 16 dp, level 3) | the shell Popup surface | [[ADR-0027 Shell popup and tooltip fade]] |
| No year list, no typed mode, no footer, no date limits | a quick month view; years by Shift+Page Up and Page Down | [[ADR-0006 MD3 baseline with named Expressive adoptions]] |
| Fixed six rows | the popup never changes height (the number of rows MD3 shows is not verified #needs-verification) | [[ADR-0006 MD3 baseline with named Expressive adoptions]] |
| Optional week numbers, `Week_Start` key | week-based planning | [[ADR-0006 MD3 baseline with named Expressive adoptions]] |
| Keyboard model and roles follow the APG date picker dialog grid | MD3 gives no keyboard rules | [[ADR-0006 MD3 baseline with named Expressive adoptions]] |
| Fade 200 ms on open, none on close | shell popup rule | [[ADR-0027 Shell popup and tooltip fade]] |
| Focus ring 3 dp `secondary`, offset 2 dp | foundation rule | [[ADR-0013 Focus and pressed state layer 10 percent]] |

## Sources

- [[Date Picker]] and its Material Web sources: [modal tokens](https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-comp-date-picker-modal.scss), [docked tokens](https://github.com/material-components/material-web/blob/main/tokens/versions/latest/sass/_md-comp-date-picker-docked.scss).
- [WAI-ARIA APG date picker dialog](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/examples/datepicker-dialog/) and [grid pattern](https://www.w3.org/WAI/ARIA/apg/patterns/grid/).
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/): SC 1.4.1, 1.4.3, 1.4.11, 2.1.1, 2.1.2, 2.5.8.
- [ISO 8601 week dates](https://en.wikipedia.org/wiki/ISO_week_date) for the week number rule.
- [[Popup]], [[Clock Module]], [[ADR-0027 Shell popup and tooltip fade]], [[ADR-0029 Desktop density and type scale]], [[ADR-0025 Shell outline and high contrast status colors, accent never text]].
- Project code: not built (planned, tess-shell, 2026-12-04); read at origin/main, not run.
