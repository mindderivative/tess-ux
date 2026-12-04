---
title: Confirm Popup
type: component
status: draft
owner: phil
created: 2026-12-04
updated: 2026-12-04
tags: [component, popup, shell, module, confirmation]
related: ["[[Popup]]", "[[Dialog]]", "[[Button]]", "[[Progress Indicator]]", "[[Tooltip]]", "[[12 Overlays]]", "[[Focus Ring]]", "[[State Layers]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[Colour Roles]]", "[[Typography]]", "[[Spacing and Density]]", "[[Iconography]]", "[[Keyboard Navigation]]", "[[14 Accessibility Basics]]", "[[Error States]]", "[[Loading States]]", "[[Deviations from MD3]]"]
depends_on: ["[[ADR-0029 Desktop density and type scale]]", "[[ADR-0027 Shell popup and tooltip fade]]", "[[ADR-0025 Shell outline and high contrast status colours, accent never text]]", "[[ADR-0004 Tooltip rule]]"]
---

# Confirm Popup

> [!info] Summary
> The Confirm Popup is the small non-modal [[Popup]] that the shell's Run-command button shows before it runs a command when `Confirm` is true: heading, confirmation text, the command and two actions, Cancel and Run. Counterpart: the Material Design 3 [Dialogs](https://m3.material.io/components/dialogs/overview) basic dialog, reduced to an anchored popup (see Deviations). Status in code: see the last section.

## Purpose

A button that runs a shell command can do harm by one stray press. When the module sets `Confirm` to true the user sees what will run and must press Run on purpose. The popup asks one question and never blocks the rest of the desktop.

## When to use and not

- Use when: a Run-command button has `Confirm: true` (`Confirm` is a BOOL, default false).
- Do not use when: the answer must block the whole application or carries a form ([[Dialog]], modal). Do not use it for a hint ([[Tooltip]]) or for a list of commands ([[Menu]]).
- The result of the command is not shown here: the result cue belongs to the bar button (see Behaviour).

## Anatomy

1. Container: a [[Popup]] anchored to the bar button, one popup at a time.
2. Heading: the button `Label`, `title_small`.
3. Confirmation text: `Confirm_Text` (default `Run this command?`), `body_medium` at compact density (role by density, see Sizing and density).
4. Command text: the `Command` string in the monospace family, `body_small`, `on_surface_variant`, two lines at most, ellipsis after line 2; the full text is the accessible description of the command node and its tooltip.
5. Actions row: Cancel (text [[Button]]) and Run (filled [[Button]]), right-aligned, Cancel first.

Module keys (named only, TDL style): `Label`, `Command`, `Confirm` (BOOL, default false), `Confirm_Text` (string, default `Run this command?`). The bar button states are `IDLE`, `RUNNING`, `RESULT_OK` and `RESULT_ERROR`; the popup parts are named `Confirm_Popup`, `Confirm_Heading`, `Confirm_Message`, `Confirm_Command`, `Confirm_Cancel` and `Confirm_Run`.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Confirm Popup | the only variant | `Confirm_Text` and the heading come from the button; no icon, no checkbox such as `do not ask again` |

## States

| State | Visual change | Token values |
|---|---|---|
| Closed | not drawn | not applicable |
| Open | container drawn, focus on Cancel | container `surface_container`, elevation `elevation.level2`; [[ADR-0027 Shell popup and tooltip fade]] |
| Cancel and Run hover, focus, pressed | State layer over the button | 8, 10, 10 percent ([[ADR-0009 State layer percentages]]) in `primary` (Cancel text colour `primary`, Run content `on_primary`) |
| Focus | [[Focus Ring]] on the focused button | `secondary` ring, per [[Focus Ring]] |
| Run activated | popup closes at once; the command starts | the bar button enters `RUNNING` |
| Bar button `RUNNING` | label stays; a circular indeterminate indicator replaces the leading glyph; the button is disabled for pressing | `primary` indicator ([[Progress Indicator]]); disabled content `on_surface` at 38 percent per [[Button]] |
| Bar button `RESULT_OK` | check icon for 3 s, then `IDLE` | icon `success` plus the word in the tooltip ([[ADR-0025 Shell outline and high contrast status colours, accent never text]]) |
| Bar button `RESULT_ERROR` | alert icon for 3 s, then `IDLE`; tooltip `Exited with code N` | icon `error` plus the tooltip text and the changed glyph shape |

Colour never stands alone: the result icons differ in shape and the tooltip carries words (WCAG 2.2 SC 1.4.1). The text of the label stays `on_surface`.

## Tokens used

Roles: `surface_container` (container), `on_surface` (heading and message), `on_surface_variant` (command text), `primary` and `on_primary` (Run), `primary` (Cancel text), `success` and `error` (result icons, never text). Type roles: `title_small`, `body_medium` and `body_dense` by density, `body_small` (command), `label_large` (buttons). Shape `shape.medium_large` (12). Elevation `elevation.level2`. Motion: popup fade 200 ms ([[ADR-0027 Shell popup and tooltip fade]]).

## Sizing and density

The popup takes the density of its opener, the bar button ([[ADR-0029 Desktop density and type scale]]). Shell default density is `compact`.

| Measure | default | compact | dense | Note |
|---|---|---|---|---|
| Popup width | 280 | 280 | 280 | min 240, max 360 |
| Button height | 40 | 32 | 28 | `density.control_height` |
| Body type role | `body_large` | `body_medium` | `body_dense` | `density.font_body` |
| Padding | 16 | 12 | 8 | `space.5`, `space.4`, `space.3` |
| Edge margin to the output | 8 | 8 | 8 | shell popup rule |

## Dimensions and defaults

Rows marked design choice carry #needs-verification-as-design-choice and follow [[ADR-0029 Desktop density and type scale]].

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| container | height | - | N/A: content-sized, at most the output height minus 2 edge margins | N/A: as in Default | N/A: as in Default | [[Popup]] Sizing and density | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height, Max_Height of the Popup); tre: n/a: element absent in tre |
| container | min width | - | 240 | 240 | 240 | design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width); tre: n/a: element absent in tre |
| container | min height | `target.min` | 24 | 24 | 24 | [[Spacing and Density]] (target minimum) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Height); tre: n/a: element absent in tre |
| container | padding | `space.5`, `space.4`, `space.3` | 16 16 16 16 | 12 12 12 12 | 8 8 8 8 | design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding); tre: n/a: element absent in tre |
| container | margin | - | 8 | 8 | 8 | shell popup edge margin, [[Popup]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Edge_Margin of the Popup); tre: n/a: element absent in tre |
| container | gap | `space.3`, `space.3`, `space.2` | 8 | 8 | 4 | design choice, [[ADR-0029 Desktop density and type scale]] (between heading, message, command and actions) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| container | border width | - | 0 | 0 | 0 | [[Popup]] Tokens used (no border drawn) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Width); tre: n/a: element absent in tre |
| container | border color | - | N/A: no border is drawn; the shadow separates the popup | N/A: as in Default | N/A: as in Default | [[Popup]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Color); tre: n/a: element absent in tre |
| container | corner radius | `shape.medium_large` | 12 | 12 | 12 | [[Shape]], flyout rule of [[Popup]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius); tre: n/a: element absent in tre |
| container | elevation | `elevation.level2` | 2 | 2 | 2 | [[Elevation]], [[Popup]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation); tre: n/a: element absent in tre |
| heading | font | `title_small` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]] (`title_dense` at dense) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| message | font | `density.font_body` | 16/24/400/0.5 | 14/20/400/0.25 | 13/18/400/0.25 | [[Spacing and Density]], [[Typography]] (`body_large`, `body_medium`, `body_dense`) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Line_Height); tre: n/a: element absent in tre |
| command text | font | `body_small` | 12/16/400/0.4 | 12/16/400/0.4 | 12/16/400/0.4 | [[Typography]]; the monospace family is a shell choice #needs-verification (no mono role exists in [[Typography]]) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Family, Font_Size, Max_Lines); tre: n/a: element absent in tre |
| command text | height | - | 32 | 32 | 32 | two lines of 16 dp, design choice (maximum), [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Max_Lines 2); tre: n/a: element absent in tre |
| actions | height | `density.control_height` | 40 | 32 | 28 | [[Spacing and Density]], [[Button]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height of the Buttons); tre: n/a: element absent in tre |
| actions | gap | `space.3`, `space.3`, `space.2` | 8 | 8 | 4 | design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| actions | min width | `target.min` | 48 | 48 | 48 | [[Button]], WCAG 2.2 SC 2.5.8 | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width); tre: n/a: element absent in tre |
| actions | corner radius | `shape.full` | 20 | 16 | 14 | [[Button]], [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius); tre: n/a: element absent in tre |
| actions | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | 12/16/500/0.5 | [[Button]], [[Typography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight); tre: n/a: element absent in tre |
| bar button spinner | icon size | `density.icon_button_icon` | 24 | 20 | 20 | [[Iconography]], [[Progress Indicator]] (circular, scaled to the icon slot) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height of the indicator); tre: n/a: element absent in tre |
| bar button result icon | icon size | - | 18 | 18 | 16 | [[Iconography]] (button label icon, 18 18 16) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height of the SVG block); tre: n/a: element absent in tre |

## Layout and overflow

- Width 280 dp, within min 240 and max 360; the popup grows with the longest of heading and message up to 360, then wraps the message; it never scrolls.
- Heading: one line, ellipsis. Message: wraps, at most 3 lines, then ellipsis; the full text stays in the description.
- Command text: wraps at the width, ellipsis after line 2; it is selectable text only through the description, not by pointer in v1.
- Actions are right-aligned, Cancel left of Run. Placement is the [[Popup]] rule (flip, 8 dp edge margin).

## Behaviour

- Pointer: a press on Cancel closes without running; a press on Run runs once; a press outside the popup closes it and is consumed (nothing runs).
- Keyboard: on open focus is on Cancel (safe action, the [[Dialog]] initial-focus rule for a not easily reversible action). Tab and Shift+Tab cycle Cancel, Run within the popup. Enter or Space activates the focused button. Escape cancels. Focus returns to the bar button on every close.
- Run: runs `Command` once, closes the popup, returns focus to the bar button. A second Run activation while the popup is open runs nothing (the popup closes on the first); the guard also holds against a double press inside one frame.
- No timeout: the popup stays open until the user acts.
- Running: the bar button shows a circular indeterminate indicator ([[Progress Indicator]]), keeps its label and refuses presses until the command ends. Result: for 3 s the bar button shows a check (success) or an alert icon (error) and its tooltip reads `Exited with code N` (`Exited with code 0` on success); afterwards it returns to `IDLE`. The result cue is the button's, not the popup's: the popup is already closed, and no toast or notification is raised ([[Loading States]], [[Error States]]).
- Touch: as pointer.

## Tooltip and overlay behaviour

The command text carries a tooltip with the full command when it is truncated ([[ADR-0004 Tooltip rule]]: the tooltip belongs to the smallest control). The bar button tooltip shows the result text during the 3 s result cue. The popup is non-modal, exclusive (opening another popup closes it), and closes on an outside press, on Escape and on the opener losing visibility. Tooltips inside it show above it ([[12 Overlays]]).

## Motion

Fade in and out 200 ms ([[ADR-0027 Shell popup and tooltip fade]]); no slide. Reduced motion: instant, no fade; the spinner shows a still arc under reduced motion ([[Progress Indicator]]). The 3 s result cue is a timer, not an animation.

## Accessibility

- Role: the container has role `dialog` (the tre role list has `dialog` and `alert` but no `alertdialog`); its accessible name is the heading (the button `Label`) and its description is `Confirm_Text`. Choice: `dialog`, not `alert`, because the popup is user-opened and non-modal. #needs-verification (AT behaviour of `dialog` on Orca/KDE).
- Buttons: Cancel and Run have role `button`, names `Cancel` and `Run`. The command node has role `text` with the full command as description.
- Announcements: opening announces the heading and `Confirm_Text` through the dialog name and description; there is no extra live region. The result of the command is exposed as the bar button tooltip and description, not as an announcement or toast.
- Keys: Tab, Shift+Tab, Enter, Space, Escape as in Behaviour ([[Keyboard Navigation]]).
- Contrast: text 4.5:1 and the result icons 3:1 against the surface; `success` and `error` are never the text colour (Colour Roles rule 12).
- Targets: buttons at least 24 dp (`target.min`) at every density.

## Dark and light

Roles only, no literals; the mode follows the system ([[Theme Following the System]]). Contrast criteria hold in Light, Dark and High_Contrast.

## Defaults

| Setting | Default |
|---|---|
| `Confirm` | false |
| `Confirm_Text` | `Run this command?` |
| Initial focus | Cancel |
| Width | 280 dp (min 240, max 360) |
| Result cue duration | 3 s |
| Popup timeout | none |

## Acceptance criteria

- [ ] AC-CNF-1 (scripted input): with `Confirm: true`, pressing the bar button opens one Confirm Popup and does not run the command. With `Confirm: false` the command runs at once and no popup opens. Pass: 2 of 2.
- [ ] AC-CNF-2 (scripted input): after opening, the focused node is Cancel within one frame. Pass: focus owner name `Cancel`.
- [ ] AC-CNF-3 (scripted input): Enter on the focused Cancel closes the popup, runs nothing and returns focus to the bar button; Tab then Enter on Run runs the command exactly once. Pass: run counter 0 then 1.
- [ ] AC-CNF-4 (scripted input): Escape closes the popup, nothing runs, focus returns to the bar button within one frame. Pass: run counter 0.
- [ ] AC-CNF-5 (scripted input): a press outside the popup closes it, runs nothing, and the press does not reach the element underneath. Pass: run counter 0, underneath element not activated.
- [ ] AC-CNF-6 (scripted input): two Run activations in one frame (and Run then Enter at once) run the command once. Pass: run counter 1.
- [ ] AC-CNF-7 (scripted input): after Run, the popup is closed within one frame (plus the 200 ms fade) and the focused node is the bar button.
- [ ] AC-CNF-8 (geometry check): a `Command` of 5 lines of text shows 2 lines of 16 dp (32 dp high) with an ellipsis; the full text is the description of the command node. Pass: height 32, description equals the command.
- [ ] AC-CNF-9 (scripted input): while the command runs the bar button shows the circular indicator, keeps its label text, and a press on it starts no second run. Pass: run counter stays 1; the label equals `Label`.
- [ ] AC-CNF-10 (scripted input): for a command exiting 0 and one exiting 3: the bar button shows the check icon (then the alert icon) for 3 s ± 100 ms, then `IDLE`; its tooltip reads `Exited with code 0` and `Exited with code 3`; no toast or notification is created. Pass: 2 of 2.
- [ ] AC-CNF-11 (scripted input): the popup has no timeout: after 60 s without input it is still open.
- [ ] AC-CNF-12 (AT tree assertion): the container has role `dialog`, name equal to the button `Label`, description equal to `Confirm_Text`; Cancel and Run have role `button`; no live region is created on open.
- [ ] AC-CNF-13 (geometry check): width is 280 dp for a short text and never below 240 or above 360; button heights are 40, 32 and 28 dp at default, compact and dense; the popup lies at least 8 dp inside the output edge. Pass: all measures equal.
- [ ] AC-CNF-14 (token test): the popup takes the density of its opener: with the bar button at dense, the buttons are 28 dp and the message role is `body_dense`.
- [ ] AC-CNF-15 (pixel check): fade is 200 ms; under reduced motion the popup appears in one frame; success and error icons differ in shape in a greyscale render.
- [ ] AC-CNF-16 (contrast script): heading, message and command text against `surface_container` at least 4.5:1, result icons at least 3:1 in Light, Dark and High_Contrast.
- [ ] AC-CNF-17 (review): the module `.tdl` defines no popup colour or size literal; all values resolve to tokens in the table above.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-shell | the module `Run_Button` (reported by tess-shell through bot:Orchestrator, 2026-12-05; not read from code, not run) | the popup is not built: version 1 confirms in place (the question with Run and Cancel replace the button, [[Run Button]] Deviations) because a shipped popup needs a second module to draw it; it moves to this popup later without changing the keys |
| tess-ui | none | not applicable |
| tre | none | not applicable |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| An anchored non-modal popup with two actions replaces the modal MD3 basic dialog (no scrim, no focus trap) | The question belongs to one button and must not block the desktop; Escape and outside press cancel | [[ADR-0029 Desktop density and type scale]] |
| Initial focus on Cancel, not on the confirming action | A command run is not easily reversible: the safe action is default ([[Dialog]] rule) | [[ADR-0029 Desktop density and type scale]] |
| Role `dialog` instead of `alertdialog` | The tre role list has no `alertdialog` | [[ADR-0029 Desktop density and type scale]] |

## Sources

- [[Popup]], [[Dialog]], [[Button]], [[Progress Indicator]], [[Tooltip]], [[Focus Ring]], [[12 Overlays]]
- [[ADR-0027 Shell popup and tooltip fade]], [[ADR-0025 Shell outline and high contrast status colours, accent never text]], [[ADR-0004 Tooltip rule]], [[ADR-0029 Desktop density and type scale]]
- WCAG 2.2 SC 1.4.1, 2.5.8; WAI-ARIA dialog pattern
- Material Design 3 [Dialogs](https://m3.material.io/components/dialogs/overview)
