---
title: Dropdown Terminal
type: pattern
status: draft
owner: phil
created: 2026-12-04
updated: 2026-12-04
tags: [pattern, shell, terminal, layer, keyboard]
related: ["[[Terminal]]", "[[Layer Window]]", "[[Frame]]", "[[Text Selection]]", "[[Scrollbar and Scroll Container]]", "[[Keyboard Navigation]]", "[[Accessibility Tree]]", "[[14 Accessibility Basics]]", "[[Motion]]", "[[Colour Roles]]", "[[Spacing and Density]]", "[[ADR-0018 Terminal escape chord]]", "[[ADR-0021 Shortcut Mode reveals a hidden Bar]]", "[[ADR-0027 Shell popup and tooltip fade]]", "[[ADR-0029 Desktop density and type scale]]", "[[ADR-0031 Platform scope, Linux only until the frameworks are stable]]"]
depends_on: ["[[Terminal]]", "[[Layer Window]]"]
---

# Dropdown Terminal

> [!info] Summary
> A [[Terminal]] panel that drops down from the top edge of the focused output over the desktop when a global toggle key is pressed, holds exclusive keyboard focus while shown, and gives the keyboard back when hidden. It has no Material Design 3 counterpart. Linux only ([[ADR-0031 Platform scope, Linux only until the frameworks are stable]]). Every value is a Tesserae design choice (#needs-verification-as-design-choice) until the owner confirms it.

## Purpose

One quick shell reachable from anywhere with one key, with fixed rules for size, focus, leaving it and what a screen reader hears, so the keyboard-trap rule (WCAG 2.1.2) is met by construction.

## When to use and not

- Use when: the shell offers a terminal that is a tool to call up and dismiss, not a window.
- Do not use when: the terminal belongs to a window or panel (use the [[Terminal]] block in it); or the shell cannot reserve a global key.

## Anatomy

1. Panel: a shell layer surface ([[Layer Window]]) anchored to the top edge of the output, with no title bar and no close button.
2. Terminal grid: one [[Terminal]] filling the panel.
3. Bottom border: 1 dp, role `outline_variant`, the edge the user drags to resize.
4. Optional scroll position cue: a thin scrollbar per [[Scrollbar and Scroll Container]] ([[ADR-0003 Scrollbar rule]]) shown only while scrollback exists and the view is not at the bottom.

## Decisions

| Topic | Decision |
|---|---|
| Toggle key | F12 by default (#needs-verification-as-design-choice); the project sets it and must keep one; the key is a global shortcut |
| Host output | the focused output (the one holding keyboard focus or, with none, the pointer) |
| Width | the full output width by default; a project may set a fraction (10 to 100 percent) |
| Height | 40 percent of the output height by default, minimum 160 dp, maximum 90 percent |
| Background | role `surface` at full opacity (no transparency: text contrast stays as in [[Terminal]]) |
| Density | the shell density, `compact` by default ([[ADR-0029 Desktop density and type scale]]) |
| Click outside | does not hide the panel (the terminal is a workspace); focus moves to the clicked window, the keyboard grab ends, and the panel stays until toggled. Reason: a grab that outlives focus would block the other window |
| Output limit | line-by-line announcement of program output is not done; the cursor review keys of the screen reader read it (#needs-verification, not tried with Orca) |

## Layout and sizes

- Panel height = 40 percent of the output height, clamped to 160 dp to 90 percent; e.g. output 1080 dp high gives 432 dp.
- Resize: drag the bottom border (the hit region follows [[ADR-0032 Resize handle hit region of 4 px]] (4 px)); keyboard alternative Ctrl+Shift+Up and Ctrl+Shift+Down change the height by 5 percent of the output height per press, clamped as above.
- The grid takes the panel inside 0 padding; a resize changes `Columns` and `Rows` and informs the program ([[Terminal]]).
- Text, palette and focus ring are those of [[Terminal]]. The panel overlaps the desktop and windows, and moves nothing.
- Edge margin 8 dp applies to popups, not to this panel: it touches the top and side edges of the output.

## Behaviour

- Show: the toggle key fades the panel in over 200 ms ([[ADR-0027 Shell popup and tooltip fade]]); no slide, the panel is placed at once and only its opacity changes. With reduced motion it appears instantly ([[Motion]]).
- Hide: the toggle key hides it (fade 200 ms, instant with reduced motion). Hiding keeps the shell process and the scrollback.
- Keyboard: the shell holds exclusive keyboard focus only while the panel shows; hiding gives it back to the window that had focus before the show (or the desktop if none).
- Focus: on show the terminal has focus; on hide focus returns as above.
- Leaving: the toggle key; Ctrl+Shift+Escape ([[ADR-0018 Terminal escape chord]]) moves focus out of the terminal and hides the panel; a click on another window moves focus there and leaves the panel shown, without a grab. The terminal takes every other key ([[Terminal]]).
- Shortcut mode ([[ADR-0021 Shortcut Mode reveals a hidden Bar]]) does not hide the panel and the toggle key still works in it.
- Scrolling: wheel scrolls the scrollback; Shift+PageUp and Shift+PageDown scroll by one page; Shift+Home and Shift+End go to the top and the bottom; typing any other key returns to the bottom.
- Copy and paste: Ctrl+Shift+C copies the selection and Ctrl+Shift+V pastes; Ctrl+C and Ctrl+V go to the program. Selection by drag follows [[Text Selection]]; middle-click pastes the primary selection where the platform has one.
- Multi-output: one panel exists; it shows on the focused output and moves with the toggle to the output focused at the next show.

## Keyboard

Toggle key (global); Ctrl+Shift+Escape (leave and hide); Ctrl+Shift+Up and Ctrl+Shift+Down (height); Shift+PageUp, Shift+PageDown, Shift+Home, Shift+End (scrollback); Ctrl+Shift+C and Ctrl+Shift+V (clipboard). All other keys go to the program ([[Keyboard Navigation]]). No keyboard trap (WCAG 2.1.2): the toggle key and the chord are two ways out, and the chord is shown in the terminal's description.

## Accessibility

- The terminal node keeps its role and name per [[Terminal]] (`textbox`, named "Terminal", description naming the chord).
- On show the panel announces "Terminal shown" once and on hide "Terminal hidden" once, politely ([[Accessibility Tree]]); program output is not announced.
- Focus ring and contrast are those of [[Terminal]]; the 1 dp border is a decoration, not the only cue of the panel's edge: the `surface` background against the desktop and the fade carry it (WCAG 1.4.11 not relied on, #needs-verification).
- Reduced motion: no fade ([[14 Accessibility Basics]]).

## Acceptance criteria

- [ ] AC-DDT-1 (geometry check): on a 1920 by 1080 dp output with defaults, the shown panel is anchored at y 0, spans 1920 dp, and is 432 dp high; on a 360 dp high output it is 160 dp. Pass: rectangles equal within 1 dp.
- [ ] AC-DDT-2 (geometry check): with a configured height of 95 percent of a 1080 dp output the panel is 972 dp (90 percent). Pass: height equals 972 dp.
- [ ] AC-DDT-3 (pixel check): the panel background is the `surface` colour at alpha 1.0 and the bottom border is 1 dp of `outline_variant`; no title bar exists. Pass: sampled pixels equal the role values.
- [ ] AC-DDT-4 (scripted input): Ctrl+Shift+Down then Ctrl+Shift+Up changes the height by 5 percent of the output each press (54 dp at 1080), clamped at 160 dp and 90 percent; dragging the bottom border gives the same clamping. Pass: heights equal.
- [ ] AC-DDT-5 (scripted input): pressing the toggle key from another window shows the panel with focus in the terminal; pressing it again hides it and the previously focused window has focus. Pass: focus owner after each press equals.
- [ ] AC-DDT-6 (pixel check): at 100 ms after the show key the panel opacity is between 0.2 and 0.8, at 200 ms plus one frame it is 1.0, and its position never changes (no slide); with reduced motion opacity is 1.0 at the first frame. Pass: sampled opacity and position equal.
- [ ] AC-DDT-7 (scripted input): while shown, a key typed with a recording program on the pty reaches the terminal; after hiding, the same key reaches the previously focused window and the panel holds no keyboard grab (the compositor reports `keyboard_interactivity` none). Pass: byte counts and grab state equal.
- [ ] AC-DDT-8 (scripted input): Ctrl+Shift+Escape delivers 0 bytes to the program, moves focus out and hides the panel; Tab delivers 0x09 to the program and keeps focus. Pass: byte counts, focus owner and visibility equal.
- [ ] AC-DDT-9 (scripted input): a click on another window while shown moves focus to it, ends the keyboard grab, and leaves the panel shown; the toggle key then hides it. Pass: focus owner, grab state and visibility equal.
- [ ] AC-DDT-10 (scripted input): with 200 lines of scrollback, Shift+PageUp moves the view one page up, Shift+Home to the top, Shift+End to the bottom, the wheel moves by its own step, and typing "a" while scrolled up returns to the bottom and sends "a". Pass: top line index and bytes equal.
- [ ] AC-DDT-11 (scripted input): Ctrl+Shift+C copies a drag selection without sending a byte, Ctrl+Shift+V pastes it into the program, Ctrl+C sends 0x03. Pass: clipboard text and bytes equal.
- [ ] AC-DDT-12 (AT tree assertion): one show produces exactly one polite announcement "Terminal shown" and one hide exactly one "Terminal hidden"; printing 100 lines produces zero announcements. Pass: announcement counts equal.
- [ ] AC-DDT-13 (AT tree assertion): the terminal node has role `textbox`, the name "Terminal", the focus after show, and a description containing the chord. Pass: strings equal.
- [ ] AC-DDT-14 (scripted input): with two outputs and focus on the second, the toggle key shows the panel on the second output only; with the toggle again after focusing the first, it shows on the first. Pass: output of the panel equals.
- [ ] AC-DDT-15 (token test): the panel's density is the shell density (`compact` by default) and the terminal text is 13/18 per [[Terminal]]. Pass: values equal.

## Status in code

| Project | Path | Status per spec |
|---|---|---|
| tess-shell | not built (planned, tess-shell, 2026-12-04); read at origin/main, not run | absent: AC-DDT-1 to 15 fail |
| tess-ui | not applicable | not applicable |
| tre | `tre:crates/engine-py/src/terminal.rs` supplies the Terminal; the layer surface is the shell's (read at origin/main, not run) | not re-checked |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| Element added that MD3 lacks | a call-up terminal panel for the shell | [[ADR-0001 MD3 role names are the specification vocabulary]] |
| Fade 200 ms, above the 100 ms recommendation | shell setting for popups | [[ADR-0027 Shell popup and tooltip fade]] |

## Sources

- [[Terminal]], [[ADR-0018 Terminal escape chord]], [[ADR-0027 Shell popup and tooltip fade]], [[Layer Window]], [[Keyboard Navigation]].
- WCAG 2.2 SC 2.1.2 No Keyboard Trap: https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html
- Owner decision of 2026-12-04 on built-in shell modules (relayed; not verified).
