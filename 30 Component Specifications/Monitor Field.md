---
title: Monitor Field
type: component
status: draft
owner: phil
created: 2026-12-04
updated: 2026-12-05
tags: [component, module, bar, status, shell, tesserae-specific]
related: ["[[Bar]]", "[[Battery Module]]", "[[Clock Module]]", "[[Network Module]]", "[[Status Bar]]", "[[Label]]", "[[Text]]", "[[Tooltip]]", "[[Snackbar]]", "[[Banner]]", "[[Dialog]]", "[[Notifications]]", "[[Error States]]", "[[Loading States]]", "[[Empty States]]", "[[Iconography]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[10 Layout Overflow and Scrolling]]", "[[14 Accessibility Basics]]", "[[14 Accessibility Basics#Announcements and live regions|Accessibility Announcements]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[Theme Following the System]]", "[[Settable Properties Reference]]", "[[Adoption tess-shell]]", "[[ADR-0001 MD3 role names are the specification vocabulary]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0007 Icon set and Material Symbols deviation]]", "[[ADR-0011 Tooltip hover grace for all tooltips]]", "[[ADR-0025 Shell outline and high contrast status colors, accent never text]]", "[[ADR-0027 Shell popup and tooltip fade]]", "[[ADR-0029 Desktop density and type scale]]"]
depends_on: ["[[ADR-0004 Tooltip rule]]", "[[ADR-0029 Desktop density and type scale]]", "[[ADR-0001 MD3 role names are the specification vocabulary]]", "[[ADR-0011 Tooltip hover grace for all tooltips]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]"]
---

# Monitor Field

> [!info] Summary
> One field of the generic Monitor module: a label and a value read from a source (a URL or a file path), drawn as text in a [[Bar]] or a panel, with three states (`OK`, `STALE`, `OFFLINE`) that never raise a toast, a dialog or an alert. No Material Design 3 counterpart (Tesserae-specific read-only status text; nearest patterns: [[Label]] text and a plain [[Tooltip]]). Status in code: built by tess-shell with the keys of this note, read from the Orchestrator's relay (2026-12-05), not run.

## Purpose

A Monitor module shows several numbers a person wants at a glance (a temperature, a queue length, a price), each read from a `Source`. A source goes quiet or breaks: the field must say so without taking over the screen. The field is the quiet part: it keeps the last value visible while it is old (`STALE`), shows a dash when there is nothing to show (`OFFLINE`), says why in the tooltip and in the accessible description, and speaks at most twice per minute. The field never decides what the number means: `Value` and `Status` are derived, not set. The module computes them from the `Source` (how a value is selected from the source is the module's); the field draws.

## When to use and not

- Use when: a shell module shows one label and one value read from a source, one field per module use.
- Do not use when: the value is an action or a setting ([[Text Field]], [[Switch]]); the value is a battery, a clock or a network state with its own glyphs ([[Battery Module]], [[Clock Module]], [[Network Module]]); the user must act on a failure ([[Banner]], [[Dialog]]; [[Notifications]] chooses by urgency); the text is static ([[Label]]).
- A lost source is not an error message: the field is never an alert. A failure the person must fix is told by the module through a [[Banner]] or a notification of its own, not by this field.

## Anatomy

1. Field: the root, role `group`, one row, carries the name and the description; not focusable; it has no tooltip (a group never carries one, [[ADR-0004 Tooltip rule]]).
2. `Label`: the name of the value, `on_surface_variant`; may be empty (value-only field).
3. Value box: the smallest part that carries the value, the node that owns the tooltip (hover box, at least 24 dp high). It holds the parts 4 to 7.
4. `Value`: derived, never a parameter: the value text the module computes from the source (`42`, `1,284`, `Online`; with `Format` `AGE` or `DURATION` an age or a duration, see Defaults), or an en dash (U+2013) when `OFFLINE` or when the derived value is empty.
5. `Unit`: optional text after the value (`%`, `°C`, `MB`), `on_surface_variant`; hidden with the dash.
6. `Stale_Icon`: the icon `schedule` (the tess-ui icon-set name), 16 dp, only in `STALE`.
7. `Age`: the age of the last value (`12 min ago`) in `body_small`, only in `STALE`.
8. Tooltip: plain, on the Value box; the reason text.

The parameters of the module are `Label`, `Unit`, `Source` (a URL or a file path, a literal in the configuration), `Interval` (the read period), `Format`, `Divisor`, `Decimals`, `True_Text`, `False_Text` (the texts for a boolean value) and `Stale_After_Ms`. `Value` and `Status` are derived values: the module computes them from the source and a test drives them through the source. `Format` is `AGE` (a unix timestamp shown as an age, for example `12 min ago`) or `DURATION` (seconds shown as a duration, for example `3 h 12 min`); no other formats or units are specified here. One module use holds one field; part names (`Field`, `Label`, `Value`, `Unit`, `Stale_Icon`, `Age`) are used by the acceptance criteria.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Label and value | Default | all parts |
| Value only | `Label` empty | part 2 absent; the name and the announcements use `Source` instead of the label |
| No unit | `Unit` empty | part 5 absent |

## States

`Status` is `OK`, `STALE` or `OFFLINE`, and is derived, not a parameter. The module computes `OFFLINE` when the source cannot be read and `OK` when it can; the field turns `OK` into `STALE` itself when the last successful read is older than `Stale_After_Ms`. `OFFLINE` wins over `STALE`: while the source cannot be read the last value is not shown, because an old number beside the word "offline" invites being read as current. Status never uses a status color (`warning`, `error`): a quiet source is not an alarm ([[ADR-0025 Shell outline and high contrast status colors, accent never text]] keeps accent and status color away from text; a status color would add a hue that has no meaning here).

| State | Visual change | Token values |
|---|---|---|
| `OK` | `Label` and `Unit` in `on_surface_variant`, `Value` in `on_surface`, weight 500; no icon, no age | [[Color Roles]]: `on_surface` on `surface` 14.35:1 in dark and 16.23:1 in light |
| `STALE` | the last `Value` stays, in `on_surface_variant` instead of `on_surface` (weight 500 kept); after it `Stale_Icon` (`schedule`, 16 dp, `on_surface_variant`) and `Age` in `body_small`, `on_surface_variant` (`42 %`, clock glyph, `12 min ago`): a glyph and text, not dimming alone; no opacity on any part | `on_surface_variant` on `surface` 10.91:1 in dark and 8.88:1 in light ([[Color Roles]]; the shell theme value is not measured here) |
| `OFFLINE` | `Value` is the en dash `–` (U+2013) in `on_surface_variant`, weight 500; `Label` stays; `Unit`, icon and age absent; never a toast, a modal or an alert role | as `STALE` |
| Recovery | to `OK` in the same frame as the first fresh value: text, colors, icon, age, name, description and tooltip change together | one frame, no transition |
| Hover | the tooltip on the Value box after 500 ms; no state layer, no color change | [[Tooltip]] |
| Focus, pressed, selected, disabled | not applicable: the field has no action and is not focusable | not applicable |
| No value yet | before the first read ends: the dash, `Status` `OFFLINE`, tooltip "No data from {source} yet"; nothing is announced for a field that has never shown a value | see Accessibility |
| Empty `Value` (not `OFFLINE`) | the dash is drawn, the name reads "no value"; the field is never blank | as `OFFLINE` |

Why `on_surface_variant` and not opacity (decision for the owner's open question about dimming to 60 percent): `on_surface` at 60 percent over `surface`, computed here with the WCAG formula from the hex values, is 6.03:1 and 5.78:1 on the dark shell and MD3 surfaces but 4.28:1 on the light shell surface (`#16202B` on `#F4F7FA`) and 4.42:1 on the light MD3 surface (`#1D1B20` on `#FEF7FF`): both below 4.5:1. 70 percent would pass (5.92:1 and 6.13:1 light) but is a second number to keep in step with every theme; the role `on_surface_variant` already exists, passes everywhere (6.70:1 lowest in the shell, 8.88:1 in the MD3 baseline) and is the color the label has, so a stale value reads as "as quiet as its label". The difference to `OK` is deliberately mild; the icon and the age text carry the meaning, the dimming only supports them (WCAG 1.4.1). #needs-verification-as-design-choice (computed, not measured on a render).

## Tokens used

- Color: roles as in the State table ([[Color Roles]]); no literal color, no opacity on text, no status color.
- Type: `Label` takes the body role of its density (`density.font_body`: `body_large`, `body_medium`, `body_dense`); `Value` takes the title role of its density (`title_medium`, `title_small`, `title_dense`, weight 500); `Unit` takes the role of `Label`; `Age` is `body_small` at every density ([[Typography]], [[ADR-0029 Desktop density and type scale]]).
- Icon: `schedule`, 16 dp inline status icon ([[Iconography]]).
- Shape and elevation: none ([[Shape]], [[Elevation]]).
- Spacing: [[Spacing and Density]].

## Sizing and density

The field takes its density from its container (a Bar module is `compact` by the shell default, [[ADR-0029 Desktop density and type scale]]; density is a property of every element, and the tooltip it opens takes the same density).

| Measure | default | compact | dense | Note |
|---|---|---|---|---|
| Field height | 40 | 32 | 24 | `density.row_height`; the line box is centered, vertical padding 0 |
| Hit (Value box) minimum height | 24 | 24 | 24 | `target.min` |
| Horizontal padding | 12 | 8 | 4 | `density.row_padding_x` |
| Gap `Label` to value box | 8 | 8 | 4 | `density.icon_label_gap` |
| Gap `Value` to `Unit` | 4 | 4 | 4 | `space.2` |
| Gap value to `Stale_Icon` | 8 | 8 | 4 | `density.icon_label_gap` |
| Gap `Stale_Icon` to `Age` | 4 | 4 | 4 | `space.2` |
| `Label` and `Unit` text | 16/24 | 14/20 | 13/18 | `density.font_body` |
| `Value` text | 16/24/500 | 14/20/500 | 13/18/500 | title role of the density |
| `Age` text | 12/16 | 12/16 | 12/16 | `body_small` |
| `Stale_Icon` | 16 | 16 | 16 | inline status icon |

The sizes follow the density, not the Bar height: the Bar centers the field vertically. A `default` field (40 dp) does not fit a 32 dp Bar; the module sets the density. Hit area at least 24 by 24 dp at every level ([[Spacing and Density]] target sizes).

## Dimensions and defaults

One row of up to four text parts and one icon. Padding is applied once, at the field; the text parts have none. Rows marked design choice carry #needs-verification-as-design-choice and name [[ADR-0029 Desktop density and type scale]], the closest decision: the field is a new element and the values are chosen from the density tokens, not taken from MD3.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| field | height | `density.row_height` | 40 | 32 | 24 | design choice (a row-height read-only field), [[Spacing and Density]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| field | min height | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Height); tre: n/a: element absent in tre |
| field | min width | - | N/A: the width follows the content, the module or the Bar slot limits it | N/A: as in Default | N/A: as in Default | [[Monitor Field]] Layout and overflow | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width); tre: n/a: element absent in tre |
| field | padding | `density.row_padding_x` | 0 12 0 12 | 0 8 0 8 | 0 4 0 4 | design choice, [[Spacing and Density]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding); tre: n/a: element absent in tre |
| field | margin | - | N/A: the module or the Bar sets the outer space | N/A: as in Default | N/A: as in Default | [[Bar]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Margin); tre: n/a: element absent in tre |
| field | gap | `density.icon_label_gap` | 8 | 8 | 4 | `Label` to value box and value to `Stale_Icon`; [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| field | border width | - | 0 | 0 | 0 | design choice, [[ADR-0029 Desktop density and type scale]]: the field draws no border, [[Bar]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Width); tre: n/a: element absent in tre |
| field | border color | - | N/A: the field draws no border | N/A: as in Default | N/A: as in Default | [[Color Roles]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Color); tre: n/a: element absent in tre |
| field | corner radius | - | N/A: the field draws no surface | N/A: as in Default | N/A: as in Default | [[Shape]], Tokens used section: no shape | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius); tre: n/a: element absent in tre |
| field | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]], Tokens used section: no elevation | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation percentage); tre: n/a: element absent in tre |
| Value box | min height | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8; the tooltip hover box ([[Tooltip]]) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Height); tre: n/a: element absent in tre |
| Value box | gap | `space.2` | 4 | 4 | 4 | `Value` to `Unit` and `Stale_Icon` to `Age`, design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| `Label` | font | `density.font_body` | 16/24/400/0.5 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]] (`body_large`, `body_medium`, `body_dense`); color `on_surface_variant` | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| `Value` | font | `title_medium` / `title_small` / `title_dense` | 16/24/500/0.15 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]]; color `on_surface` (`on_surface_variant` in `STALE` and `OFFLINE`) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| `Unit` | font | `density.font_body` | 16/24/400/0.5 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]]; color `on_surface_variant` | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| `Age` | font | `body_small` | 12/16/400/0.4 | 12/16/400/0.4 | 12/16/400/0.4 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (small text does not follow the density); color `on_surface_variant` | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| `Stale_Icon` | icon size | - | 16 | 16 | 16 | [[Iconography]] (inline status icon 16 at every density); icon `schedule` | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height of the SVG block); tre: n/a: element absent in tre |

## Layout and overflow

- One line, never wraps. Children are centered vertically on the line box; `Label`, `Value`, `Unit` and `Age` share one text baseline; `Stale_Icon` is centered on the `Age` line box ([[10 Layout Overflow and Scrolling]]).
- One module use holds one field. Fields on the same `Source` share one request: two fields with the same `Source` cause one read per `Interval`, not two.
- Width follows the content. The field does not reserve width for a changing digit and does not reserve room for `Stale_Icon` and `Age`: when `STALE` begins, the field grows to the right by icon, gap and age text, and shrinks back on recovery (a proportional font may move neighbors by 1 dp; tabular figures are a later request).
- When the slot is narrower than the content, parts give way in this order, one rule for all densities:
  1. `Age` is dropped (not ellipsized); `Stale_Icon` stays, so `STALE` is still shown by a glyph; the age remains in the accessible description and the tooltip.
  2. `Label` ends in an ellipsis, down to its first 3 characters and the ellipsis; narrower than that it is dropped entirely (the name still carries it).
  3. `Value` and `Unit`, one run, last: the run ends in an ellipsis at the end of the text, character-wise, and the Value box tooltip then shows the full text.
- Why the value goes last (decision, the brief left it open): a label that is shortened is still readable (`Temper…`) and the person already knows what they put in the Bar, while a shortened number is a different number (`1,284` cut to `1,2…` reads as 1.2) and a cut unit changes the meaning (`12 MB` as `12 …`). A value is therefore never truncated while the label can still give way, and a project sizes the slot to fit the longest value it expects. The ellipsis on the value is a last resort, not a layout. #needs-verification-as-design-choice
- `Value` never wraps and never scrolls. A field in a vertical Bar lays out the same row; wrapping to two lines is not specified.

## Behavior

- Pointer: hover on the Value box shows the tooltip after 500 ms ([[ADR-0004 Tooltip rule]]); no click, secondary click or scroll action.
- Keyboard: not focusable; the name and the description are read through the accessibility tree. The module that holds the field may be reachable by the shell's keyboard model ([[Keyboard Navigation]]); that is not the field's.
- Touch: a long press on the Value box shows the tooltip ([[Tooltip]]).
- Source of the state: the module reads the `Source` every `Interval` and derives `Value` and `Status` from the result; the field records the time of each successful read, including when the text is equal to the last one. It is `STALE` when `now - last read > Stale_After_Ms` and `Status` is not `OFFLINE`. `Stale_After_Ms` 0 means never stale (design choice). #needs-verification-as-design-choice
- Timing: one tick per module, not one timer per field. The age text and the tooltip text are refreshed only when their displayed string changes (the age steps are in Accessibility).
- Recovery: the first successful read while `STALE` or `OFFLINE` sets `Status` to `OK` in the same frame in which the new text is drawn. The field draws no intermediate frame: no frame shows the new value in `OFFLINE` or `STALE` colors, no frame shows the dash with `OK` colors.
- Never blank: in every state, at every frame, the Value box holds a value or the dash; the field never shows an empty value area, a placeholder such as "Loading", or an error glyph.

## Tooltip and overlay behavior

- One tooltip, on the Value box (the smallest part that carries the value); the field (a `group`) and the `Label` carry none ([[ADR-0004 Tooltip rule]], AC-TIP-1 of [[Tooltip]]). 500 ms show delay, 150 ms hover grace, the dismissal list of [[Tooltip]]; the card is the plain [[Tooltip]] card, not a literal in the module's `.tdl` (the finding in [[Clock Module]]).
- A tooltip whose text is empty or only white space is not rendered ([[Tooltip]] AC-TIP-24, AC-MON-21).
- Text: the reason, equal to the accessible description. `STALE`: `Last value 12 min ago`. `OFFLINE`: `No data from {source} for 3 min`, where `{source}` is the `Source` text as given, and `No data from {source} yet` before the first value. `OK`: no tooltip, unless the value run is truncated: then the tooltip is the full text `Label: value unit`. In `STALE` or `OFFLINE` with a truncated run the tooltip is the full text, a full stop and the reason. The duration is written as `{n} s`, `{n} min`, `{n} h` or `{n} d` with the same steps as the age (Accessibility).
- A tooltip that is showing when the state changes: its text is replaced in the same frame, or it is removed in that frame when the new state has no tooltip (`OK`, not truncated). The reason is also the description, so it is not hover-only.
- The field opens no popup, no dialog, no snackbar and no banner in any state. The layer count the field adds to the window is 0 except the one tooltip layer while hovered.

## Motion

None. A state change draws in one frame; there is no cross-fade, no pulse and no blink on `STALE`, `OFFLINE` or recovery. The tooltip layer fades by the popup rule ([[ADR-0027 Shell popup and tooltip fade]], 200 ms, instant with reduced motion). Reduced motion has no effect on the field ([[Motion]], [[14 Accessibility Basics#Reduced motion|Reduced Motion]]).

## Accessibility

- Role: `group`. Never `alert`, `alertdialog`, `dialog` or `status`, and no `live` attribute on any node of the field: a value that changes is not announced by the field ([[14 Accessibility Basics#Roles and accessible names|Accessibility Roles]]).
- Name: `Label: value unit`, for example `CPU temperature: 62 °C`. With an empty `Unit`: `Label: value`. With an empty `Label`: `Source: value unit`. Each name is one message template per state (for example "{label}: {value} {unit}, stale"), never the base name plus a fragment, so the word order stays with the translator ([[ADR-0033 Text translation and locale in the toolkit]]). State word appended after a comma: `STALE`: `CPU temperature: 62 °C, stale`; `OFFLINE`: `CPU temperature: no value, offline` (the dash is not read; "no value" is). An empty derived value outside `OFFLINE`: `CPU temperature: no value`.
- Description: the tooltip reason (Tooltip section): `Last value 12 min ago`; `No data from {source} for 3 min`; empty in `OK`. The description carries the age so that the age is not visual only.
- Age steps (rounded down; the displayed string is the contract): below 1 min, `{n} s ago` with n a multiple of 10 (30 s is the earliest at the default `Stale_After_Ms`); 1 to 59 min: `{n} min ago`; 1 to 23 h: `{n} h ago`; from 24 h: `{n} d ago`. A stale age is never shown below `Stale_After_Ms`.
- Announcements (through `window.announce`, polite; [[14 Accessibility Basics#Announcements and live regions|Accessibility Announcements]]; the shell sends from one window):
  - entry to `OFFLINE`: one polite announcement `Monitor {label} offline` (`{label}` is `Label`, or `Source` when `Label` is empty);
  - recovery from `OFFLINE` to `OK`: one polite announcement `Monitor {label} back`;
  - `STALE` begins or ends, a value changes, the age changes: nothing is announced.
  - Rate: for each field and each of the two texts, at most one announcement per 60 s on a monotonic clock. A `back` is only announced when the matching `offline` was announced; an `offline` or `back` suppressed by the limiter is not queued for later. So the sequence offline at 0 s, back at 10 s, offline at 20 s, back at 30 s announces two texts (offline at 0 s, back at 10 s) and none after. A field that has never shown a value announces neither its first `offline` nor the first `back`. #needs-verification-as-design-choice (the 60 s window and the pairing rule are decisions of this note, not of a source).
  - A change from `STALE` to `OFFLINE` counts as entry to `OFFLINE`.
- No color as the only cue ([WCAG 1.4.1](https://www.w3.org/TR/WCAG22/#use-of-color)): `STALE` is the icon plus the age text plus the word in the name; `OFFLINE` is the dash plus the word in the name and the reason in the description. A grayscale render tells `OK`, `STALE` and `OFFLINE` apart by glyph shape.
- Contrast: all text 4.5:1 ([WCAG 1.4.3](https://www.w3.org/TR/WCAG22/#contrast-minimum)), `Stale_Icon` 3:1 ([WCAG 1.4.11](https://www.w3.org/TR/WCAG22/#non-text-contrast)) against the Bar or panel surface in light, dark and high contrast; no part is drawn with opacity below 100 percent, because 60 percent on `on_surface` measures 4.28:1 on the light shell surface (State table note).
- Target size: the Value box is at least 24 dp high ([WCAG 2.5.8](https://www.w3.org/TR/WCAG22/#target-size-minimum)); the field has no action, so the rule applies to the tooltip hover only.

## Dark and light

All colors are roles; the field follows the system theme ([[Theme Following the System]], [[ADR-0005 Theme follows the system]]). `on_surface_variant` on `surface` is 10.91:1 in dark and 8.88:1 in light, and `on_surface` on `surface` 14.35:1 in dark and 16.23:1 in light, from [[Color Roles]]; the shell theme names `on_surface_variant` `on_surface_muted` and its own values were not measured for this note #needs-verification. No dimming opacity, so light and dark behave the same. The field has no mode-specific rule; AC-MON-14 runs in the dark, light and high contrast schemes.

## Defaults

| Key | Default |
|---|---|
| `Label` | empty (value-only field; name and announcements use `Source`) |
| `Unit` | empty |
| `Source` | empty (a URL or a file path, a literal in the configuration; how a value is selected from the source is the module's, not specified) |
| `Interval` | module default (the read period; not set by this note) |
| `Format` | none (the plain text of the value); `AGE` shows a unix timestamp as an age (`12 min ago`), `DURATION` shows seconds as a duration (`3 h 12 min`) |
| `Divisor`, `Decimals` | module defaults (not set by this note) |
| `True_Text`, `False_Text` | module defaults (the texts for a boolean value; not set by this note) |
| `Stale_After_Ms` | 30000 (0 means never stale) |
| `Value` | derived, not a parameter; empty derived value draws the dash |
| `Status` | derived, not a parameter: `OK` once a value has been read; before the first read the dash with `OFFLINE` |
| Density | the container's (`compact` in a shell Bar) |

## Acceptance criteria

- [ ] AC-MON-1 (pixel check): `OK` at each density in light and dark: `Label` and `Unit` pixels are `on_surface_variant`, `Value` pixels are `on_surface`, no `Stale_Icon` and no `Age` node exists (not merely hidden). Pass: sampled glyph colors equal the roles; node count of icon and age is 0.
- [ ] AC-MON-2 (pixel check): `STALE` at each density: `Value` stays visible with the same text, drawn in `on_surface_variant` at 100 percent opacity, followed by `Stale_Icon` (`schedule`, 16 dp square) and `Age` in `body_small` (12/16) in `on_surface_variant`; no node of the field has opacity below 100 percent. Pass: colors, sizes and opacity equal.
- [ ] AC-MON-3 (scripted input): with a fake monotonic clock, `Stale_After_Ms` 30000 and a successful source read at t0: the field is `OK` at t0+29999 ms and `STALE` at t0+30000 ms with `Age` text `30 s ago`; a read at t0+40 s returns it to `OK` in the same frame; with `Stale_After_Ms` 0 it is `OK` at t0+24 h; the default of the key is 30000. Pass: states and texts equal.
- [ ] AC-MON-4 (scripted input): age text for ages 30 s, 59 s, 60 s, 12 min 40 s, 59 min 59 s, 60 min, 23 h 59 min, 24 h and 49 h is `30 s ago`, `50 s ago`, `1 min ago`, `12 min ago`, `59 min ago`, `1 h ago`, `23 h ago`, `1 d ago` and `2 d ago`; the text is re-laid out only when its string changes. Pass: all nine equal and zero layouts between steps.
- [ ] AC-MON-5 (pixel check): `OFFLINE`: the `Value` text is exactly U+2013 (one character), `Label` text unchanged and visible, `Unit`, `Stale_Icon` and `Age` absent, all in `on_surface_variant`; the last good value text appears nowhere in the field, its name or its description. Pass: text equals `–`, absent parts count 0.
- [ ] AC-MON-6 (scripted input): `OFFLINE` wins over `STALE`: a field that is `STALE` and whose source then cannot be read shows the dash at once; an `OFFLINE` field whose first fresh read arrives is `OK`, not `STALE`. The test drives `Value` and `Status` through the source, not by setting them. Pass: states and texts equal at each step.
- [ ] AC-MON-7 (AT tree assertion): in each state the field has role `group`; no node in its subtree has role `alert`, `alertdialog`, `dialog`, `status` or a `live` attribute; the name is `Label: value unit` (`CPU temperature: 62 °C`), `..., stale` in `STALE` and `Label: no value, offline` in `OFFLINE`; the description is empty in `OK`, `Last value 12 min ago` in `STALE` and `No data from {source} for 3 min` in `OFFLINE`; with empty `Label` the name starts with `Source`; with empty `Unit` there is no trailing space. Pass: all properties equal.
- [ ] AC-MON-8 (scripted input, layer count): enter `STALE`, enter `OFFLINE`, recover, with the pointer outside: the window layer count is 0 on every frame, no snackbar, banner, dialog or popup node is created, the focused node is unchanged and no key is consumed. With the pointer over the Value box for 600 ms in `OFFLINE`: exactly 1 layer (the tooltip), text `No data from {source} for 3 min`. Pass: counts equal.
- [ ] AC-MON-9 (scripted input, announcements): with a fake `window.announce` queue and a fake clock: `OK` to `STALE` queues 0; `OK` to `OFFLINE` queues exactly `Monitor CPU temperature offline` (polite); `OFFLINE` to `OK` queues exactly `Monitor CPU temperature back` (polite); a value change, an age change and a repeat of the same state queue 0; the first `offline` of a field that has never shown a value and its recovery queue 0. Pass: queue contents and politeness equal.
- [ ] AC-MON-10 (scripted input, rate limit): offline at 0 s, back at 10 s, offline at 20 s, back at 30 s, offline at 61 s, back at 70 s on the fake clock: the queue holds `offline` (0 s), `back` (10 s), `offline` (61 s), `back` (70 s) only, in that order; the `offline` at 20 s and the `back` at 30 s queue nothing and are not delivered later. Pass: four texts equal and no fifth after 120 s.
- [ ] AC-MON-11 (scripted input, same frame): at the frame in which the first fresh value is applied after `OFFLINE` and after `STALE`: `Value` text, colors, `Stale_Icon` and `Age` presence, name, description and any showing tooltip text (or its removal) are all the `OK` state in that frame; sampling every frame from 3 frames before to 3 frames after shows no frame that mixes the old and the new state. Pass: zero mixed frames in both recoveries.
- [ ] AC-MON-12 (token test): heights are 40, 32 and 24 dp at default, compact and dense; horizontal padding 12, 8, 4; the gap label to value box 8, 8, 4; `Label` and `Unit` text roles `body_large`, `body_medium`, `body_dense`; `Value` text `title_medium`, `title_small`, `title_dense` (weight 500); `Age` `body_small` at every density; `Stale_Icon` 16; the Value box is at least 24 dp high at every density; no padding, gap or font literal outside the token sets. Pass: values equal at each density.
- [ ] AC-MON-13 (geometry check, truncation): a slot narrower than the content: first `Age` disappears and `Stale_Icon` stays; then `Label` ends in an ellipsis and keeps 3 characters at least or is dropped entirely; `Value` and `Unit` never lose a character while `Label` is still drawn; when only the value run can give way, it ends in an ellipsis and the Value box tooltip shows the full text; the field never overflows its slot by a pixel. Pass: removal order, character counts and zero overflow pixels.
- [ ] AC-MON-14 (contrast script): in light, dark and high contrast, against the Bar surface and against `surface_container_highest`: `Value` in `on_surface`, `Label`, `Unit` and `Age` in `on_surface_variant` and the `STALE` and `OFFLINE` value in `on_surface_variant` are at least 4.5:1; `Stale_Icon` is at least 3:1. Pass: ratios at or above the limits. The rationale is recorded: `on_surface` at 60 percent would give 4.28:1 on the light shell surface.
- [ ] AC-MON-15 (pixel check, no color alone): render `OK`, `STALE` and `OFFLINE` in grayscale at 1 channel and compare the glyph shapes: the three renders differ by glyph content (the icon and age text for `STALE`, the dash for `OFFLINE`) in more than the tint of one text run. Pass: the pairwise difference in glyph pixels (not in gray level) is above zero for all three pairs.
- [ ] AC-MON-16 (scripted input, never blank): with a source whose derived value is empty in `OK`, with an empty value and `OFFLINE`, before the first read, and on every frame of every transition in AC-MON-3, AC-MON-6 and AC-MON-11: the Value part holds a non-empty text (a value or `–`) and the field has width above 0. Pass: zero frames with an empty value area at any density.
- [ ] AC-MON-17 (static check, tooltip scope): exactly one node of the field has a `Tooltip`, it is the Value box; no node of the field with role `group` has one and none has a tooltip-bearing descendant or ancestor; in `OK` with an untruncated value hover for 600 ms shows 0 layers; a truncated value shows 1 layer with the full text; hover for 500 ms in `STALE` shows the card equal to the plain [[Tooltip]] card with text equal to the description. Pass: counts and texts equal (the 500 ms delay of AC-TIP-3).
- [ ] AC-MON-18 (scripted input, motion): enter and leave each state with reduced motion off and on: every state change completes in one frame, no node of the field has an animation, and the frames are identical in both settings. Pass: frame count 1 and identical pixels.
- [ ] AC-MON-19 (review): `Value` and `Status` are derived by the module from the `Source` and are not parameters; the parameters are `Label`, `Unit`, `Source`, `Interval`, `Format`, `Divisor`, `Decimals`, `True_Text`, `False_Text` and `Stale_After_Ms`; no status color (`warning`, `error`) and no `Banner`, `Dialog` or notification is used by the field for any of the three states. Pass: a reviewer finds none in the stylesheet or the module file.
- [ ] AC-MON-20 (scripted input, shared request): two fields with the same `Source` and one with another, a fake clock and a counting fake source: over one `Interval` the first source is read once and the other once; no `Source` is read twice per `Interval`. Pass: read counts equal 1 and 1.
- [ ] AC-MON-21 (scripted input, blank tooltip): when the tooltip text would be empty or only white space, no tooltip is rendered ([[Tooltip]] AC-TIP-24); the `OK` text and the `STALE` and `OFFLINE` reasons are never blank, so each shows one. Pass: layer count 0 for a blank text and 1 for each real text.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-shell | built by tess-shell with the keys of this note, read from the Orchestrator's relay (2026-12-05), not run; the code was not read. The module is built as a plain version first and restyled to this note | built, not run; every AC-MON is open; [[Adoption tess-shell]] needs a worklist row |
| shell-vault | none | no note |
| tess-ui | none | not applicable: no Monitor element |
| tre | none | not applicable: no tooltip or timer primitive (see [[Tooltip]]); the field is built from text, an SVG icon and a group |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| No MD3 counterpart | Tesserae-specific read-only status text; baseline MD3 only for roles and type names | [[ADR-0001 MD3 role names are the specification vocabulary]] |
| `STALE` value uses `on_surface_variant`, not an opacity (MD3 states dim by opacity, for example disabled at 38 percent) | 60 percent opacity fails 4.5:1 on the light surface; a stale value is still data and must stay readable | [[ADR-0025 Shell outline and high contrast status colors, accent never text]] |
| Desktop type scale for `Label`, `Unit` and `Value` (`body_dense`, `title_dense`) | density rules for 32 and 24 dp rows | [[ADR-0029 Desktop density and type scale]] |
| Icon `schedule` is a Material Symbols name; the shell icon set is Material Design Icons (the nearest MDI glyph is `clock-outline`, #needs-verification) | one icon name across projects; mapping is the icon set's | [[ADR-0007 Icon set and Material Symbols deviation]] |
| Tooltip on the Value box, the field is a `group` without one | smallest control rule | [[ADR-0004 Tooltip rule]] |
| Built by tess-shell with the keys `Label`, `Unit`, `Source`, `Interval`, `Format`, `Divisor`, `Decimals`, `True_Text`, `False_Text`, `Stale_After_Ms`; read from the Orchestrator's relay, not run | status in code only; no design deviation | [[ADR-0001 MD3 role names are the specification vocabulary]] |

## Sources

- WCAG 2.2: SC 1.4.1 Use of Color, 1.4.3 Contrast (Minimum), 1.4.11 Non-text Contrast, 1.4.13 Content on Hover or Focus, 2.5.8 Target Size (Minimum), 4.1.3 Status Messages: https://www.w3.org/TR/WCAG22/. The 60 percent contrast figures were computed here from the hex values in [[Color Roles]] and the shell theme with the WCAG relative-luminance formula; not measured on a render.
- WAI-ARIA 1.2 roles (`group`, `alert`, `alertdialog`, `status`) and `aria-live`: https://www.w3.org/TR/wai-aria-1.2/
- Shell theme contrast measurements: [[Color Roles]] (measured contrast of the shipped shell theme).
- Announcement API and queue rules: [[14 Accessibility Basics#Announcements and live regions|Accessibility Announcements]] (`window.announce`, tre 0.6.9 and 0.6.10).
- Sibling shell status modules: [[Battery Module]], [[Clock Module]], [[Network Module]]; tooltip rule [[Tooltip]].
- The module: tess-shell, owner decision 2026-12-04; built with these keys per the Orchestrator's relay, not read in code.
