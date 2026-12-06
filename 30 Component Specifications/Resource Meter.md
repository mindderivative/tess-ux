---
title: Resource Meter
type: component
status: draft
owner: phil
created: 2026-12-04
updated: 2026-12-05
tags: [component, module, bar, status, meter]
related: ["[[Bar]]", "[[Text]]", "[[Tooltip]]", "[[Battery Module]]", "[[Clock Module]]", "[[Progress Indicator]]", "[[Accessibility Tree]]", "[[Iconography]]", "[[Spacing and Density]]", "[[Colour Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[14 Accessibility Basics#Announcements and live regions|Accessibility Announcements]]", "[[14 Accessibility Basics#Roles and accessible names|Accessibility Roles]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[Existing Tokens]]", "[[Deviations from MD3]]"]
depends_on: ["[[ADR-0029 Desktop density and type scale]]", "[[ADR-0025 Shell outline and high contrast status colours, accent never text]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0011 Tooltip hover grace for all tooltips]]", "[[ADR-0001 MD3 role names are the specification vocabulary]]", "[[ADR-0031 Platform scope, Linux only until the frameworks are stable]]"]
---

# Resource Meter

> [!info] Summary
> The Resource Meter is a Bar module that shows one machine resource (CPU, memory, disk) as a label and a number, or as a label, a thin bar and a number, with a derived level (OK, WARNING, CRITICAL, UNKNOWN) that is never carried by color alone. No Material Design 3 counterpart (Tesserae-specific status module; nearest patterns: the linear [[Progress Indicator]] drawing and the [[Battery Module]] status cues). Status in code: see the section near the end (built by tess-shell with `Display`; read from a relay, not run).

## Purpose

Lets a person see at a glance, from the [[Bar]], how loaded the machine is, and notice when a resource passes a threshold. One module instance shows one resource; a Bar holds several (`CPU`, `Memory`, `Disk`). The module is a read-only display: it takes a number from the project (the sampling is not part of this note) and derives the level from two thresholds. Higher is worse in v1: a meter whose low values are bad (free disk, battery charge) is not in v1 ([[Battery Module]] covers charge).

## When to use and not

- Use when: the Bar shows a live number against a known range where a high value is a problem (processor load, memory in use, disk full).
- Do not use when: the number measures the progress of a task ([[Progress Indicator]]); the value is a charge level where low is bad ([[Battery Module]]); the person must set the value (a Slider); the content is static text ([[Text]]); the person needs history, a graph or per-process detail (a sparkline or a popup graph is not in v1).

## Anatomy

1. Root (hover box): the one box that takes the pointer and carries the tooltip. Role `none`; it is not an accessibility node.
2. Meter group: the single accessibility node, role `group`, inside the root; it holds parts 3 to 8 and all of them are hidden from the tree.
3. Indicator slot: a fixed-size box at the start of the module that holds the level cue (the dot, the level icon, or nothing).
4. Label: the `Label` text, for example `CPU`.
5. Value text: the value and unit, for example `37 %`, or an en dash when the value is absent.
6. Track (`Display: BAR` only): a horizontal pill, role `surface_container` (shell `color.surface_raised`).
7. Fill (`Display: BAR` only): a pill inside the track, from the start to the value position, in the level color.
8. Tick marks (`Display: BAR` only): two short neutral marks above and below the track at `Warn_At` and `Critical_At`.
9. Tooltip: plain, on the root, with the exact value.

Keys (tess-shell, TDL style, names are stable):

| Key | Type | Default | Meaning |
|---|---|---|---|
| `Label` | string | none | The resource name, for example `CPU`. An empty label is allowed; the text and the name then hold the value only |
| `Value` | number | absent | The current value. Absent (or not a number) makes the level UNKNOWN |
| `Display` | enum `TEXT` or `BAR` | `TEXT` | The variant |
| `Warn_At` | number | 75 | Level WARNING from this value up (same unit as `Value`, not a percentage of the range) |
| `Critical_At` | number | 90 | Level CRITICAL from this value up |
| `Level` | derived, not a param | n/a | Read-only, never set by the project: `OK`, `WARNING`, `CRITICAL`, `UNKNOWN` |

Fixed values of the module in v1 (not params): unit `%`, minimum 0, maximum 100. The value is a percentage of that range; a module with another unit or range is a later module version.

Why `Display` and not `Style`: `Style`, `Name`, `Tooltip` and `Class` are block keys on every module call, and a param with one of those names is refused at load. The variant key is therefore `Display`.

## Variants

| Variant | Use | Differences |
|---|---|---|
| `Display: TEXT` (default) | Narrow Bars, several meters side by side | indicator, label, value text; the level shows by the indicator |
| `Display: BAR` | A Bar with room (about 140 dp per meter at default) | adds the track, the fill and the tick marks between label and value text |
| Sparkline | History of the value | not in v1 |
| Low is bad | Free space, charge | not in v1 |

## States

The module has no pointer or keyboard action, so it has no hover layer, no focus, no pressed, no selected and no disabled state ([[State Layers]] does not apply). Its states are the four levels.

| State | Condition | Visual change | Token values |
|---|---|---|---|
| OK | `Value` below `Warn_At` | `TEXT`: indicator is a round dot 6 dp in `success`. `BAR`: fill in `success`, indicator slot empty | `success` on `surface`: 9.54 dark, 5.98 light, 11.12 high contrast ([[Colour Roles]] measured table) |
| WARNING | `Warn_At` <= `Value` < `Critical_At` | indicator is the level icon `mdi:alert` (triangle) 14 dp in `warning` (both styles); `BAR`: fill in `warning` | `warning` on `surface`: 10.02 dark, 5.51 light, 11.68 high contrast |
| CRITICAL | `Value` >= `Critical_At` | indicator is the level icon `mdi:alert-octagon` (octagon) 14 dp in `error` (both styles); `BAR`: fill in `error` | `error` on `surface`: 8.11 dark, 6.08 light, 9.45 high contrast |
| UNKNOWN | `Value` absent, not a number, or before the first value | value text is an en dash (U+2013) with no unit; `TEXT`: indicator is a hollow ring 6 dp, border 1 dp `outline`; `BAR`: the fill has width 0 and the indicator slot is empty | `outline` on `surface`: 3.61 dark, 3.37 light, 21.00 high contrast |
| Value out of range | `Value` < `Min` or > `Max` | the value text shows the value as given; the fill is clamped to the track; the level uses the unclamped value | not applicable |
| Hidden | the Bar or the project sets `Visible` false | takes no space, no accessibility node | not applicable |
| Invalid keys | `Warn_At` > `Critical_At` | the module warns once in the log and uses the defaults 75 and 90; `Warn_At` equal to `Critical_At` is valid (WARNING can then not occur). `Min` and `Max` are fixed, so a range error cannot occur | not applicable |

Level rule (exact, no hysteresis in v1): `Value` >= `Critical_At` gives CRITICAL; else `Value` >= `Warn_At` gives WARNING; else OK. A `Value` equal to `Warn_At` is WARNING and a `Value` equal to `Critical_At` is CRITICAL. The comparison uses the value as given, not the rounded text: 74.6 is OK and shows `75 %`, which is why the tooltip carries the exact value.

Color is never alone (rule 6 of [[Colour Roles]], WCAG 1.4.1): `TEXT` OK, UNKNOWN, WARNING and CRITICAL differ by indicator shape (dot, ring, triangle, octagon); `BAR` adds the fill length against the tick marks and the same indicator for WARNING and CRITICAL; the accessible name carries the words `warning` and `critical`. Decision and reason: the visible text does not carry the level word, because a word beside every meter would add about 60 dp per module to a Bar that holds several; the shape cue is visible to every sighted person and the word is in the accessible name, so each reader gets a non-color cue #needs-verification-as-design-choice.

## Tokens used

Links: [[Colour Roles]], [[Typography]], [[Shape]], [[Elevation]], [[Motion]], [[Spacing and Density]].

| Part | Role or token |
|---|---|
| Value text | `on_surface` (the text is never the status colour; [[Colour Roles]] rule 12, [[ADR-0025 Shell outline and high contrast status colours, accent never text]]) |
| Label | `on_surface_variant` (shell `$color.on_surface_muted`) |
| Indicator and fill | `success`, `warning`, `error` (the shell's extension roles, see [[Existing Tokens]]); UNKNOWN ring `outline` |
| Track | `surface_container` (shell `$color.surface_raised`) |
| Tick marks | `on_surface_variant` |
| Type | label and value `label_large` at default and compact, `title_dense` at dense ([[ADR-0029 Desktop density and type scale]]) |
| Shape | track and fill `shape.full` (half the track height); no other shape |
| Elevation | `elevation.level0`; the module draws no surface and no shadow |

Decision (2026-12-05): the track uses `surface_container` (shell: `surface_raised`); no new theme role. The theme has no `surface_variant` role, so none is used.

## Sizing and density

The module takes the density of its Bar ([[ADR-0029 Desktop density and type scale]]; an explicit number on the module wins). The root height is the Bar content height, `density.control_height`, so the whole strip is the hover box; the drawn parts are centred vertically in it. Text does not wrap.

| Measure | default | compact | dense | Note |
|---|---|---|---|---|
| Root height (Bar content height) | 40 | 32 | 28 | `density.control_height`; Bar thickness is this plus 8 ([[Bar]]) |
| Indicator slot (square) | 14 | 14 | 12 | holds the 6 dp dot or ring, or the 14 (12 dense) dp level icon |
| Track height / width (`BAR`) | 4 / 48 | 4 / 48 | 3 / 40 | thin line next to 14 dp text; width is fixed |
| Tick mark (`BAR`) | 1 by 10 | 1 by 10 | 1 by 9 | track plus 3 dp above and below; the mark is drawn only outside the track |
| Gap indicator to label | 8 | 8 | 4 | `density.icon_label_gap` |
| Gap label to value or track, track to value | 4 | 4 | 4 | `space.2` |
| Horizontal padding of the root | 4 | 4 | 2 | `space.2`, `space.1` at dense |
| Pointer hit area | 24 minimum | 24 minimum | 24 minimum | `target.min`; the root is far larger |

Width: `TEXT` is indicator slot, label, value text; `BAR` adds the track. The value text reserves the width of the widest value (the formatted `Max` with its unit, for `100 %` about 36 dp at 14 sp) so a changing digit count does not move the modules next to it; a font without tabular figures may still shift a neighbour by up to 1 dp #needs-verification.

## Dimensions and defaults

All sizes are Tesserae design choices built on [[ADR-0029 Desktop density and type scale]] and the Bar rows of [[Bar]]; they carry #needs-verification-as-design-choice. The three drawn lengths of the `BAR` variant are fixed per density; the root follows the Bar. A value `N/A` carries its reason.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| root (hover box) | height | `density.control_height` | 40 | 32 | 28 | Sizing table of this note, [[Spacing and Density]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| root (hover box) | min width | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width); tre: n/a: element absent in tre |
| root (hover box) | min height | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Height); tre: n/a: element absent in tre |
| root (hover box) | padding | `space.2`, `space.1` | 0 4 0 4 | 0 4 0 4 | 0 2 0 2 | design choice, [[ADR-0029 Desktop density and type scale]], [[Bar]] (module row padding) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding); tre: n/a: element absent in tre |
| root (hover box) | margin | - | N/A: the Bar sets the gap between modules | N/A: as in Default | N/A: as in Default | [[Bar]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Margin); tre: n/a: element absent in tre |
| root (hover box) | gap | `density.icon_label_gap` | 8 | 8 | 4 | indicator slot to label, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| content (label, value, track) | gap | `space.2` | 4 | 4 | 4 | label to value or track, track to value; design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| root (hover box) | border width | - | 0 | 0 | 0 | [[Bar]], the module draws no border | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Width); tre: n/a: element absent in tre |
| root (hover box) | border color | - | N/A: the module draws no border | N/A: as in Default | N/A: as in Default | [[Colour Roles]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Color); tre: n/a: element absent in tre |
| root (hover box) | corner radius | - | N/A: the root draws no surface | N/A: as in Default | N/A: as in Default | [[Shape]], Tokens used section of this note | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius); tre: n/a: element absent in tre |
| root (hover box) | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]], Tokens used section of this note | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation percentage); tre: n/a: element absent in tre |
| indicator slot | min width | - | 14 | 14 | 12 | [[Resource Meter]] Sizing (square slot, the level icon size) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width); tre: n/a: element absent in tre |
| indicator slot | min height | - | 14 | 14 | 12 | [[Resource Meter]] Sizing | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Height); tre: n/a: element absent in tre |
| level dot, ring | icon size | - | 6 | 6 | 6 | owner brief (6 dp round dot), [[Iconography]] (inline status marker); the ring is 6 dp with a 1 dp border | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height of the dot block); tre: n/a: element absent in tre |
| level icon | icon size | - | 14 | 14 | 12 | Sizing table of this note, [[Iconography]] (`mdi:alert`, `mdi:alert-octagon`) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height of the SVG block); tre: n/a: element absent in tre |
| label | font | `label_large`, `title_dense` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[Bar]] (module label), [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| value text | font | `label_large`, `title_dense` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| value text | min width | - | width of the formatted `Max` plus unit (`100 %`, about 36) | as in Default (about 36) | width of the formatted `Max` plus unit (about 33) | [[Resource Meter]] Sizing | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width); tre: n/a: element absent in tre |
| track (`BAR`) | height | - | 4 | 4 | 3 | design choice, [[ADR-0029 Desktop density and type scale]]; [[Progress Indicator]] MD3 linear indicator is 4 dp | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height of the track block); tre: n/a: element absent in tre |
| track (`BAR`) | min width | - | 48 | 48 | 40 | design choice, [[ADR-0029 Desktop density and type scale]], [[Resource Meter]] Sizing (fixed width) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width of the track block); tre: n/a: element absent in tre |
| track (`BAR`) | corner radius | `shape.full` | 2 | 2 | 1.5 | [[Shape]] (half the track height) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius of the track block); tre: n/a: element absent in tre |
| track (`BAR`) | border width | - | 0 | 0 | 0 | [[Progress Indicator]], the track has no border | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Width); tre: n/a: element absent in tre |
| fill (`BAR`) | height | - | 4 | 4 | 3 | [[Resource Meter]] Sizing (equals the track height) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height of the fill block); tre: n/a: element absent in tre |
| fill (`BAR`) | corner radius | `shape.full` | 2 | 2 | 1.5 | [[Shape]] (half the fill height) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius of the fill block); tre: n/a: element absent in tre |
| tick mark (`BAR`) | min width | - | 1 | 1 | 1 | design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width of the tick block); tre: n/a: element absent in tre |
| tick mark (`BAR`) | min height | - | 10 | 10 | 9 | [[Resource Meter]] Sizing (track height plus 3 above and 3 below) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height of the tick block); tre: n/a: element absent in tre |

## Layout and overflow

- One row: indicator slot, label, then for `TEXT` the value text, for `BAR` the track and then the value text; all centred on the root's vertical centre line. A label and a value of different line heights share one baseline.
- The fill starts at the start edge of the track (left in a left-to-right layout) and its width is `clamp((Value - Min) / (Max - Min), 0, 1)` times the track width, rounded to a device pixel. An absent value gives width 0.
- The tick marks sit at `(Warn_At - Min) / (Max - Min)` and `(Critical_At - Min) / (Max - Min)` of the track width; a threshold outside the open range `(Min, Max)` draws no mark. The marks sit only in the 3 dp above and below the track, never over the fill, so they stay visible on any fill colour.
- The indicator slot is always present (it keeps the module width constant across the four levels); it is empty in `BAR` at OK and UNKNOWN.
- Truncation: the value text and the indicator never truncate. When the Bar slot is narrower than the content, the label truncates first with an ellipsis ([[10 Layout Overflow and Scrolling]]); the accessible name keeps the whole label. The track never shrinks.
- Left-to-right and right-to-left: the layout mirrors; the fill starts at the track's start edge.
- A vertical Bar (side Bar) is not specified for this module in v1 #needs-verification.

## Behaviour

- Pointer: hover shows the tooltip; click, secondary click and scroll do nothing in v1.
- Keyboard: not focusable and not in the Tab order; the value and the level are read through the accessible name and description. Shortcut Mode and `Next_Focus` do not reach it ([[Keyboard Navigation]]).
- Touch: a long press shows the tooltip ([[Tooltip]]).
- Updates: the project supplies `Value`; the module redraws only when the displayed (rounded) value, the fill width or the `Level` changes. The sampling interval belongs to the project, not to this note.
- Value text: the value rounded half up to a whole number, a single space, the unit (`37 %`); the rounded number is also what the name speaks, so the name starts with the visible label and matches the visible text (WCAG 2.2 SC 2.5.3). A non-integer value is shown whole in the tooltip.

## Tooltip and overlay behaviour

One tooltip, on the root, which is the smallest control of the module and carries no other tooltip ([[ADR-0004 Tooltip rule]]); the root has role `none`, so AC-TIP-1 of [[Tooltip]] (no tooltip on a `group`) holds while the meter group inside it is the one accessibility node. [[ADR-0011 Tooltip hover grace for all tooltips]]: 500 ms delay, 150 ms grace, dismissed by Escape, pointer leave, press, scroll, trigger removal and window focus loss. The tooltip opens as a popup window and fades by [[ADR-0027 Shell popup and tooltip fade]] (200 ms default, instant under reduced motion); it takes the Bar's density.

The tooltip text is never blank: a text that is empty or only white space renders no tooltip ([[Tooltip]] AC-TIP-24, AC-RMT-19).

Tooltip text, one line, the exact value:

| Case | Text |
|---|---|
| Level OK | `CPU 37.4 %` |
| Level WARNING or CRITICAL | `CPU 92.4 %, critical` (the words `warning`, `critical`) |
| Later module version with another unit or range | not in v1 (for example a disk in GB) |
| UNKNOWN | `CPU: no value` |

The value has one decimal, a trailing `.0` is dropped, and the decimal separator follows the shell locale #needs-verification. The text is also the accessible description of the meter group, so it is not hover-only. While the tooltip is shown its text follows the value without restarting the delay. The module opens no popup and no menu.

## Motion

None. A new value moves the fill and changes the text in the same frame: no easing, no tween, no animation of the colour change at a threshold. The tooltip fade belongs to the [[Tooltip]]. Reduced motion has no effect on the module itself ([[14 Accessibility Basics]]).

## Accessibility

- Role: `group`, one node for the whole meter. The engine's role list has no `meter` and no `slider`-for-display ([[Accessibility Tree]], roles the engine knows: `progressbar`, `img`, `group`, `none` among them); `progressbar` means progress of a task ([[Progress Indicator]]), `img` is the [[Battery Module]] choice. This note chooses `group` with a name: it reads as a labelled set and states no wrong semantics; a `meter` role is a tre request when the engine gains it #needs-verification-as-design-choice.
- Name: `<Label> <rounded value> <unit>` and, for WARNING and CRITICAL only, `, warning` or `, critical`: `CPU 37 percent`, `CPU 80 percent, warning`, `CPU 92 percent, critical`; the unit `%` is spoken `percent`. UNKNOWN: `CPU unknown`. An empty `Label` gives `37 percent`.
- Description: the tooltip text.
- State flags: no `value`, no `busy`, no `live` flag (a live name would announce every value change). The meter is not focusable, has no keys and takes no `disabled` state.
- Hidden from the tree: indicator dot, ring and icons, track, fill, tick marks, label and value text nodes (role `none`, no name); the group has no accessible children.
- Announcements: a polite announcement through `ctx.announce` (`window.announce(text, "polite")`) only when `Level` changes, never when only `Value` changes ([[14 Accessibility Basics#Announcements and live regions|Accessibility Announcements]]). Text equals the name; for a return to OK it is `CPU 37 percent, normal`. Rules: (1) the first level after start is not a change and is not announced; (2) a change into or out of UNKNOWN is not announced; (3) at most one announcement per 10 s per meter: a change inside the window is not queued; when the window ends and the current level differs from the last announced level, one announcement with the current value is made; (4) a level that returns to the last announced level inside the window makes no announcement. The 10 s and the per-meter scope are design choices #needs-verification-as-design-choice.
- Contrast: text 4.5:1 against the Bar surface (`on_surface` 14.87 dark, 15.31 light, 21.00 high contrast; `on_surface_variant` 7.96, 6.70, 21.00); graphics 3:1 ([[Colour Roles]] rule 3): the fill against the track and against the surface, the indicator and the tick marks against the surface (numbers in Dark and light).
- Target size: not an action; the root is at least 24 by 24 dp so the pointer finds the tooltip.

## Dark and light

Colours resolve from theme roles; the module has no hex literal. The mode follows the system ([[Theme Following the System]], [[ADR-0005 Theme follows the system]]). The contrast of the graphic parts, computed from the role values of [[Colour Roles]] (WCAG relative luminance; not measured on a render #needs-verification):

| Pair | Dark | Light | High_Contrast |
|---|---|---|---|
| `success` fill on track `surface_container` | 8.49 | 6.42 | 11.12 |
| `warning` fill on track | 8.91 | 5.93 | 11.68 |
| `error` fill on track | 7.21 | 6.54 | 9.45 |
| `success`, `warning`, `error` on `surface` (indicator, fill) | 9.54, 10.02, 8.11 | 5.98, 5.51, 6.08 | 11.12, 11.68, 9.45 |
| `outline` ring on `surface` | 3.61 | 3.37 | 21.00 |

The track itself is `surface_container` on `surface` (1.12 dark, 1.08 light, 1.00 high contrast, computed from the shell values `surface` #12171D, #F4F7FA, #000000 and `surface_raised` #1B222B, #FFFFFF, #000000 of [[Colour Roles]]); it is the background of the fill, not an information carrier: the value is in the text and the fill is 3:1 against the track and the surface, so WCAG 1.4.11 asks nothing of the track #needs-verification. In high contrast the track and the surface are both black, so the track is not visible there; the fill, the tick marks and the value text carry the information. High contrast takes the dark values of `success`, `warning` and `error` (the shell `High_Contrast` mode sets no extra value for them).

## Defaults

| Setting | Default |
|---|---|
| `Display` | `TEXT` |
| Unit, minimum, maximum (fixed, not params) | `%`, 0, 100 |
| `Warn_At`, `Critical_At` | 75, 90 |
| Value text | rounded half up, whole number |
| Announcement rate limit | 1 per 10 s per meter, level changes only |
| Sparkline | not in v1 |

## Acceptance criteria

Each criterion passes or fails by a test, a measurement or a review.

- [ ] AC-RMT-1 (token test): the level rule is exact. With `Warn_At` 75 and `Critical_At` 90, `Value` 0, 74.99, 75, 89.99, 90, 100, 120 and -5 give OK, OK, WARNING, WARNING, CRITICAL, CRITICAL, CRITICAL and OK; `Value` absent or NaN gives UNKNOWN. Pass: every result equals.
- [ ] AC-RMT-2 (token test): invalid keys. `Warn_At` 95 with `Critical_At` 90 makes the module use 75 and 90 and log one warning; `Warn_At` 50 with `Critical_At` 50 is valid and `Value` 50 is CRITICAL. Pass: level and log count equal.
- [ ] AC-RMT-3 (token test): the colors are role references. Over the module's `.tdl` and stylesheet: the value text is `on_surface`, the label `on_surface_variant`, the dot, the level icons and the fill are `success`, `warning` and `error` by level, the UNKNOWN ring is `outline`, the track is `surface_container`, the tick marks `on_surface_variant`. Pass: no hex literal, and no status role used as a text color (AC-COL-12).
- [ ] AC-RMT-4 (geometry check): per density (default, compact, dense) the root is 40, 32 and 28 dp high (`density.control_height`) and at least 24 by 24 dp; the indicator slot is 14, 14 and 12 dp square; in `BAR` the track is 4, 4 and 3 dp high and 48, 48 and 40 dp wide; the tick marks are 1 dp wide and 10, 10 and 9 dp high; the dot and the ring are 6 dp at every density. Pass: every length equals the table within 0.5 dp.
- [ ] AC-RMT-5 (geometry check): in `BAR`, with `Min` 0, `Max` 100, the fill width at `Value` 0, 50, 100, 150 and -10 is 0, half, the full track width, the full track width and 0; the tick marks are at 75 percent and 90 percent of the track width. A `Warn_At` of 100 or 0 draws no mark at that threshold. Pass: widths and mark positions equal within 1 device pixel.
- [ ] AC-RMT-6 (scripted input): the text. `Label` `CPU`, `Value` 37, `Unit` `%` shows `CPU` and `37 %`; `Value` 37.5 shows `38 %`; `Value` 74.6 shows `75 %` and the level is OK; `Value` absent shows an en dash (U+2013) and no unit. Pass: the drawn strings equal.
- [ ] AC-RMT-7 (pixel check): without the colour. Render `TEXT` and `BAR` at OK, WARNING, CRITICAL and UNKNOWN, convert to greyscale. Pass: the four indicator silhouettes (dot, triangle, octagon, hollow ring) are pairwise different, and a script finds the indicator in `TEXT` at OK and in `BAR` at WARNING and CRITICAL.
- [ ] AC-RMT-8 (contrast script): text. `on_surface` and `on_surface_variant` against the Bar surface, in Light, Dark and High_Contrast. Pass: at least 4.5:1 for all six pairs (7:1 in High_Contrast, [[Colour Roles]] rule 4).
- [ ] AC-RMT-9 (contrast script): graphics. `success`, `warning` and `error` against `surface_container` and against `surface`, `outline` against `surface`, and the tick color `on_surface_variant` against `surface`, in Light, Dark and High_Contrast. Pass: every pair is at least 3:1 (the table in Dark and light gives 5.93 as the lowest fill-on-track ratio).
- [ ] AC-RMT-10 (AT tree assertion): the meter is one node. For `CPU` 37, 80, 92 and absent the subtree of the root holds exactly one accessibility node of role `group`, with no accessible children, whose name equals `CPU 37 percent`, `CPU 80 percent, warning`, `CPU 92 percent, critical` and `CPU unknown`, with no `value`, `busy` or `live` flag, and with the tooltip text as description. Pass: all strings and the node count equal.
- [ ] AC-RMT-11 (static check): the tooltip. Exactly one node of the module carries a `Tooltip`; that node has role `none`, so AC-TIP-1 of [[Tooltip]] reports zero violations for the module; no descendant carries a tooltip. Pass: counts equal.
- [ ] AC-RMT-12 (scripted input): the tooltip text. Hover 500 ms shows one plain tooltip; with `Value` 92.4 it reads `CPU 92.4 %, critical`; `Value` absent: `CPU: no value`. A new value while shown updates the text and keeps the tooltip open. Pass: strings and layer count 1 equal.
- [ ] AC-RMT-13 (scripted input): announcements are level changes only. Feed 1000 values that stay inside OK, then inside WARNING: zero announcements. Feed OK to WARNING: one polite announcement `CPU 80 percent, warning`; the first level after start and any change into or out of UNKNOWN: zero announcements; WARNING back to OK after the window: `CPU 37 percent, normal`. Pass: the tre announce queue holds exactly these texts, all polite.
- [ ] AC-RMT-14 (scripted input): the rate limit. At t0 OK to WARNING (announced); at t0 + 3 s to CRITICAL (not announced); at t0 + 10 s exactly one announcement with the current value `CPU 95 percent, critical`; a second run where the level returns to WARNING at t0 + 6 s makes none at t0 + 10 s. Pass: never more than one announcement in any 10 s window, and the queue equals the sequence.
- [ ] AC-RMT-15 (scripted input): no animation. Change `Value` from 10 to 80 and sample three consecutive frames: the fill width, the value text and the level colour take their final values in the first frame after the update, with and without reduced motion. Pass: frames 1 to 3 are identical.
- [ ] AC-RMT-16 (geometry check): stable width. For `Value` 0, 9, 10, 99, 100 and absent, and for each of the four levels, the root width is identical in `TEXT` and in `BAR`. Pass: the spread is at most 1 dp.
- [ ] AC-RMT-17 (scripted input): density. With the Bar at default, compact and dense, the module takes the Bar's density, the root height equals the Bar thickness minus 8, the type role is `label_large`, `label_large` and `title_dense`, and the tooltip uses the same density. Pass: heights and roles equal.
- [ ] AC-RMT-18 (review): v1 scope. The module has no sparkline, no history, no popup, no click action and no low-is-bad mode, and the note and the module documentation say `not in v1`. Pass: the reviewer finds none of them in the module and the statement in its documentation.
- [ ] AC-RMT-19 (scripted input, blank tooltip): when the tooltip text would be empty or only white space (a blank `Label` with no value text), no tooltip is rendered ([[Tooltip]] AC-TIP-24); a real text still shows one. Pass: layer count 0 for "" and "  " and 1 for the normal text.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-shell | module built (relay) | built with the variant key `Display`; read from the Orchestrator's relay of tess-shell, not run. `Label`, `Value`, `Display`, `Warn_At`, `Critical_At` are the params; `Level` is derived; unit `%`, minimum 0 and maximum 100 are fixed in v1. No `meter` role in tre (this note uses `group`) |
| tess-ui | none | not applicable: element absent in tess-ui |
| tre | none | not applicable: element absent in tre; a `meter` role is a possible tre request |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| No MD3 counterpart | Tesserae-specific Bar status module; the track and the 4 dp thickness follow the MD3 linear progress indicator only as a drawing | [[ADR-0001 MD3 role names are the specification vocabulary]] |
| Roles `success`, `warning` and `error` for the graphic, never for text | the shell theme has no MD3 extended roles for status; text stays `on_surface` and a shape cue always accompanies the colour | [[ADR-0025 Shell outline and high contrast status colours, accent never text]] |
| Role `surface_container` (shell `surface_raised`) for the track; variant key `Display`; fixed unit and range in v1 | the theme has no `surface_variant`; `Style` is a block key of a module call and a param of that name is refused at load; decision 2026-12-05 | [[ADR-0001 MD3 role names are the specification vocabulary]] |
| Track 4 dp (3 dp at dense) and desktop sizes | desktop density ([[ADR-0029 Desktop density and type scale]]); the MD3 value is 4 dp at every size | [[ADR-0029 Desktop density and type scale]] |

## Sources

- WCAG 2.2 SC 1.4.1 Use of Color: https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html; SC 1.4.3 Contrast (Minimum): https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html; SC 1.4.11 Non-text Contrast: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html; SC 2.5.3 Label in Name: https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html; SC 2.5.8 Target Size (Minimum): https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html; SC 4.1.3 Status Messages: https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html. Claims taken from the Understanding documents, not re-fetched for this note.
- WAI-ARIA 1.2 roles `group`, `meter`, `progressbar`, `img`: https://www.w3.org/TR/wai-aria-1.2/ (the engine has no `meter`, see [[Accessibility Tree]]).
- Material Web linear progress tokens (4 dp track): https://github.com/material-components/material-web/blob/main/tokens/versions/v0_192/_md-comp-linear-progress.scss, see [[Progress Indicator]].
- Contrast ratios in this note: computed from the role values of [[Colour Roles]] (WCAG relative luminance formula), 2026-12-04; not measured on a rendered module.
- Tesserae sources: [[Bar]], [[Battery Module]], [[Clock Module]], [[Tooltip]], [[14 Accessibility Basics]], [[ADR-0029 Desktop density and type scale]], [[ADR-0025 Shell outline and high contrast status colours, accent never text]], [[ADR-0027 Shell popup and tooltip fade]], and the tess-shell modules list in `tess-shell:docs/guide/modules.md`.
