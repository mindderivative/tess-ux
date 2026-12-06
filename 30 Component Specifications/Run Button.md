---
title: Run Button
type: component
status: draft
owner: phil
created: 2026-12-05
updated: 2026-12-05
tags: [component, shell, module, button]
related: ["[[Confirm Popup]]", "[[Bar]]", "[[Button]]", "[[Popup]]", "[[Tooltip]]", "[[Progress Indicator]]", "[[Focus Ring]]", "[[State Layers]]", "[[Colour Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Iconography]]", "[[Spacing and Density]]", "[[Resource Meter]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0025 Shell outline and high contrast status colours, accent never text]]", "[[ADR-0029 Desktop density and type scale]]"]
depends_on: ["[[Bar]]", "[[Confirm Popup]]", "[[ADR-0029 Desktop density and type scale]]"]
---

# Run Button

> [!info] Summary
> A button in a shell [[Bar]] that runs one configured command when pressed, optionally after a confirmation ([[Confirm Popup]] is the target form; version 1 confirms in place, see Deviations). Tesserae-specific: Material Design 3 has no counterpart beyond the [[Button]]. Status in code: built by tess-shell as the module `Run_Button` (reported by tess-shell through bot:Orchestrator, 2026-12-05; not read from code, not run).

## Purpose

Give the bar a one-press launcher for a command the user runs often (lock the screen, start a backup, restart a service) without opening a terminal, with a confirmation step where the command is not harmless.

## When to use and not

- Use when: one fixed command is run on a press and its exact text is known to the person who configures the bar.
- Do not use when: the user types the command ([[Terminal]], [[Dropdown Terminal]]); the choice is among several commands ([[Menu]]); the command needs input, a shell expression or a pipeline (a script file is the command instead).
- The command is never edited by the person who presses the button; it comes from the configuration.

## Anatomy

1. Button: a bar item with an optional leading icon and the label, role `button`.
2. State cue: a circular indicator while running, a result icon after the command ends.
3. Confirmation (when `Confirm` is true): in version 1 the question with a Run and a Cancel button, drawn in place of the button; the target form is the anchored [[Confirm Popup]].

## Variants

| Variant | Use | Differences |
|---|---|---|
| Direct | the command is harmless or easy to undo | `Confirm: false` (default): a press runs the command |
| Confirmed | the command changes or stops something | `Confirm: true`: a press shows the confirmation; the command runs only from its Run action |

Keys (TDL style, stable): `Label` (string, shown on the button), `Command` (one string; the module splits it into an argument list with shlex rules and runs it without a shell, so no pipes, redirections or variable expansion), `Confirm` (BOOL, default false), `Confirm_Text` (string, default `Run this command?`). `Working_Directory` is not a key of the module in version 1 (the shell's Run action has one); it is a planned optional param, to be added without changing the keys above. `Style`, `Name`, `Tooltip` and `Class` are block keys on a module call and are never param names ([[Resource Meter]]).

## States

The button states are those of the [[Button]] (hover, focus, pressed, disabled) with the bar item look; this note adds the run states.

| State | Visual change | Token values |
|---|---|---|
| `IDLE` | the label (and icon) as a bar button; the tooltip shows the command text | label `on_surface` |
| `RUNNING` | a circular indeterminate indicator replaces the leading icon (or sits before the label), the label stays, further presses do nothing, the button stays focusable (a Tab stop); tooltip `Running <command>` | indicator `primary` ([[Progress Indicator]]); the button content stays `on_surface` |
| `RESULT_OK` | the glyph `mdi:check` for 3 s, then `IDLE`; tooltip `Done` | icon `success` plus the changed glyph and the tooltip word ([[ADR-0025 Shell outline and high contrast status colours, accent never text]]) |
| `RESULT_ERROR` | the glyph `mdi:alert-circle` for 3 s, then `IDLE`; tooltip `Exited with code N`, or `Could not start <program>: <reason>` when the process could not start | icon `error` plus the changed glyph and the tooltip words |
| Disabled | the whole button at 38 percent of `on_surface`; no press | [[State Layers]] |

The module starts the command itself on a worker thread and waits for it, so all four run states exist. Color is never the only cue: the result glyphs differ in shape and the tooltip carries words (WCAG 2.2 SC 1.4.1); the label text stays `on_surface`.

## Tokens used

Roles per the State table ([[Colour Roles]]); type: the Bar label role of the density (`label_large` at default and compact, `title_dense` at dense, [[Typography]], [[ADR-0029 Desktop density and type scale]]); shape: the bar item corner of [[Bar]]; spacing and density: [[Spacing and Density]].

## Sizing and density

| Level | Button height | Horizontal padding | Icon | Gap icon to label |
|---|---|---|---|---|
| default | 40 | 12 | 18 | 8 |
| compact | 32 | 8 | 18 | 8 |
| dense | 28 | 4 | 16 | 4 |

The hit area is the whole button, at least 24 by 24 dp ([[Spacing and Density]]). The values are design choices #needs-verification-as-design-choice that follow the Bar item rows of [[Bar]].

## Dimensions and defaults

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| button | height | `density.control_height` | 40 | 32 | 28 | [[Spacing and Density]], [[Bar]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| button | min width | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], WCAG 2.5.8 | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width); tre: n/a: element absent in tre |
| button | min height | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], WCAG 2.5.8 | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Height); tre: n/a: element absent in tre |
| button | padding | `density.row_padding_x` | 0 12 0 12 | 0 8 0 8 | 0 4 0 4 | [[Spacing and Density]], design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding); tre: n/a: element absent in tre |
| button | margin | - | N/A: the Bar places its items and sets the outer space | N/A: as in Default | N/A: as in Default | [[Bar]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Margin); tre: n/a: element absent in tre |
| button | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] (icon or indicator to label) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| button | border width | - | 0 | 0 | 0 | [[Bar]], design choice, [[ADR-0029 Desktop density and type scale]] (a bar button draws no border) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Width); tre: n/a: element absent in tre |
| button | border color | - | N/A: the button draws no border | N/A: as in Default | N/A: as in Default | [[Colour Roles]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Color); tre: n/a: element absent in tre |
| button | corner radius | `shape.small` | 8 | 8 | 8 | [[Shape]], [[Bar]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius); tre: n/a: element absent in tre |
| button | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (dense is `title_dense`) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| button | icon size | - | 18 | 18 | 16 | [[Iconography]], [[Button]] (leading icon sizes) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height of the SVG block); tre: n/a: element absent in tre |
| button | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation percentage); tre: n/a: element absent in tre |
| running indicator | icon size | - | 18 | 18 | 16 | [[Progress Indicator]], [[Iconography]] (scaled to the icon slot) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height); tre: n/a: element absent in tre |
| result icon | icon size | - | 18 | 18 | 16 | [[Iconography]] (`mdi:check`, `mdi:alert-circle`) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height of the SVG block); tre: n/a: element absent in tre |

## Layout and overflow

- One row: optional icon or indicator, then the label; the label is one line and ends in an ellipsis at the end when the Bar slot is narrower than the text; the full label is in the accessible name and the tooltip ([[Tooltip]]).
- The module width is constant across `IDLE`, `RUNNING` and the result states (the icon slot is always present), so the Bar does not shift. While the in-place confirmation is shown the item is as wide as the question and its two buttons need; that is the only width change.

## Behaviour

- Pointer: a press runs the command (`Confirm` false) or shows the confirmation (`Confirm` true); a press while `RUNNING` does nothing.
- Keyboard: the button is a Tab stop; Enter and Space press it. In the in-place confirmation the initial focus is on Cancel; Enter presses the focused button; Escape cancels; after Run or Cancel focus returns to the button ([[Confirm Popup]] rules apply).
- Running: the module starts the command with the argument list from `Command` (shlex rules, no shell) using Popen on a worker thread and waits for it; it never passes the text to a shell. The child runs in its own session and keeps running if the shell quits.
- A command that cannot start (program not found, not executable) ends in `RESULT_ERROR` with the tooltip `Could not start <program>: <reason>` and one warning in the log; never a modal and never a toast.
- Concurrency: one run at a time per button; a second press while `RUNNING` is ignored (no queue).
- The command text is shown in the `IDLE` tooltip, in the confirmation and in the accessible description; it is never editable here.
- A tooltip whose text is empty or only white space is not rendered ([[Tooltip]] AC-TIP-24, AC-RUN-13).

## Tooltip and overlay behaviour

The button carries a tooltip with the command text in `IDLE`, `Running <command>` in `RUNNING`, `Done` after exit code 0, `Exited with code N` after another exit code and `Could not start <program>: <reason>` when the process did not start ([[ADR-0004 Tooltip rule]]: the tooltip belongs to the smallest control, this button). Version 1 has no overlay; the target form opens the [[Confirm Popup]].

## Motion

The running indicator spins; under reduced motion it shows a still arc ([[Progress Indicator]]). The 3 s result cue is a timer, not an animation.

## Accessibility

- Role `button`; name `Label`, with `, running` while `RUNNING`, `, done` after success and `, failed` after a failure (the suffix holds for the 3 s result cue); description `Runs: {Command}` truncated to 200 characters. These are not a live region: results are not announced in v1.
- A press while `RUNNING` is not available: the button exposes `disabled` for the press and stays focusable so keyboard focus is not lost.
- Contrast: the label 4.5:1 against the Bar surface; the result icons 3:1; `success` and `error` are never the text color ([[Colour Roles]] rule 12).
- Target size: at least 24 by 24 dp.

## Dark and light

All colors are roles and follow the scheme; the indicator and result icons keep their contrast in Light, Dark and High_Contrast ([[Theme Following the System]]).

## Defaults

| Setting | Default |
|---|---|
| `Label` | required, no default |
| `Confirm` | false |
| `Confirm_Text` | `Run this command?` |
| Result cue duration | 3 s |

## Acceptance criteria

- [ ] AC-RUN-1 (geometry check): at default, compact and dense the button is 40, 32 and 28 dp high, at least 24 by 24 dp, and its width is the same in `IDLE`, `RUNNING` and a result state. Pass: bounds equal.
- [ ] AC-RUN-2 (scripted input): with `Confirm` false a press runs the command once; with `Confirm` true a press shows the confirmation and runs nothing until its Run action. Pass: process start count and confirmation state after each press.
- [ ] AC-RUN-3 (scripted input): `Command` `printf 'a b'` is split into two arguments by shlex rules (`printf`, `a b`) and run without a shell: a `Command` of `echo hi; echo bye` passes `hi;` `echo` `bye` as arguments, not two commands; `$HOME` is not expanded. Pass: the received argument list equals.
- [ ] AC-RUN-4 (scripted input): while `RUNNING` a second press and a second Enter start nothing; the button stays a Tab stop. Pass: process count 1, focus owner equal.
- [ ] AC-RUN-5 (pixel check): `RUNNING` shows the indicator in `primary` in the icon slot with the label unchanged; under reduced motion the arc is still. Pass: pixels and frame comparison.
- [ ] AC-RUN-6 (scripted input): a command that cannot start (`/nonexistent`) ends `RUNNING` in `RESULT_ERROR` with the tooltip `Could not start /nonexistent: <reason>`, writes one warning to the log and leaves no toast, no modal and no extra layer. Pass: tooltip text, log count and layer count 0.
- [ ] AC-RUN-7 (AT tree assertion): the button has role `button`, a name equal to `Label` plus `, running`, `, done` or `, failed` in the matching state, a description starting `Runs:` and no live region; `disabled` is exposed while `RUNNING`. Pass: property equality in each state.
- [ ] AC-RUN-8 (scripted input): a tooltip shows after 500 ms with the command text in `IDLE` and `Running <command>` in `RUNNING`; no tooltip appears on any other node of the module ([[ADR-0004 Tooltip rule]]). Pass: tooltip count and text.
- [ ] AC-RUN-9 (scripted input): for a command exiting 0 and one exiting 3 the button shows `mdi:check` and then `mdi:alert-circle` for 3 s ± 100 ms, then `IDLE`; the tooltips read `Done` and `Exited with code 3`. Pass: glyphs, timing and text.
- [ ] AC-RUN-10 (review): the module `.tdl` defines no size or color literal that a token provides, and no param is named `Style`, `Name`, `Tooltip` or `Class`. Pass: reviewer finds none.
- [ ] AC-RUN-11 (scripted input, in-place confirmation): with `Confirm` true a press replaces the button by the `Confirm_Text` question and a Run and a Cancel button; focus is on Cancel; Enter on Cancel, Escape and a press outside restore the button and run nothing; Run runs the command once and restores the button in `RUNNING`; a second Run press runs nothing. Pass: process count, item content and focus owner after each step.
- [ ] AC-RUN-12 (scripted input, own session): a command that outlives the shell keeps running when the shell quits (the child is in its own session). Pass: the child process is alive after the shell exits.
- [ ] AC-RUN-13 (scripted input, blank tooltip): in `IDLE` with a `Command` that is empty or only white space the button shows no tooltip ([[Tooltip]] AC-TIP-24) and has no description; a real command shows one. Pass: layer count 0 for "" and "   " and 1 for a real command.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-ui | none | not applicable: element absent in tess-ui |
| tess-shell | module `Run_Button` (keys `Label`, `Command`, `Confirm`, `Confirm_Text`; the Run action takes a command list and a `Working_Directory`; reported by tess-shell through bot:Orchestrator, 2026-12-05) | built as specified here with the in-place confirmation of Deviations; AC-RUN-1 to AC-RUN-12 not run |
| tre | none | not applicable |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| A bar button with run states and an optional confirmation | a shell launcher for a configured command; MD3 has no such element | [[ADR-0029 Desktop density and type scale]] |
| The command runs without a shell, from one string split by shlex rules | no shell injection from configuration text; the owner and tess-shell decision relayed by bot:Orchestrator | none (project decision) |
| Version 1 confirms in place: the question with Run and Cancel replace the button, instead of the anchored [[Confirm Popup]] | a shipped popup needs a second module to draw it; the keys do not change when it moves to a real popup later | none (tess-shell decision relayed by bot:Orchestrator) |

## Sources

- tess-shell module report and answers relayed by bot:Orchestrator (2026-12-05); not read from code.
- [[Confirm Popup]], [[Bar]], [[Button]], [[Progress Indicator]], [[ADR-0025 Shell outline and high contrast status colours, accent never text]].
- WCAG 2.2 SC 1.4.1 Use of Color, SC 2.5.8 Target Size (Minimum).
