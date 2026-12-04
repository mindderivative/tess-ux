---
title: Notes Popup
type: component
status: draft
owner: phil
created: 2026-12-04
updated: 2026-12-04
tags: [component, popup, shell, module, notes, text-editor]
related: ["[[Popup]]", "[[Text Editor]]", "[[Text Field]]", "[[Dialog]]", "[[Bar]]", "[[Empty States]]", "[[Keyboard Navigation]]", "[[Scrollbar and Scroll Container]]", "[[Focus Ring]]", "[[State Layers]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[Colour Roles]]", "[[Typography]]", "[[Spacing and Density]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[Deviations from MD3]]"]
depends_on: ["[[ADR-0029 Desktop density and type scale]]", "[[ADR-0027 Shell popup and tooltip fade]]", "[[ADR-0003 Scrollbar rule]]", "[[ADR-0031 Platform scope, Linux only until the frameworks are stable]]", "[[ADR-0001 MD3 role names are the specification vocabulary]]"]
---

# Notes Popup

> [!info] Summary
> The Notes Popup is the popup that a bar button of the shell Notes module opens: one multi-line text editor and a one-line save status, saved automatically, never discarding text on close. It is a [[Popup]] flyout (role `dialog`) holding a [[Text Editor]]; the Material Design 3 counterpart is the surface of a [Menu](https://m3.material.io/components/menus/overview) for the container and the multi-line [text field](https://m3.material.io/components/text-fields/overview) for the editor. Status in code: not built (planned, tess-shell, 2026-12-04); read at origin/main, not run.

## Purpose

A place to jot a note without leaving the current window: click the bar button, type, click away. The user never saves by hand and never loses text, whichever way the popup closes (Escape, an outside press, Tab, the opener pressed again, or the shell losing the output).

## When to use and not

- Use when: the shell offers a scratch note that is one text, always available from the [[Bar]].
- Do not use when: the user needs several notes, formatting, search or sync (not in v1); the text must be answered before anything else ([[Dialog]]); the editor belongs in a form ([[Text Editor]]).
- Not a launcher: it is opened by a press on the bar button, so it can take the keyboard grab ([[Popup]] Tooltip and overlay behaviour).

## Anatomy

1. Body: the [[Popup]] flyout container, `surface_container`, opened by the bar button (the opener).
2. Editor: one [[Text Editor]], multi-line, fills the body above the status line; scrolls inside itself.
3. Placeholder: the text `Write a note` shown while the editor is empty ([[Empty States]]).
4. Status line: one line under the editor, text `Saved` or `Saving`.
5. Scrollbar: the editor's vertical scrollbar, shown by the rule of [[ADR-0003 Scrollbar rule]].
6. Opener: the bar button; focus returns to it on close.

There is no title row, no Save button, no Close button and no resize handle: the `Title` is the accessible name of the popup and is not drawn.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Default | The only variant | Keys `Title`, `Placeholder`, `Autosave_Ms`, `Max_Length` below |
| Length limited | `Max_Length` set | The editor refuses text beyond the limit (a paste is cut at the limit); no counter is drawn in v1 |

## Keys

Written in the style of the shell blocks ([[Popup]]); names and defaults are fixed by the module.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `Title` | text | `Notes` | Accessible name of the popup (role `dialog`); not drawn |
| `Placeholder` | text | `Write a note` | Text shown while the editor is empty |
| `Autosave_Ms` | integer, ms | 1000 | Idle time after the last change that triggers a save |
| `Max_Length` | integer, characters | none (no limit) | Longest text the editor accepts |

Where the text is stored is the module's choice and this note does not specify it; the criteria below test behaviour through the module's save event, not a location.

## States

| State | Visual change | Token values |
|---|---|---|
| Closed | Nothing exists | not applicable |
| Open, empty | Placeholder in the editor, status `Saved` | placeholder `on_surface_variant`, status `on_surface_variant` |
| Open, unchanged | Text in `on_surface`, status `Saved` | text `on_surface`, container `surface_container` |
| Dirty (changed, not yet saved) | Status reads `Saving`; the text is the cue, no colour change | status `on_surface_variant` |
| Saved | Status reads `Saved` after the save returns | status `on_surface_variant` |
| Save failed | Status reads `Not saved` and the text stays in the editor; the module retries at the next change or close. The failure text is the cue; announcement is assertive-free (polite, once per burst) | status `error`, with the word as the cue (WCAG 1.4.1) #needs-verification-as-design-choice |
| Focus (editor) | The editor shows the [[Text Editor]] focus state: outline 2 dp `primary` ([[Focus Ring]]) | `primary` |
| Hover, pressed (editor) | As [[Text Editor]] and [[State Layers]]; the status line has none | see [[Text Field]] |
| Disabled, loading | Not applicable: the editor is always editable and the text is read before the popup is built | not applicable |
| Max length reached | Further typing inserts nothing; status unchanged | not applicable |

## Tokens used

Roles: body `surface_container`, shape `shape.medium` (flyout, [[Popup]]), elevation `elevation.level2`; editor text `on_surface`; placeholder and status `on_surface_variant`; the editor container is the outlined [[Text Field]] variant (outline `outline`, focus `primary`). Text roles by density: editor `body_large`, `body_medium`, `body_dense` ([[ADR-0029 Desktop density and type scale]]); status `body_small`. A status colour is never used for the save text except `error` on failure, and then the word `Not saved` carries the meaning. See [[Colour Roles]], [[Typography]], [[Shape]], [[Elevation]], [[Motion]], [[Spacing and Density]].

## Sizing and density

The popup takes the density of its opener, the bar button ([[ADR-0029 Desktop density and type scale]]); the shell default is `compact`. Size is fixed by the keys of the table, not by the content.

| Measure | default | compact | dense | Note |
|---|---|---|---|---|
| Width | 320 | 320 | 320 | min 240, max 480 |
| Height | 240 | 240 | 240 | min 160, max 60 percent of the output height |
| Padding | 12 | 8 | 4 | [[Popup]] flyout padding |
| Gap editor to status | 8 | 4 | 4 | `space.2`, `space.1` |
| Status line height | 20 | 16 | 16 | one line of `body_small` plus none |
| Editor text | `body_large` 16/24 | `body_medium` 14/20 | `body_dense` 13/18 | ADR-0029 |
| Edge margin to the output | 8 | 8 | 8 | shell popup edge margin |

The popup is not resizable in v1: no handle, no drag, no keys. The size above is the whole range, used when a project sets `Width` or `Height` and when the output is small (the height is clamped to 60 percent of the output height and then at least 160; width clamped to 480 and at least 240; the body always stays 8 dp inside the output).

## Dimensions and defaults

Sizes come from the module owner's brief for this note and are design choices #needs-verification-as-design-choice, [[ADR-0029 Desktop density and type scale]]. The editor container follows the [[Text Editor]] table; this table gives what the popup sets.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| body | height | - | 240 | 240 | 240 | design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| body | min width | - | 240 | 240 | 240 | design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width); tre: n/a: element absent in tre |
| body | min height | - | 160 | 160 | 160 | design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Height); tre: n/a: element absent in tre |
| body | padding | `space.4`, `space.3`, `space.2` | 12 12 12 12 | 8 8 8 8 | 4 4 4 4 | [[Popup]] flyout row, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding on the content block); tre: n/a: element absent in tre |
| body | margin | - | 8 | 8 | 8 | shell popup edge margin, [[Popup]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (edge margin of the popup surface); tre: n/a: element absent in tre |
| body | gap | `space.2`, `space.1` | 8 | 4 | 4 | design choice, [[ADR-0029 Desktop density and type scale]] (editor to status line) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| body | border width | - | 0 | 0 | 0 | [[Popup]] (no border drawn) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Width); tre: n/a: element absent in tre |
| body | border color | - | N/A: the popup draws no border | N/A: as in Default | N/A: as in Default | [[Popup]] Tokens used | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Color); tre: n/a: element absent in tre |
| body | corner radius | `shape.medium` | 12 | 12 | 12 | [[Shape]], [[Popup]] flyout | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius); tre: n/a: element absent in tre |
| body | elevation | `elevation.level2` | 2 | 2 | 2 | [[Elevation]], [[Popup]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation); tre: n/a: element absent in tre |
| editor | height | - | fills the body: 240 - 2 x 12 - 8 - 20 = 188 | 240 - 2 x 8 - 4 - 16 = 204 | 240 - 2 x 4 - 4 - 16 = 212 | [[Notes Popup]] Sizing (derived from the rows above) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| editor | min height | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], WCAG 2.2 SC 2.5.8 | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Height); tre: n/a: element absent in tre |
| editor | padding | `density.field_padding_x` | 8 12 8 12 | 6 8 6 8 | 4 8 4 8 | [[Text Editor]], [[Text Field]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding); tre: n/a: element absent in tre |
| editor | border width | - | 1 | 1 | 1 | [[Text Editor]] outlined variant (2 when focused) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Width); tre: n/a: element absent in tre |
| editor | border color | `outline` | `outline` | `outline` | `outline` | [[Text Editor]], [[Colour Roles]] (focus `primary`) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Color); tre: n/a: element absent in tre |
| editor | corner radius | `shape.extra_small` | 4 | 4 | 4 | [[Shape]], [[Text Editor]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius); tre: n/a: element absent in tre |
| editor | font | `body_large` | 16/24/400/0.5 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| editor | icon size | - | N/A: the editor has no icon | N/A: as in Default | N/A: as in Default | [[Text Editor]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: no icon in the popup; tre: n/a: element absent in tre |
| editor | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]], [[Text Editor]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation); tre: n/a: element absent in tre |
| status line | height | - | 20 | 16 | 16 | design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| status line | font | `body_small` | 12/16/400/0.4 | 12/16/400/0.4 | 12/16/400/0.4 | [[Typography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| status line | padding | `space.1`, `space.2` | 0 12 0 12 | 0 8 0 8 | 0 8 0 8 | design choice, aligned with the editor's text edge, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding); tre: n/a: element absent in tre |

## Layout and overflow

- The body is placed by the [[Popup]] rules (flip on the placement axis, always inside the output, 8 dp edge margin); under a bottom bar it opens upward.
- Editor over status line, in one column; the editor takes the remaining height, the status line keeps its own.
- Text wraps by word (`Wrap: WORD`); the editor scrolls vertically when the text is taller than its height and the caret stays in view; the vertical scrollbar follows [[ADR-0003 Scrollbar rule]] ([[Scrollbar and Scroll Container]]). No horizontal scroll.
- The popup itself never scrolls: only the editor does.
- The status line is one line: `Saved`, `Saving` or `Not saved`, at most 9 characters, no truncation at the minimum width 240.

## Behaviour

- Open: the bar button press opens the popup; keyboard focus is in the editor and the caret is at the end of the text (an empty editor: position 0) within one frame; the caret is not selection-extended and no text is selected.
- Autosave: the text is saved `Autosave_Ms` (default 1000 ms) after the last change; each change restarts the wait (debounce); a save also happens on every close. Nothing is saved when the text is unchanged since the last save. No Save button.
- Close routes, all save before the popup is gone, none discards text: Escape; a press outside the popup (consumed, [[Popup]]); a press on the opener (toggle); Tab or Shift+Tab; the opener's surface or monitor disappearing. Escape and an outside press are therefore not "cancel": they keep what was typed.
- Keyboard: typing, arrows, Home, End, Shift selects, Ctrl+A, Ctrl+C, Ctrl+X, Ctrl+V, Enter inserts a newline, Page Up and Page Down as in [[Text Editor]]. Escape closes the popup and returns focus to the bar button. Tab and Shift+Tab insert no tab character and leave the editor: the module sets the engine property `tab_navigates` (tre 0.6.8) so Tab navigates; there is no Escape-then-Tab workaround ([[Text Editor]] states it for engines that lack the property). Leaving the editor closes the popup, since it holds no other focusable part, and focus goes to the control after the opener in the bar's order (Shift+Tab: before). Ctrl+Enter does nothing special in v1: it inserts a newline like Enter or nothing, as the editor does, and it never closes or submits.
- Text input rule: a press on the padding or on the status line keeps focus in the editor ([[Popup]], Launcher rule).
- Not resizable in v1: no handle, no resize cursor, no keys. #needs-verification-as-design-choice
- Touch: tap places the caret; a tap outside closes and saves.

## Tooltip and overlay behaviour

- The bar button has the module's tooltip (the opener, smallest control, [[ADR-0004 Tooltip rule]]); it does not show while the popup is open ([[Popup]]). The popup itself has none; the editor and status line have none.
- Overlay: a focused popup window on the shell's popup route ([[Popup]]); at most one popup at a time, so opening the Notes Popup closes another popup.
- Focus on open: the editor. Focus on close: the bar button, with its focus ring state restored; when Tab closed the popup, the next control.

## Motion

Opens and closes with the popup fade of 200 ms ([[ADR-0027 Shell popup and tooltip fade]], `FADE`; `SLIDE` is refused). Reduced motion: open and close are instant. The text is saved before the fade-out starts, not after it, so a close never waits on the fade to keep the text. Nothing else animates: the status text changes in one frame, no spinner.

## Accessibility

- Roles: the popup root is `dialog` with the accessible name `Title` (default `Notes`); the editor is a `textbox`, multi-line, named `Notes` (the editor name does not follow `Title`; a project that changes `Title` leaves it); the status line is a `status`-like polite live region (WAI-ARIA `status`).
- Name and description: the editor has `Placeholder` as its description while empty; the placeholder is not the only name ([[Text Field]]).
- Announcements: the status line is a polite live region. The module announces `Saved` at most once per save burst: a burst is the run of changes whose gaps are shorter than `Autosave_Ms`; the announcement happens when the save for that burst returns. `Saving` is shown as text and is not announced. `Not saved` is announced once per burst, politely. Opening and closing do not announce the status. ([[14 Accessibility Basics]], WCAG 2.2 SC 4.1.3.)
- Keys: Escape closes; Tab leaves; no key traps (WCAG 2.2 SC 2.1.2).
- Focus: the editor shows the focus ring of [[Focus Ring]] when it has focus; a popup does not cover the opener (SC 2.4.11, [[Popup]]).
- Contrast: editor text in `on_surface` on the `surface_container` body at least 4.5:1; placeholder and status text in `on_surface_variant` on the same body at least 4.5:1; editor outline `outline` at least 3:1 (SC 1.4.11); the `error` word `Not saved` at least 4.5:1. All in Light, Dark and High_Contrast.
- Target size: the editor is far above 24 by 24 dp (`target.min`); the status line is not a control.
- Colour is not the only cue: `Saved`, `Saving` and `Not saved` are words (SC 1.4.1).

## Dark and light

Roles only, no literal colour; the scheme follows the system ([[Theme Following the System]], [[ADR-0005 Theme follows the system]]). The contrast criteria hold in all three schemes.

## Defaults

| Setting | Default |
|---|---|
| `Title` | `Notes` |
| `Placeholder` | `Write a note` |
| `Autosave_Ms` | 1000 |
| `Max_Length` | none |
| Size | 320 by 240 dp (min 240 by 160, max 480 wide, 60 percent of the output high) |
| Resizable | no |
| Fade | 200 ms |
| Edge margin | 8 dp |
| Tab | leaves the editor (`tab_navigates`) |

## Acceptance criteria

Scripted input uses the toolkit's simulated pointer, key events and a fake frame and timer clock ([[Test Method]]); save timing reads the module's save event.

- [ ] AC-NTP-1 (scripted input): press the bar button; within one frame (17 ms) the focused node is the editor, the caret index equals the text length (0 for an empty note) and no text is selected. Pass: node id equals the editor and caret equals length.
- [ ] AC-NTP-2 (scripted input, fake clock): type `a` at t = 0, advance the clock to 999 ms: save event count 0 and status reads `Saving`. Advance to 1000 ms: save event count 1 with the text `a` and status reads `Saved`. Pass: counts 0 then 1.
- [ ] AC-NTP-3 (scripted input, fake clock): type `a` at t = 0 and `b` at t = 600 ms: at t = 1599 ms save count 0; at t = 1600 ms count 1 with the text `ab`. Pass: one save, 1000 ms after the last change.
- [ ] AC-NTP-4 (scripted input): with `Autosave_Ms` 250, a change at t = 0 saves at t = 250 ms and not at t = 249 ms. Pass: the key is honoured.
- [ ] AC-NTP-5 (scripted input, Escape): type `x`, press Escape at t = 100 ms. Pass: the popup is gone within one frame after the fade, a save event with the text `x` occurred before the popup closed, and reopening shows `x`.
- [ ] AC-NTP-6 (scripted input, outside press): type `x`, press outside the popup at t = 100 ms. Pass: a save with `x` occurred, the popup is closed, the press did not reach the element underneath ([[Popup]] AC-POP-2) and reopening shows `x`.
- [ ] AC-NTP-7 (scripted input, other close routes): for each of: Tab, Shift+Tab, a press on the bar button (toggle), removal of the opener's monitor: type `x` at t = 0, close at t = 100 ms. Pass: in each case a save with `x` occurred and the next open shows `x`. A text of 5000 characters survives the same four routes unchanged.
- [ ] AC-NTP-8 (scripted input, Tab): in the editor press Tab: the text is unchanged (no tab character inserted) and the focus left the editor within one frame; the editor has `tab_navigates` set. Pass: text equal, focus not on the editor.
- [ ] AC-NTP-9 (scripted input, focus return): open with the keyboard on the bar button (Enter), press Escape. Pass: the focused node is the bar button and its focus-visible state equals its state before opening ([[Popup]] AC-POP-5).
- [ ] AC-NTP-10 (scripted input, Ctrl+Enter): press Ctrl+Enter in the editor. Pass: the popup stays open, no save event beyond the debounce rule, and focus stays in the editor.
- [ ] AC-NTP-11 (AT tree assertion): the popup root has role `dialog` and name equal to `Title` (`Notes` by default, and a configured value when set); the editor has role `textbox`, multi-line and name `Notes`; the status line is a polite live region with text `Saved` or `Saving`. Pass: roles and names equal.
- [ ] AC-NTP-12 (scripted input, announcement rate): type 30 characters, one every 100 ms (a burst of 2900 ms), then wait 1000 ms. Pass: exactly one polite announcement `Saved` is queued, none for `Saving`, none at open and none at close. A second burst after the first save queues one more.
- [ ] AC-NTP-13 (geometry check): at default, compact and dense density, open the popup with an empty output of 1080 px height: width 320 dp, height 240 dp (default) as the table; with `Width` 600 the width is 480; with `Width` 100 the width is 240; with `Height` 100 the height is 160; on an output 300 dp high with `Height` 400 the height is 180 (60 percent). The body is at least 8 dp inside the output on every side. Pass: sizes ±1 px.
- [ ] AC-NTP-14 (token test, density): the popup takes the opener's density: opener `compact` gives padding 8 and editor text `body_medium` 14/20; opener `dense` gives padding 4 and `body_dense` 13/18; opener default gives padding 12 and `body_large` 16/24. Pass: values equal the Dimensions table.
- [ ] AC-NTP-15 (geometry check, resize): the popup has no resize handle: a press and drag at each edge and corner changes neither size, and no resize cursor shows. Pass: size unchanged.
- [ ] AC-NTP-16 (scripted input, scrolling): type 200 lines. Pass: the editor scrolls, a vertical scrollbar thumb appears by the rule of [[ADR-0003 Scrollbar rule]], the popup size is unchanged and the caret is in view.
- [ ] AC-NTP-17 (pixel check, empty state): an empty note shows `Write a note` in `on_surface_variant` in the editor; typing one character removes the placeholder in the same frame; the placeholder is not announced as a status ([[Empty States]]). Pass: pixel and node text.
- [ ] AC-NTP-18 (scripted input, `Max_Length`): with `Max_Length` 10, paste 25 characters. Pass: the text has 10 characters; with the key unset, 25 characters stay.
- [ ] AC-NTP-19 (scripted input, motion, ADR-0027): the popup reaches full opacity in 200 ms; with reduced motion on it is instant; the save happens before the fade-out starts. Pass: opacity at 0, 100, 200 ms; save timestamp earlier than the first fade-out frame.
- [ ] AC-NTP-20 (contrast script): in Light, Dark and High_Contrast: text `on_surface` on `surface_container` at least 4.5:1; `on_surface_variant` on `surface_container` (placeholder, status) at least 4.5:1; `outline` against `surface_container` at least 3:1; the `Not saved` text in `error` at least 4.5:1. Pass: all values above the thresholds.
- [ ] AC-NTP-21 (scripted input, save failure): with the save failing, type `x`. Pass: the status reads `Not saved`, the text `x` stays in the editor, one polite announcement is queued per burst and the next successful save shows `Saved`.
- [ ] AC-NTP-22 (review): the module's `.tdl` holds no literal colour, no size literal outside the Dimensions table and no Save or Close button; storage is not asserted by any criterion.

## Status in code

Per project; the Notes module is planned and is built first as a plain version, then restyled to this note.

| Project | Path | Status |
|---|---|---|
| tess-shell | not built (planned, tess-shell, 2026-12-04); read at origin/main, not run | absent; the storage location of the text is the module's choice and is not specified here |
| tess-ui | none | not applicable |
| tre | `text_input` with `multiline`, property `tab_navigates` (available since tre 0.6.8) | the engine provides the editor and Tab navigation #needs-verification |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| A popup holding an editable multi-line text; MD3 menus hold commands | A note taking surface; the text input rule of [[Popup]] applies | [[ADR-0001 MD3 role names are the specification vocabulary]] |
| No Save button; closing saves | A scratch note must never lose text; autosave replaces an explicit action | [[ADR-0001 MD3 role names are the specification vocabulary]] |
| Editor text 14/20 and 13/18 at compact and dense, not 16/24 | Desktop type scale | [[ADR-0029 Desktop density and type scale]] |
| Fade 200 ms, no slide | Shell popup design choice | [[ADR-0027 Shell popup and tooltip fade]] |

## Sources

- [[Popup]], [[Text Editor]], [[Text Field]], [[Empty States]], [[Keyboard Navigation]].
- [[ADR-0027 Shell popup and tooltip fade]], [[ADR-0029 Desktop density and type scale]], [[ADR-0003 Scrollbar rule]], [[ADR-0031 Platform scope, Linux only until the frameworks are stable]].
- WCAG 2.2 SC 4.1.3 Status Messages: https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html. SC 2.1.2 No Keyboard Trap: https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html. SC 1.4.1 Use of Color: https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html. SC 1.4.11 Non-text Contrast: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html.
- WAI-ARIA 1.2 roles `dialog`, `textbox`, `status`: https://www.w3.org/TR/wai-aria-1.2/
- Module brief: tess-shell Notes module, owner decision 2026-12-04 (keys `Title`, `Placeholder`, `Autosave_Ms`, `Max_Length`). Not verified against code: the module is not built.
