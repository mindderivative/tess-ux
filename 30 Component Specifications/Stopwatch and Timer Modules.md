---
title: Stopwatch and Timer Modules
type: component
status: draft
owner: phil
created: 2026-12-08
updated: 2026-12-08
tags: [component, module, bar, time]
related: ["[[Bar]]", "[[Clock Module]]", "[[Battery Module]]", "[[Power Menu Module]]", "[[Tray Item]]", "[[Progress Indicator]]", "[[Tooltip]]", "[[Menu]]", "[[Menu Item]]", "[[Popup]]", "[[Notification Mirror Module]]", "[[Notifications]]", "[[Keyboard Navigation]]", "[[Focus Ring]]", "[[State Layers]]", "[[Iconography]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[14 Accessibility Basics]]"]
depends_on: ["[[Bar]]", "[[Menu]]", "[[Progress Indicator]]", "[[ADR-0024 Shell tray and task item sizes]]", "[[ADR-0029 Desktop density and type scale]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0027 Shell popup and tooltip fade]]"]
---

# Stopwatch and Timer Modules

> [!info] Summary
> The Stopwatch and the Timer are two shell [[Bar]] modules that show a running time as text: the Stopwatch counts up, the Timer counts down from a set duration to zero and then shows a lasting finish state. A click starts and pauses, a middle click resets, a context menu offers the same and, for the Timer, a few durations. No Material Design 3 counterpart (Tesserae-specific; nearest patterns: the [[Clock Module]] text and a [[Progress Indicator]] under it). The shell vault design page `Stopwatch and Timer Modules` (shell vault, `40 Specifications/Modules/`) owns the TDL keys, the states and the values sent; this note owns the UX behavior and the acceptance criteria. Status in code: see the section near the end.

## Purpose

Let a person time something or wait for something without leaving the desktop: a tea timer, a pomodoro, a meeting stopwatch. The time is always visible in the Bar, the state is readable without color, and the end of a Timer is not missed even when the user looked away: the finish state stays until the user resets it.

## When to use and not

- Use when: a Bar needs a small timer or stopwatch for one activity; several can sit side by side, each with its own `Label`.
- Do not use when: laps, alarms at a wall-clock time, a list of timers or a sound are wanted (out of scope in the shell design page); the time of day is wanted ([[Clock Module]]); a task shows progress ([[Progress Indicator]]).
- The Timer is not a notification service: the desktop notification at zero is one optional call to the session's server and never the only cue (Behavior, Finish).

## Anatomy

1. Root: one Bar item box, a single Tab stop, role `button`, carries the tooltip, the state layer and the focus ring.
2. Glyph: a state glyph slot before the text, always present so the width does not change with the state: Stopwatch idle and running `mdi:timer-outline`, Timer idle and running `mdi:timer-sand`, paused `mdi:pause` (both), Timer finished `mdi:bell`. Decorative, hidden from assistive technology.
3. Label (optional): the use's `Label`, one line, before the time, in secondary color; absent when `Label` is empty.
4. Time: the running time as one line of text.
5. Progress bar (Timer only): a 2 dp rule along the bottom edge of the root, track and fill; decorative, hidden from assistive technology.
6. Menu (on request): a [[Menu]] popup with Start or Pause, Reset and, for the Timer, a Set duration submenu.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Stopwatch | Count up from 00:00 | no progress bar, no finish state, no Set duration |
| Timer | Count down from `Duration` | progress bar, finish state, Set duration submenu |
| Labeled | `Label` set | the Label shows before the time |

Keys (the shell vault names, used exactly): `Label` (string, empty), `Duration` (Timer, seconds, 1 to 359999, default 300), `Notify` (Timer, default true), `Auto_Start` (default false), `Tenths` (design only, not in v1). Values from the module: `text`, `state` (IDLE, RUNNING, PAUSED, FINISHED), `progress` (Timer, 0 to 1), `tooltip`. Actions: `toggle`, `reset`, `set_duration`. `Style`, `Name`, `Tooltip` and `Class` are block keys, not params. This note adds no key.

## States

The format is `mm:ss`, and `h:mm:ss` from one hour (up to 99:59:59). The Timer shows the full duration while IDLE and the whole seconds left, rounded up, while counting, so 00:00 appears only when it is over. The Stopwatch shows whole seconds elapsed.

| State | Visual change | Token values |
|---|---|---|
| IDLE (Stopwatch) | text 00:00, kind glyph, `on_surface` | [[Color Roles]] |
| IDLE (Timer) | the full duration, kind glyph, empty track | `on_surface`, track `surface_container_highest` |
| RUNNING | text `on_surface`, kind glyph, the time changes once a second; Timer fill grows | fill `primary` |
| PAUSED | text and glyph `on_surface_variant` (dimmed, not 38 percent), pause glyph in place of the kind glyph; the time holds; Timer fill holds | fill `on_surface_variant` |
| FINISHED (Timer) | text `00:00` in `primary`, bell glyph in `primary`, the bar full in `primary` (the 2 dp underline); stays until reset or toggle; no blinking | [[Color Roles]] |
| Hover, pressed | state layer in `on_surface`, 8 and 10 percent | [[State Layers]] |
| Focus (keyboard) | state layer 10 percent plus focus ring | [[Focus Ring]] |
| Menu open | the root keeps its hover look; `expanded` true | [[State Layers]] |
| Disabled, hidden | not applicable: the module is never disabled and never hidden | not applicable |

Every state differs by more than color: a different glyph (pause, bell), a dimmed versus normal weight of text, a bar length, and the words in the tooltip and the description (WCAG 2.2 SC 1.4.1). The finish state is static: nothing flashes or pulses (WCAG 2.2 SC 2.3.1) and `error` is not used, because a finished timer is information, not a fault.

## Tokens used

[[Color Roles]]: `on_surface` text and glyph, `on_surface_variant` Label and paused look, `primary` running fill and finish look, `surface_container_highest` track; ADR-0025 applies: `primary` and `on_surface` are the text roles, `accent` is never text ([[ADR-0025 Shell outline and high contrast status colors, accent never text]]). Type: [[Typography]] and [[ADR-0029 Desktop density and type scale]]. Shape `shape.full` ([[Shape]]); elevation `elevation.level0` ([[Elevation]]); the menu per [[Menu]]; motion per [[Motion]].

## Sizing and density

| Level | Item height | Glyph | Time text | Label text | Padding x | Menu entry |
|---|---|---|---|---|---|---|
| default | 32 | 18 | 14/20 | 12/16 | 8 | 40 |
| compact | 24 | 18 | 14/20 | 12/16 | 6 | 32 |
| dense | 24 | 16 | 13/18 | 12/16 | 4 | 28 |

The item has the height of a [[Tray Item]] (32, 24, 24, [[ADR-0024 Shell tray and task item sizes]]) and never goes below the 24 dp pointer minimum ([[Spacing and Density]]). Dense text is 13/18 and the 2 dp bar sits inside the 24 dp item under an 18 dp line. The menu follows the density of its opener.

## Dimensions and defaults

The root takes the Tray Item height; padding, glyph and bar are design choices #needs-verification-as-design-choice. The three density columns for the Timer progress bar are equal on purpose.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| root | height | - | 32 | 24 | 24 | [[ADR-0024 Shell tray and task item sizes]], [[Tray Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| root | min width | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], WCAG 2.2 SC 2.5.8 | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width); tre: n/a: element absent in tre |
| root | min height | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], WCAG 2.2 SC 2.5.8 | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Height); tre: n/a: element absent in tre |
| root | padding | `space.*` | 0 8 0 8 | 0 6 0 6 | 0 4 0 4 | [[Spacing and Density]], design choice, proposed ADR: Bar text item padding | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding); tre: n/a: element absent in tre |
| root | margin | - | N/A: the Bar sets the space between modules | N/A: as in Default | N/A: as in Default | [[Bar]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Margin); tre: n/a: element absent in tre |
| root | gap | `space.2` | 4 | 4 | 4 | [[Spacing and Density]], [[Tray Item]] (gap between items) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| root | border width | - | 0 | 0 | 0 | [[Bar]], the module draws no border | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Width); tre: n/a: element absent in tre |
| root | border color | - | N/A: the module draws no border | N/A: as in Default | N/A: as in Default | [[Color Roles]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Color); tre: n/a: element absent in tre |
| root | corner radius | `shape.full` | 16 | 12 | 12 | [[Shape]] (half the height; shapes the state layer) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius); tre: n/a: element absent in tre |
| root | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation percentage); tre: n/a: element absent in tre |
| glyph | icon size | - | 18 | 18 | 16 | [[Iconography]] (button label icon sizes) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (Width, Height of the SVG block); tre: n/a: element absent in tre |
| time | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (dense is `title_dense`) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| label | font | `body_small` | 12/16/400/0.4 | 12/16/400/0.4 | 12/16/400/0.4 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (small text does not scale) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| progress bar | height | - | 2 | 2 | 2 | [[Progress Indicator]] (4 dp there), design choice, proposed ADR: Timer progress bar thickness | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (Height); tre: n/a: element absent in tre |
| progress bar | corner radius | `shape.full` | 1 | 1 | 1 | [[Shape]], [[Progress Indicator]] (rounded ends) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (Corner_Radius); tre: n/a: element absent in tre |
| menu | min width | - | 112 | 112 | 112 | [[Menu]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width in the Popup Style); tre: n/a: element absent in tre |
| menu | corner radius | `shape.extra_small` | 4 | 4 | 4 | [[Shape]], [[Menu]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius in the Popup Style); tre: n/a: element absent in tre |
| menu | elevation | `elevation.level2` | 2 | 2 | 2 | [[Elevation]], [[Menu]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation in the Popup Style); tre: n/a: element absent in tre |
| menu entry | height | `density.menu_item_height` | 40 | 32 | 28 | [[Spacing and Density]], [[Menu Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| menu entry | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[Menu Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |

## Layout and overflow

- The item is one row: glyph, Label (when set), time, gap 4 between them, vertically centered; the progress bar lies along the bottom edge of the root across the content width. Nothing wraps.
- Width of the time: the module reserves the width of the widest text of the current format (`mm:ss` or `h:mm:ss`, built from the widest digit of the font) so a changing digit never moves the neighbors in the Bar. Tabular figures would do the same and need a font feature the engine does not expose (a request to tre #needs-verification); the reserved width is the interim rule. The width changes once when the text goes from `mm:ss` to `h:mm:ss`, which is accepted.
- Label: one line, at most 96 dp at default, 80 at compact and 64 at dense (design choice, proposed ADR: Bar item label width, #needs-verification-as-design-choice), ellipsis at the end, never between the glyph and the time; the full Label is in the tooltip and the accessible name. With an empty `Label` the slot takes no room.
- Many instances: each use is its own item with its own state, tooltip and menu; the Bar spaces them with its module gap; Tab visits them in layout order.

## Behavior

- Pointer: a click calls `toggle`; a middle click calls `reset` (proposed default in the shell design page; a project may map other events); a secondary click opens the menu. Hover shows the tooltip after 500 ms. A press on an idle Timer starts it; a press on a FINISHED Timer resets and starts it again.
- Keyboard: one Tab stop per instance. Enter and Space call `toggle`. Delete calls `reset` (in IDLE nothing changes). The Menu key and Shift+F10 open the menu with the first enabled entry highlighted. Escape is not a reset key: it keeps its place in the Escape order of [[11 Interaction]] (a visible tooltip first, then the menu) and otherwise passes up. Mnemonics and arrows in the menu are those of [[Menu]]. Reachable in Shortcut Mode as any Bar item ([[Keyboard Navigation]]).
- Menu: Start (RUNNING: Pause; PAUSED: Resume; FINISHED: Start again), Reset (disabled in IDLE), and for the Timer a divider and Set duration with a submenu 1 minute, 5 minutes, 10 minutes, 25 minutes (`set_duration` with 60, 300, 600, 1500); the submenu entries are disabled while RUNNING, and a pick returns the Timer to IDLE with the new full duration. No Custom entry in v1. Pick runs the action once and closes the menu; focus returns to the root.
- Counting, finish and values follow the shell design page: a monotonic start time plus the time already counted, one tick a second only while a use runs, `Duration` changes apply on the next reset.
- Finish: at zero the module sets FINISHED, shows the finish look, makes one assertive announcement (below) and, when `Notify` is true, makes one call to the session's notification server. Boundary: the module is only a client of `org.freedesktop.Notifications`; it sends the summary `{Label} finished` (`Timer finished` without a Label) and nothing else; whether it appears as a toast, plays a sound or is held by Do Not Disturb is the server's decision, outside this module and outside the shell, which does not own that name ([[Notification Mirror Module]], [[Notifications]]). With no server the call is logged and nothing else changes. The finish look in the Bar is the guaranteed cue and remains until reset.
- Touch: a tap toggles; a long press opens the menu; the item is at least 24 dp high and 48 dp in a touch context.

## Tooltip and overlay behavior

One tooltip on the root, 500 ms hover delay, at once on keyboard focus, dismissed by Escape, press and leave ([[Tooltip]], [[ADR-0004 Tooltip rule]]). Text is the `tooltip` value, then a hint sentence (design choice #needs-verification-as-design-choice): Stopwatch idle `Stopped. Click to start`; running `Work: Running, 02:10. Click to pause, middle click to reset`; paused `Work: Paused, 02:10. Click to resume, middle click to reset`; Timer idle `Tea: Ready, 04:00. Click to start`; running `Tea: Running, 03:12 left of 04:00. Click to pause, middle click to reset`; finished `Tea: Finished. Click to start again, middle click to reset`. The leading `Label:` is dropped when empty. The text updates while shown and is never announced. The menu is a non-modal [[Popup]] with a keyboard grab; no tooltip shows while it is open.

## Motion

No animation. The time and the fill change in one frame per second; the fill moves in whole steps and never eases (so there is nothing to remove for reduced motion, and it never moves faster than once a second). The menu and tooltip fade follow [[ADR-0027 Shell popup and tooltip fade]], instant under reduced motion ([[14 Accessibility Basics]]).

## Accessibility

- Role: `button` (the item acts, so the ARIA `timer` role, which is not interactive, does not fit; the engine has no `timer` role today and none is requested, [[UXREQ-004 Accessibility roles]]). `haspopup` menu and `expanded` while the menu is open (request if the engine lacks it #needs-verification).
- Name: stable, kind plus Label: `Timer, Pomodoro` or `Stopwatch, Work`; without a Label just `Timer` or `Stopwatch`. Description: the value and the state, `24:51 remaining, running` (Timer), `12:03 elapsed, running` (Stopwatch), `Ready, 05:00`, `Paused, 04:12 remaining`, `Finished`. Heard together: `Timer, Pomodoro, 24:51 remaining, running`. The description is refreshed each second without announcing (the node is not a live region); the name never changes with the time.
- Announcements: the live time is never announced per second. One polite announcement for each state change the user causes: `Pomodoro running`, `Pomodoro paused`, `Pomodoro reset` (`Timer running` without a Label); none for Auto_Start and none for ticks. At zero one assertive announcement `Pomodoro finished` (`Timer finished` without a Label), once ([[14 Accessibility Basics]]: assertive is for what the user must act on, and a finished timer is one). Several Timers finishing together announce once each, in layout order.
- Keys: as Behavior; focus never leaves the root except by Tab or into the menu and back.
- Contrast: the time and the Label at least 4.5 to 1, the glyph and the bar fill at least 3 to 1, on the Bar surface, in Light, Dark and High_Contrast ([[Color Roles]]); the paused look keeps 4.5 to 1.
- Targets: at least 24 by 24 dp (WCAG 2.2 SC 2.5.8).

## Dark and light

Roles only; no literal color. The finish look keeps `primary` against the Bar surface at the ratios above in Light, Dark and High_Contrast ([[Theme Following the System]]).

## Defaults

| Setting | Default |
|---|---|
| `Label` | empty |
| `Duration` | 300 seconds |
| `Notify` | true |
| `Auto_Start` | false |
| Click, middle click, secondary click | toggle, reset, open the menu |
| Duration choices in the menu | 1, 5, 10, 25 minutes |
| Tooltip and name | as in Tooltip and Accessibility |

## Acceptance criteria

- [ ] AC-STW-1 (token test, format): the Stopwatch text for 0, 59, 60, 3599, 3600 and 36000 seconds is `00:00`, `00:59`, `01:00`, `59:59`, `1:00:00` and `10:00:00`; a Timer of 300 s shows `05:00` while IDLE, `04:59` one second after start (rounded up) and `00:00` only at FINISHED. Pass: strings equal.
- [ ] AC-STW-2 (AT tree assertion, role and name): each instance has role `button`, the name `Timer, Pomodoro` (kind, Label) that does not change while the time changes, and a description such as `24:51 remaining, running`; with an empty Label the name is `Timer` or `Stopwatch`; the glyph and the bar are hidden. Pass: property equality across 5 ticks.
- [ ] AC-STW-3 (scripted input, pointer): a click, a middle click and a secondary click call `toggle`, `reset` and open the menu, once each; a click on a FINISHED Timer resets and starts it; the Stopwatch gets no finish state. Pass: state and call counts.
- [ ] AC-STW-4 (scripted input, keyboard): the item is one Tab stop; Enter and Space toggle; Delete resets and does nothing in IDLE; Menu and Shift+F10 open the menu; Escape resets nothing, first closes a visible tooltip and then the menu. Pass: states and focus owner after each key.
- [ ] AC-STW-5 (AT tree assertion, states): in RUNNING, PAUSED and FINISHED the glyph, the text role and the description differ: kind glyph, pause glyph and bell; description `running`, `paused`, `finished`; no state differs by color alone (the grayscale render distinguishes all three). Pass: glyph names and description equal; pixel difference above zero in grayscale.
- [ ] AC-STW-6 (pixel check, finish): FINISHED shows text and bell in `primary` and the bar full length in `primary`; two frames 500 ms apart are pixel-identical (no flashing); it stays until `reset` or `toggle`, also 10 minutes later. Pass: pixel equality and state.
- [ ] AC-STW-7 (geometry check, progress bar): the Timer bar is 2 dp high at every density, its fill width equals progress times the content width within 1 px (0.25 gives a quarter), the fill changes only on the second tick and in no intermediate frame, and the Stopwatch has no bar. Pass: widths and frame count.
- [ ] AC-STW-8 (scripted input, announcements): with a fake clock, 60 ticks while RUNNING queue no announcement; a user toggle queues one polite `Pomodoro running`; at zero exactly one assertive `Pomodoro finished` is queued, once; with no Label the text is `Timer finished`; two Timers finishing on one tick queue two, in layout order. Pass: queue contents.
- [ ] AC-STW-9 (scripted input, notification boundary): with `Notify` true and a fake server one `Notify` call with the summary `Pomodoro finished` is made; with `Notify` false none; with no server the module logs once and still shows FINISHED and announces; the module draws no toast. Pass: call count, log count, state.
- [ ] AC-STW-10 (geometry check): the item is 32, 24 and 24 dp high at default, compact and dense, never below 24 by 24 dp; the time is 14/20, 14/20 and 13/18; the glyph is 18, 18 and 16 dp. Pass: bounds and font metrics equal.
- [ ] AC-STW-11 (geometry check, width stability): across 00:00 to 59:59 the item width is constant within 1 dp, and the item grows once at 1:00:00; the neighbors in the Bar move by 0 dp across 100 consecutive ticks. Pass: bounds.
- [ ] AC-STW-12 (geometry check, Label): with a Label the order is glyph, Label, time; a 40 character Label ends in an ellipsis within 96, 80 and 64 dp at the three densities and the time is never clipped; the tooltip and the name carry the full Label. Pass: bounds and text.
- [ ] AC-STW-13 (scripted input, menu): the menu lists Start or Pause by state, Reset (disabled in IDLE) and, for the Timer only, Set duration with 1, 5, 10 and 25 minutes, disabled while RUNNING; a pick calls `set_duration` with 60, 300, 600 or 1500 once, returns the Timer to IDLE and closes the menu with focus on the item; there is no Custom entry. Pass: entries, call and focus owner.
- [ ] AC-STW-14 (scripted input, tooltip): hover for 500 ms shows one tooltip with the state sentence and the hint for that state; keyboard focus shows it at once; its text changes with the tick and queues no announcement; none shows while the menu is open. Pass: tooltip count and text.
- [ ] AC-STW-15 (scripted input, independence): three instances with different Labels and states keep their own time, state, tooltip and menu; a reset of one leaves the others unchanged; a hot reload keeps every running time. Pass: values equal before and after.
- [ ] AC-STW-16 (contrast script): the time and the Label against the Bar surface are at least 4.5 to 1, including the paused look, and the glyph and the bar fill at least 3 to 1, in Light, Dark and High_Contrast. Pass: ratios at or above the limit.
- [ ] AC-STW-17 (static check): the module has no literal color, no `error` or `accent` role in text, no animation or easing on the fill or the finish look, and no `Visible` or `Enabled` condition on the root. Pass: reviewer finds none.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-shell | `tess-shell:src/tess_shell/shipped/Stopwatch/Stopwatch_Module.tdl`, `Timer/Timer_Module.tdl`, `Stopwatch_Module.py`, `Timer_Module.py`, `tess-shell:src/tess_shell/modules/countdown.py` (read at `origin/main`, PR 279, nothing run) | partly meets. Meets by reading: formats (AC-STW-1), counting from a start time, `toggle`, `reset`, `set_duration`, tick only while running, one assertive announcement `{Label or Timer} finished` at zero (AC-STW-8 for that part), one `Notify` call as a client with the summary `{Label} finished` (AC-STW-9), a tooltip on a box around the button. Differs: the view is a plain `Button` showing the text with the name `Label time` that changes every second (fails AC-STW-2); no glyph, no progress bar, no finish look (fails AC-STW-5, -6, -7); no middle click, Delete or menu mapping, only `On_Click: toggle` (fails AC-STW-3, -4, -13); tooltip has no hint sentence (AC-STW-14); no user-change announcements (AC-STW-8); no reserved width (AC-STW-11); the tooltip text is 14 sp with a literal style as in other modules |
| shell vault (`Tesserae Shell`) | `Tesserae Shell/40 Specifications/Modules/Stopwatch and Timer Modules.md` (draft, read at `origin/main`) | exists and owns the keys, states and values; it says Escape resets while focused, which conflicts with the Escape order of [[11 Interaction]]; this note uses Delete (open point) |
| tess-ui | none | not applicable: a Bar module |
| tre | none | not applicable: no timer primitive; `timer` role absent from the 24 names ([[UXREQ-004 Accessibility roles]]) |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| A Bar item with a 2 dp progress rule instead of a 4 dp linear indicator | the item is 24 dp high at compact and dense; the rule is decorative, the numbers carry the information | none, proposed ADR: Timer progress bar thickness |
| Item heights 32, 24, 24 and text of the Bar | shell Bar items keep the compact size | [[ADR-0024 Shell tray and task item sizes]] |

## Sources

- The shell vault page `Tesserae Shell/40 Specifications/Modules/Stopwatch and Timer Modules.md` (keys, states, values, finish steps), read at `origin/main`.
- Code: `tess-shell:src/tess_shell/modules/countdown.py` (`clock_text`, `derive`, `finish`, `notify`), `tess-shell:docs/guide/modules.md` (Stopwatch, Timer).
- [[Clock Module]], [[Battery Module]], [[Power Menu Module]], [[Tray Item]], [[Progress Indicator]], [[Tooltip]], [[Menu]], [[11 Interaction]] (Escape rule order), [[14 Accessibility Basics]].
- WCAG 2.2 SC 1.4.1 Use of Color, 2.3.1 Three Flashes, 2.5.8 Target Size (Minimum), 4.1.3 Status Messages: https://www.w3.org/TR/WCAG22/
- WAI-ARIA 1.2 `timer` role (not interactive): https://www.w3.org/TR/wai-aria-1.2/#timer
- freedesktop Desktop Notifications specification, method `Notify`: https://specifications.freedesktop.org/notification-spec/latest/
