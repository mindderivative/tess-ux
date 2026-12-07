---
title: Screenshot Module
type: component
status: draft
owner: phil
created: 2026-12-07
updated: 2026-12-07
tags: [component, module, bar, screenshot, split-button, menu]
related: ["[[Bar]]", "[[Split Button]]", "[[Icon Button]]", "[[Menu]]", "[[Menu Item]]", "[[Popup]]", "[[Snackbar]]", "[[Notifications]]", "[[Tray Module]]", "[[Tray Item]]", "[[Run Button]]", "[[Power Menu Module]]", "[[Notification Mirror Module]]", "[[Volume OSD]]", "[[Tooltip]]", "[[Keyboard Navigation]]", "[[State Layers]]", "[[Focus Ring]]", "[[Iconography]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[14 Accessibility Basics]]"]
depends_on: ["[[Bar]]", "[[Split Button]]", "[[Menu]]", "[[ADR-0029 Desktop density and type scale]]", "[[ADR-0024 Shell tray and task item sizes]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0027 Shell popup and tooltip fade]]"]
---

# Screenshot Module

> [!info] Summary
> The Screenshot Module is a split-style button of the shell [[Bar]]: the icon takes the default capture, the chevron (or a right-click, or the Menu key) opens a [[Menu]] with Full screen, Active window, Rectangular region and a Delay submenu of radio items (when the portal does not say which targets it can capture, one entry `Capture...` replaces the three); a countdown replaces the icon while a delay runs; the image goes to a file in the Screenshots folder of the Pictures folder (and to the clipboard as `image/png` once the engine can write an image), and an in-Bar message names the file for 4 s. No Material Design 3 counterpart (Tesserae shell module; nearest pattern: the Expressive [[Split Button]] in the Bar's [[Icon Button]] size). The shell vault note of the module design owns the TDL keys; this note owns the UX behavior and the acceptance criteria. Status in code: see the section near the end.

## Purpose

Give the Bar one place to capture the screen with the usual one press, and the three common variants one step away, without opening an application. The module is a thin front for the desktop's screenshot portal: the portal owns the permission and the selection user interface; the module owns the button, the delay, the copy, the file and the message.

## When to use and not

- Use when: a Bar needs a screen capture for a person at the machine.
- Do not use when: the image must be annotated or edited (a separate application); the capture must go to a network (the module never uploads); a one-off command is wanted ([[Run Button]]); the choice is among unrelated actions ([[Menu]] on an [[Icon Button]], as the [[Power Menu Module]]).
- The message is not a [[Snackbar]] and not a notification: see Behavior, "In-Bar message".

## Anatomy

1. Group: the module root, role `group` named `Screenshot`; holds the parts below in one row.
2. Message (only while shown): in a horizontal Bar a pill of text before the buttons, in a vertical Bar a flyout next to the main button; see Behavior.
3. Main button: icon-only, glyph from `Icon` (default `mdi:monitor-screenshot`); takes the default capture. While a delay runs a digit (the seconds left) replaces the glyph.
4. Gap of 2 dp, then the trailing menu button: a chevron that points to the side where the menu opens and turns over while it is open ([[Split Button]]).
5. Menu: a [[Menu]] popup opened by the trailing button, entries below.

| Entry | Icon | Mnemonic | Action |
|---|---|---|---|
| Full screen | `mdi:monitor` | F | capture the whole screen |
| Active window | `mdi:window-maximize` | W | capture the window that is active when the capture starts |
| Rectangular region | `mdi:crop-free` | R | capture an area the user selects |
| Capture... (only when the targets are unknown; replaces the three entries above) | `mdi:monitor-screenshot` | C | one call with the portal's own dialog choosing what to capture |
| divider | | | |
| Delay (submenu, trailing text shows the choice) | `mdi:timer-outline` | D | opens the radio submenu |

Submenu entries: None (mnemonic N), 3 seconds (3), 5 seconds (5), 10 seconds (1). Exactly one is checked; a checked entry shows `mdi:check` in the leading slot and the selected fill of [[Menu]], so the choice is not color only. The labels use the full word `seconds` so the name equals the visible text. Every mnemonic is a character of its label, underlined there, unique in its menu.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Region (default) | `Mode` `REGION` | the main button selects an area |
| Full screen | `Mode` `FULL` | one press captures the screen |
| Window | `Mode` `WINDOW` | one press captures the active window |
| Targets unknown | the portal is below interface version 3, or `AvailableTargets` is 0 or absent | `Mode` has no effect; the main button and `Capture` make the interactive call; the menu holds `Capture...` and the Delay submenu only |

Keys (TDL style; proposed for the shell vault, which owns them; list values are comma separated strings because module params have no list type):
- `Mode`: `FULL`, `WINDOW` or `REGION`; default `REGION`. The default is a setting, not a state: it is what the main button, the action `Capture` and `Capture_Key` do. A menu entry applies to that one capture only; no pick in the menu changes `Mode` or is saved as a new default (owner decision, 2026-12-07).
- `Delay`: seconds, 0 to 60, default 0. The start value of the delay of this run of the shell; the Delay submenu changes it for this run only and nothing is written to disk. A value that is not 0, 3, 5 or 10 shows as one more checked entry in the submenu (for example `7 seconds`) so the state is never hidden.
- `Copy_To_Clipboard`: BOOL, default true. Copying an image needs the engine to write `image/png` and it writes text only today, so until then the key is ignored: one warning is logged at the first capture of a run, nothing is offered on the clipboard and the result message names only the saved file. `Save`: BOOL, default true. While the clipboard is ignored, `Save` false is refused like both false: `Save` is used and one warning is logged, since nothing would be kept.
- `Folder`: path; default empty, meaning the `Screenshots` folder in the user's Pictures folder (the user-dirs setting, else `Pictures`) #needs-verification-as-design-choice. The module creates the folder when it is missing.
- `Icon`: icon name, default `mdi:monitor-screenshot`.
- `Capture_Key`: text, a key chord in the shell's `Shortcuts` syntax; default empty, which means unbound (the Print key belongs to the desktop, so no chord is bound anywhere by default). A chord that is set runs the action `Capture`; the shell registers it with the desktop's shortcut service and does not request a chord that is not free, it logs one warning instead (`tess-shell:src/tess_shell/services/shortcuts.py`) #needs-verification.

`Style`, `Name`, `Tooltip` and `Class` are block keys and never param names ([[Run Button]]). Actions offered to the shell's shortcut map, none bound by default (only `Capture_Key` binds `Capture`): `Capture`, `Capture_Full`, `Capture_Window`, `Capture_Region`, `Cancel`. They run what the menu entries run, so every pointer action is reachable by keyboard ([[Keyboard Navigation]], [[Bar]] rule on keyboard reach). The main button is the click action.

## States

| State | Visual change | Token values |
|---|---|---|
| Rest | glyph and chevron `on_surface` | [[Icon Button]] standard variant |
| Hover, pressed | state layer in the glyph color on that part only, 8 and 10 percent | [[State Layers]] |
| Focus (keyboard) | state layer 10 percent plus focus ring on the focused part | [[Focus Ring]] |
| Menu open | chevron turned over, trailing button keeps its pressed look, corners full on all four | [[Split Button]] |
| Counting | the digit replaces the glyph; main container `secondary_container`, digit `on_secondary_container`; name `Cancel screenshot` | [[Color Roles]] |
| Waiting for the portal | glyph back, container `secondary_container` held; name `Cancel screenshot`; the portal's own dialog or selection shows | [[Color Roles]] |
| Message shown | horizontal Bar: the pill before the buttons; vertical Bar: the flyout beside the main button (Behavior) | [[Snackbar]] roles |
| Capture entries disabled | during Counting and Waiting the three capture entries are disabled (one capture at a time); Delay stays available | [[Menu]] |
| Target unsupported | an entry whose target the portal does not list is disabled, description `Not supported by this desktop` | [[Menu]] |
| Service absent | the module and both buttons stay and stay focusable; the main button exposes `disabled`; description `Screenshot service not available` | [[Menu]] |

The module is never hidden. The glyph is the value of `Icon` in every state except Counting; nothing else changes it.

## Tokens used

[[Color Roles]]: glyphs `on_surface`; counting fill `secondary_container` with `on_secondary_container`; menu container `surface_container`; message container `inverse_surface` with `inverse_on_surface` text and glyph. Type: label role of the density for the digit, body role for the message and entries ([[Typography]], [[ADR-0029 Desktop density and type scale]]). Shape `shape.full` outer and `shape.extra_small` inner corners, `shape.extra_small` for message and menu ([[Shape]]); elevation `elevation.level2` for the menu, `elevation.level0` elsewhere ([[Elevation]]); motion per [[Motion]] and [[ADR-0027 Shell popup and tooltip fade]].

## Sizing and density

| Level | Main button | Glyph | Trailing button (w by h) | Chevron | Gap | Message height |
|---|---|---|---|---|---|---|
| default | 32 by 32 | 20 | 24 by 32 | 16 | 2 | 32 |
| compact | 24 by 24 | 18 | 24 by 24 | 16 | 2 | 24 |
| dense | 24 by 24 | 18 | 24 by 24 | 16 | 2 | 24 |

The main button follows the Bar item sizes of [[Tray Item]] ([[ADR-0024 Shell tray and task item sizes]]); the trailing width is the 24 dp pointer minimum ([[Spacing and Density]], WCAG 2.2 SC 2.5.8) #needs-verification-as-design-choice. The two hit areas do not overlap; the 2 dp gap belongs to neither. Popups follow the density of the Bar ([[ADR-0029 Desktop density and type scale]]): menu entries 40, 32 and 28 dp high, popup at least 112 dp wide ([[Menu]]). The digit is at most two characters and sits inside the glyph slot, so the button does not change size while counting.

## Dimensions and defaults

Sizes proposed here are design choices #needs-verification-as-design-choice; the menu rows are the [[Menu]] values.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| main button | height | - | 32 | 24 | 24 | [[ADR-0024 Shell tray and task item sizes]], [[Tray Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| main button | min width | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], WCAG 2.2 SC 2.5.8 | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width); tre: n/a: element absent in tre |
| main button | padding | `space.*` | 6 6 6 6 | 3 3 3 3 | 3 3 3 3 | container minus glyph, halved, as [[Tray Item]]; design choice, proposed ADR: screenshot module sizes | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding); tre: n/a: element absent in tre |
| main button | margin | - | N/A: the Bar places its modules and sets the outer space | N/A: as in Default | N/A: as in Default | [[Bar]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Margin); tre: n/a: element absent in tre |
| main button | gap | `space.3` | 8 | 8 | 8 | [[Spacing and Density]] (the message pill to the main button) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| main and trailing button | gap | `space.1` | 2 | 2 | 2 | [[Split Button]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| main, trailing button | border width | - | 0 | 0 | 0 | [[Icon Button]] (standard variant draws no border) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Width); tre: n/a: element absent in tre |
| main, trailing button | border color | - | N/A: the standard variant draws no border | N/A: as in Default | N/A: as in Default | [[Icon Button]] Variants | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Color); tre: n/a: element absent in tre |
| outer corners | corner radius | `shape.full` | 16 | 12 | 12 | [[Shape]] (half the height), [[Split Button]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius); tre: n/a: element absent in tre |
| inner corners | corner radius | `shape.extra_small` | 4 | 4 | 4 | [[Shape]], [[Split Button]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius); tre: n/a: element absent in tre |
| main button | icon size | - | 20 | 18 | 18 | [[Iconography]], [[ADR-0024 Shell tray and task item sizes]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height of the SVG block); tre: n/a: element absent in tre |
| main button digit | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (dense is `title_dense`) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| trailing button | height | - | 32 | 24 | 24 | [[ADR-0024 Shell tray and task item sizes]], [[Split Button]] (same height as the main button) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| trailing button | padding | `space.*` | 8 4 8 4 | 4 4 4 4 | 4 4 4 4 | [[Tray Item]], container minus chevron, halved; design choice, proposed ADR: screenshot module sizes | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding); tre: n/a: element absent in tre |
| trailing button | icon size | - | 16 | 16 | 16 | [[Iconography]], [[Split Button]] (chevron) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height of the SVG block); tre: n/a: element absent in tre |
| main, trailing button | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation percentage); tre: n/a: element absent in tre |
| message | height | - | 32 | 24 | 24 | design choice, proposed ADR: in-Bar message; equals the button height, [[ADR-0024 Shell tray and task item sizes]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| message | padding | `space.4`, `space.3` | 0 12 0 12 | 0 8 0 8 | 0 8 0 8 | [[Spacing and Density]], design choice, proposed ADR: in-Bar message | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding); tre: n/a: element absent in tre |
| message | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] (failure glyph to text) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| message | corner radius | `shape.extra_small` | 4 | 4 | 4 | [[Shape]], [[Snackbar]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius); tre: n/a: element absent in tre |
| message | font | `body_medium` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]] (dense is `body_dense`), [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| message | icon size | - | 18 | 18 | 16 | [[Iconography]] (`mdi:alert-circle`, failures only) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height of the SVG block); tre: n/a: element absent in tre |
| message | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] (in the Bar, not a layer; [[Snackbar]] uses level 3) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation percentage); tre: n/a: element absent in tre |
| message flyout | elevation | `elevation.level2` | 2 | 2 | 2 | [[Elevation]], [[Popup]] (vertical Bar only: a short-lived popup, as the menu); design choice, proposed ADR: in-Bar message | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation in the Popup Style); tre: n/a: element absent in tre |
| menu | min width | - | 112 | 112 | 112 | [[Menu]] (Material Web `_menu.scss`) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width in the Popup Style); tre: n/a: element absent in tre |
| menu | elevation | `elevation.level2` | 2 | 2 | 2 | [[Elevation]], [[Menu]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation in the Popup Style); tre: n/a: element absent in tre |
| entry | height | `density.menu_item_height` | 40 | 32 | 28 | [[Spacing and Density]], [[Menu Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| entry | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (dense is `title_dense`) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |

## Layout and overflow

- One row in the Bar slot of a horizontal Bar: message (when shown), main button, trailing button, vertically centered. The module is 58 dp wide at default and 50 dp at compact and dense without the message; the message adds its width plus 8 dp while it shows, so the neighbors shift once at show and once at hide #needs-verification-as-design-choice. A Bar slot too narrow clips the message first (end ellipsis); the buttons never shrink below 24 by 24 dp.
- The message is one line, at most 480 dp wide, with an end ellipsis; the full text is its accessible text. In a vertical Bar there is no room for the pill: the message shows as a flyout (Behavior), the module column never grows and the neighbors never shift.
- The menu is one column, 112 to 280 dp, placed against the module on the side away from the Bar's screen edge and slid to stay in the output ([[Popup]]); the Delay submenu opens to its end side and flips when there is no room ([[Menu]]). The chevron points down for a top Bar and up for a bottom Bar.

## Behavior

- Pointer: a press on the main button takes the default capture; a press on the trailing button toggles the menu; a right-click on either part opens the menu and captures nothing. A press outside closes the menu and is consumed ([[Popup]]). Choosing a capture entry closes the whole menu first and then starts that capture with the current delay; choosing a Delay entry sets the delay, checks it and closes the menu without a capture. Hover opens nothing.
- Keyboard: the Bar takes no keyboard by default ([[Bar]]); with it (`ON_DEMAND` after a click, or Shortcut Mode) the main button and the trailing button are two Tab stops ([[Split Button]]). Enter and Space on the main button capture; on the trailing button they open the menu; Down opens it with the first enabled entry highlighted, Up with the last; Menu key and Shift+F10 on either part open it ([[Keyboard Navigation]]). In the menu: Up, Down, Home, End, Enter, Space, Right (open Delay), Left and Escape as in [[Menu]]; the letters F, W, R and D run or open their entry (C and D when the targets are unknown), and in the submenu N, 3, 5 and 1; mnemonics replace typeahead here. Escape closes the menu and focus returns to the trailing button. Without the keyboard the actions in Keys reach every command.
- Capture (the one mechanism): the module reads `version` and `AvailableTargets` of `org.freedesktop.portal.Screenshot` once when the module starts (again if the portal reappears on the bus) and calls `Screenshot`, waiting for the Request's `Response`. The portal shows its own permission dialog and, for an area, its own selection user interface; the module draws neither. Targets listed (interface version 3 or later with a non-zero `AvailableTargets`): the call carries the target of the mode (`FULL` is Screen 1, `WINDOW` is Active Window 8, `REGION` is Area 4) and `interactive` false, and an entry whose bit is not listed is disabled with a reason. Targets unknown (version below 3, which has no `target` option, or `AvailableTargets` 0 or absent): the module does not know which targets the portal can capture, so it makes ONE call with `interactive` true and no target and the portal's own dialog picks what to capture; `Mode` has no effect, the menu shows the one entry `Capture...` (plus Delay) and the Full screen, Active window and Rectangular region entries are not shown, not disabled. The parent window is unknown to a layer surface, so the module passes an empty identifier #needs-verification. The portal is the only mechanism: no command line fallback exists in version 1 and the module starts no other program; without the portal it reports `Screenshot service not available`.
- Delay: with a delay above 0 the menu is closed first, then the counting state shows the seconds left, once per second, and the portal is called when it reaches 0, not before. The delay runs before the portal call, so a region is selected after the wait; the portal has no delay of its own. Full screen includes the Bar.
- Cancel: a press or Enter or Space on the main button while Counting or Waiting cancels, and so does Escape when the Bar holds the keyboard or the action `Cancel` runs. Counting ends with no portal call; Waiting calls `Close` on the Request, which emits no `Response`; if the portal's own selection user interface has the keyboard, its Escape ends the Request with response 1 (canceled). A canceled capture shows no message and queues one polite announcement `Screenshot canceled`.
- Result: on response 0 the module reads the file named by the returned `uri` once and writes a copy to `Folder` as `Screenshot_YYYYMMDD_HHMMSS.png` (local time when the response arrives; the pattern matches the files already in the owner's Screenshots folder, 2026-12-07 listing); an existing name is never overwritten, the module appends `-1`, `-2`. `Copy_To_Clipboard` is ignored for now (see Keys): no clipboard offer is made; once the engine can write an image the module offers the PNG bytes as `image/png`, holds them only while it owns the clipboard, and the messages gain their copied forms #needs-verification. The module never changes or deletes the portal's own file, and whether the portal backend leaves one is #needs-verification.
- Result message, horizontal Bar (the in-Bar form): on success `Screenshot saved as {name}`, shown for 4 s (once the clipboard is supported: `Screenshot copied and saved as {name}`). It is not a [[Snackbar]]: it is part of the Bar row, not an in-window layer; it has no action, no close control, no queue (a new message replaces it), no focus chord and no elevation; it takes no focus and no input; the timer stops while the pointer is over it. It is also not a [[Notifications|notification]] and not modal. The file is the record; the message is not the only copy of the outcome ([[Notifications]] rule 9).
- Result message, vertical Bar (the flyout): the same text, glyph, 4 s or 10 s and timer rule, shown in one short-lived [[Popup]] beside the main button on the side away from the Bar's screen edge with the Popup gap, tooltip-style: container `inverse_surface`, text `inverse_on_surface`, padding and font of the message, shell fade ([[ADR-0027 Shell popup and tooltip fade]]). It is non-modal, has no scrim, no keyboard, no focus, no action and no close control, and is replaced at once by a newer message or by the start of a new capture. It is not the button's tooltip and not a [[Snackbar]]; the module column keeps its size.
- Failures show the same message (pill or flyout) with `mdi:alert-circle` before the text (shape, not color) for 10 s #needs-verification-as-design-choice, and never a modal: response 2 `No permission to capture the screen` (the portal documents 2 only as "ended in some other way", so this reading is #needs-verification); no portal on the bus `Screenshot service not available`; an unreadable result `Could not read the screenshot`; `Folder` not writable `Could not save: folder is not writable`. Each logs one warning with the mode and the reason, never image data, file contents or window titles.
- Touch: a tap on each part; the parts are at least 24 dp, 48 dp in a touch context ([[Spacing and Density]]).

## Tooltip and overlay behavior

The main button has the tooltip equal to its name (`Take screenshot (region)`; while Counting or Waiting `Cancel screenshot`); the trailing button has `Screenshot options`; the group, the message and the menu entries have none ([[ADR-0004 Tooltip rule]]: 500 ms hover delay, at once on keyboard focus, dismissed on press). No tooltip shows while the menu is open. The menu is a non-modal [[Popup]] with a keyboard grab, closed by outside press, Escape or a pick, and it is gone before the portal is called, so it is not in the image. The portal's dialogs are the desktop's and not layers of the shell.

## Motion

Chevron turn 180 degrees over 100 ms with the corner change ([[Split Button]]); popup fade 200 ms, no slide ([[ADR-0027 Shell popup and tooltip fade]]); message fade in 150 ms and out 75 ms ([[Snackbar]]); the digit changes in one frame. Reduced motion: all instant; the countdown still runs.

## Accessibility

- Group `Screenshot`. Main button: role `button`, name `Take screenshot (region)`, `(full screen)` or `(active window)` by `Mode` when the targets are listed, `Take screenshot` when they are unknown; name `Cancel screenshot` while Counting or Waiting; description `Delay: None` or `Delay: 5 seconds`. Trailing button: role `button`, name `Screenshot options`, `expanded` false or true, a popup flag of kind menu (`haspopup` is a request if the engine lacks it, [[UXREQ-011 Menubar role]]). Glyphs and the digit are hidden from assistive technology.
- Menu: role `menu` named `Screenshot options`; entries `menuitem` (Full screen, Active window and Rectangular region, or the single `Capture...` when the targets are unknown); the Delay entry `expanded`; the radio entries are `menuitem` with `checked` today, `menuitemradio` is a request to tre ([[UXREQ-004 Accessibility roles]]); the mnemonic is the entry's access key.
- Announcements, all polite, each once, through one announcement call and not a live node that changes each second: at the start of a delay `Screenshot in 5 seconds` (the chosen delay), at 3 seconds left `3 seconds` (a delay of 3 or less announces the start only), on cancel `Screenshot canceled`, on success the message text, on failure its text. The count is the same for the pill and the flyout: one. No announcement per second and none when the message hides. The visible digit, pill and flyout are hidden from assistive technology so nothing is heard twice ([[Volume OSD]] rule).
- Keys: as Behavior; Escape never traps focus (WCAG 2.2 SC 2.1.2); focus returns to the trailing button after the menu and stays on the button during Counting.
- Contrast: glyphs and digit at least 3 to 1 and text at least 4.5 to 1 on the Bar surface, on `secondary_container`, on `inverse_surface` and on `surface_container`; no cue is color alone: the digit, the check, the name change and the failure glyph carry it ([[Color Roles]]). Targets at least 24 by 24 dp.

## Dark and light

All colors are roles and follow the scheme ([[Theme Following the System]]); the module sets no literal color. The contrast criteria hold in Light, Dark and High_Contrast.

## Defaults

| Setting | Default |
|---|---|
| `Mode` | `REGION` |
| `Delay` | 0 |
| `Copy_To_Clipboard`, `Save` | true (ignored until the engine writes `image/png`), true |
| Targets | read from the portal; unknown means one `Capture...` entry and an interactive call |
| `Folder` | the `Screenshots` folder of the Pictures folder |
| `Icon`, `Capture_Key` | `mdi:monitor-screenshot`, empty (unbound) |
| Message time | 4 s (10 s for a failure) |
| Privacy | no network, no history, nothing persisted, no file deleted |

## Acceptance criteria

- [ ] AC-SHT-1 (AT tree assertion, roles and names): the group has role `group` and name `Screenshot`; with the targets listed and `Mode` `REGION`, `FULL` and `WINDOW` the main button is a `button` named `Take screenshot (region)`, `Take screenshot (full screen)` and `Take screenshot (active window)`, and named `Take screenshot` when the targets are unknown, with description `Delay: None`; the trailing button is a `button` named `Screenshot options` with `expanded` false and then true while the menu is open; glyph children are hidden. Pass: property equality in each case.
- [ ] AC-SHT-2 (geometry check, density): at default, compact and dense the main button is 32, 24 and 24 dp square with a 20, 18 and 18 dp glyph, the trailing button 24 dp wide and 32, 24 and 24 dp high with a 16 dp chevron, the gap 2 dp, no hit areas overlap and none is smaller than 24 by 24 dp. Pass: bounds equal.
- [ ] AC-SHT-3 (token test, corners and states): outer corners `shape.full` (half the height) and inner corners 4 dp at rest; with the menu open the trailing corners are full on all four and the chevron is turned 180 degrees; hover, focus and pressed layers are 8, 10 and 10 percent on the touched part only. Pass: values equal.
- [ ] AC-SHT-4 (scripted input, portal call): with a fake portal of interface version 3 listing all targets, a press on the main button makes exactly one `Screenshot` call with `target` 4, 1 and 8 for `Mode` `REGION`, `FULL` and `WINDOW`, `interactive` false and no other option than the handle token; the unknown-targets case is AC-SHT-24. Pass: call count and arguments equal.
- [ ] AC-SHT-5 (AT tree assertion, menu): with the targets listed the menu has role `menu`; its entries in order are Full screen, Active window, Rectangular region, a separator, Delay (with `expanded`); the submenu holds None, 3 seconds, 5 seconds, 10 seconds with exactly one checked; a `Delay` of 7 adds a checked `7 seconds` entry. Pass: ordered names and states equal.
- [ ] AC-SHT-6 (scripted input, menu actions): with the targets listed, Full screen, Active window and Rectangular region each start one capture with their own target whatever `Mode` is; after each, `Mode` is unchanged, no setting is written, and the next press of the main button uses the `Mode` key's target again; a Delay entry sets the delay, moves the check, closes the menu and starts nothing; the delay is not written to disk and a restarted shell starts with the `Delay` key. Pass: call count, target of the next main press, check position and file count equal.
- [ ] AC-SHT-7 (scripted input, keyboard): with the Bar holding the keyboard, Tab visits the main and then the trailing button; Enter and Space capture on the main button and open the menu on the trailing one; Down opens it on the first enabled entry and Up on the last; Menu key, Shift+F10 and a right-click open it on either part without a capture; Escape closes it and focus is the trailing button. Pass: focus owner, highlighted entry and call count after each key.
- [ ] AC-SHT-8 (scripted input, mnemonics): with the menu open and the targets listed F, W and R start their captures and D opens the submenu (with the targets unknown C starts the capture and D opens the submenu); in the submenu N, 3, 5 and 1 pick None, 3 seconds, 5 seconds and 10 seconds; each letter is a character of its label, underlined and unique in its menu; a disabled entry's letter does nothing. Pass: calls and checked entry after each letter.
- [ ] AC-SHT-9 (scripted input, countdown): with a fake clock and a delay of 5, no portal call is made before 5.0 s and one at 5.0 s; the digit shows 5, 4, 3, 2, 1 once per second inside the glyph slot, the button size does not change, the name is `Cancel screenshot`, the capture entry or entries are disabled and the glyph returns after the call. Pass: call time, digit sequence, bounds and states equal.
- [ ] AC-SHT-10 (AT tree assertion, announcements): a delay of 5 queues exactly two polite announcements, `Screenshot in 5 seconds` at the start and `3 seconds` at 3 s left; a delay of 3 queues only the first; none is queued per second; the digit node is hidden from assistive technology. Pass: announcement count, text and politeness equal.
- [ ] AC-SHT-11 (scripted input, cancel): during Counting, a press, Enter, Space and Escape (Bar holding the keyboard) each end it with no portal call, no message, one polite `Screenshot canceled` and the rest state; during Waiting each calls `Close` on the Request once; a `Response` of 1 shows no message and queues the same single announcement. Pass: call counts, layer count and announcements equal.
- [ ] AC-SHT-12 (scripted input, result and clipboard): with a fake portal returning a PNG file, one file `Screenshot_YYYYMMDD_HHMMSS.png` (name from the fake clock) is written to `Folder` with the same bytes and the message reads `Screenshot saved as {name}`; with the default `Copy_To_Clipboard` true no clipboard offer of any kind is made, the message does not mention the clipboard, and exactly one warning about the ignored key is logged at the first capture of the run and none at the second; `Save` false, alone or with `Copy_To_Clipboard` false, is refused: `Save` is used and one warning is logged; a second capture in the same second gets `-1` and the first file is unchanged; the portal's file is not touched. Pass: file list, bytes, clipboard offer count 0, warning count and text equal.
- [ ] AC-SHT-13 (scripted input, message, horizontal Bar): the pill appears before the buttons in the Bar row, creates no layer and no scrim, takes no focus, has no action or close control, disappears after 4 s (10 s for a failure), stays while the pointer is over it, and is replaced at once by a newer message; the neighbors shift when it shows and return when it hides. Pass: layer count 0, focus owner, times and bounds equal.
- [ ] AC-SHT-14 (scripted input, failures): a fake `Response` 2 shows `No permission to capture the screen`; a missing portal shows `Screenshot service not available`; an unreadable `uri` shows `Could not read the screenshot`; a read-only `Folder` shows `Could not save: folder is not writable`; each has the failure glyph, queues one polite announcement, logs one warning with no image data and opens no modal. Pass: text, counts and layers equal.
- [ ] AC-SHT-15 (scripted input, availability): with the targets listed, an `AvailableTargets` without bit 8 disables Active window with description `Not supported by this desktop`; with no portal on the bus the group and both buttons are present and focusable, the main button exposes `disabled` with description `Screenshot service not available`, and Delay can still be set. Pass: states and descriptions equal.
- [ ] AC-SHT-16 (scripted input, menu before capture): at every portal call the menu layer count is 0, including a call with no delay; Full screen from the menu never has the menu in the call. Pass: layer count at call time 0.
- [ ] AC-SHT-17 (static check, privacy): the module code has no network call, no history or list of past captures, no write outside `Folder`, no deletion, no persisted setting, no start of another program and no command line fallback (with the portal missing it starts nothing), and logs hold the mode, the outcome and counts only. Pass: reviewer finds none.
- [ ] AC-SHT-18 (scripted input, folder): with a fake user-dirs setting of a Pictures folder and `Folder` empty the file goes to its `Screenshots` subfolder, created when missing; with no setting `Pictures` is used; a `Folder` value overrides both. Pass: file path equals.
- [ ] AC-SHT-19 (scripted input, tooltip): hover for 500 ms over the main button shows `Take screenshot (region)` and over the trailing button `Screenshot options`; focus by Tab shows it at once; none shows while the menu is open; the group, message and entries have no tooltip. Pass: tooltip count and text.
- [ ] AC-SHT-20 (contrast script, and review of cues): glyph and digit at least 3 to 1 and text at least 4.5 to 1 on the Bar surface, `secondary_container`, `inverse_surface` and `surface_container` in Light, Dark and High_Contrast; the Counting, checked and failure states each differ from rest by a shape or text change as well. Pass: ratios at or above the limit and a reviewer finds no color-only cue.
- [ ] AC-SHT-21 (geometry check, placement): the menu opens against the module on the side away from the Bar's screen edge and lies inside the output; the chevron points down for a top Bar and up for a bottom Bar; the submenu flips to the start side without room. Pass: rectangles and glyph names equal.
- [ ] AC-SHT-22 (scripted input, Capture_Key): with `Capture_Key` empty (the default) the module registers no chord and no default binding exists in any shipped file; with a chord set, a fake shortcut service sending that chord once makes exactly one `Capture` call, with the `Mode` target when the targets are listed and interactive true with no target when they are unknown; a chord that is not free is not requested and one warning is logged. Pass: registered chords, call count, arguments and log count equal.
- [ ] AC-SHT-23 (scripted input, message, vertical Bar): in a vertical Bar a result shows as exactly one short-lived popup beside the main button on the side away from the screen edge, with the same text, failure glyph and 4 s or 10 s as the pill, no scrim, no keyboard, no focus, no action; a newer message replaces it; the module column size does not change and exactly one polite announcement is queued per result, as in a horizontal Bar. Pass: layer count 1 then 0, bounds, times and announcement count equal.
- [ ] AC-SHT-24 (scripted input, targets unknown): with a fake portal reporting interface version 2 and `AvailableTargets` 0 (and again with version 3 and `AvailableTargets` absent or 0), the menu holds exactly one capture entry `Capture...` plus the Delay submenu and no Full screen, Active window or Rectangular region entry (absent, not disabled); a press on the main button and a pick of `Capture...` each make exactly one `Screenshot` call with `interactive` true and no `target`, whatever `Mode` is set to; Delay still applies before the call. Pass: entry names, call count and arguments equal for `Mode` `REGION`, `FULL` and `WINDOW`.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-shell | none (read at `origin/main`; nothing run): `tess-shell:src/tess_shell/shipped/` has no module named Screenshot, Capture or Split; `tess-shell:src/tess_shell/services/portal.py` is the Settings portal reader only, no `Screenshot` call and no `org.freedesktop.portal.Screenshot`; `git grep -i screenshot` in `src` and `docs` finds only the test helpers in `tess-shell:docs/contributing.md` (KWin `org.kde.KWin.ScreenShot2`, `grim`) and the icon names in `tess-shell:src/tess_shell/shipped/Icons/mdi.json` (`monitor-screenshot`, `monitor`, `window-maximize`, `crop-free`, `timer-outline`, `chevron-down`, `chevron-up`, `alert-circle`, `check`) | absent. Parts to build on: `Menu/Menu_Module.tdl` and `MenuItem/MenuItem_Module.tdl` (role MENUITEM, submenu by Popup name, delays 250 and 300 ms; no checked or radio state found there, so the radio entries need a checked state first), `Run_Button/Run_Button_Module.tdl` (in-place states), `Tray_Item/` (sizes). No split button, no in-Bar message and no clipboard service exist |
| desktop (KDE Plasma, observation) | the Screenshot portal on the owner's machine | evidence: the portal reports interface version 2 and `AvailableTargets` 0, so on this desktop the targets are unknown and the module takes the `Capture...` path with an interactive call; reported by the shell vault session on this Plasma, 2026-12-08, not read by this note's author #needs-verification |
| shell-vault (`Tesserae Shell`) | `40 Specifications/Modules/` on `origin/main` | absent: a file-name search for screenshot, capture and split finds no note; the module design page and the TDL keys `Mode`, `Delay`, `Copy_To_Clipboard`, `Save`, `Folder`, `Icon` and `Capture_Key` are proposed to it |
| tess-ui | none | not applicable as a shell module; the Split Button it has is covered in [[Split Button]] |
| tre | `tre:docs/api/python.md` (`write_clipboard(text: str)`) | partly: the clipboard call takes text only, so an `image/png` offer needs an engine hook (a request under [[ADR-0020 The engine never blocks the design]], not yet filed); until it exists `Copy_To_Clipboard` is ignored with one warning #needs-verification |

Decided by the owner, 2026-12-07: the portal is the only mechanism and no command line fallback exists in version 1; a menu pick never changes the default `Mode`; no key is bound by default, `Capture_Key` is the one configured chord; a vertical Bar shows the result as a flyout. Open point: whether a Wayland clipboard offer can be made after a delay without a fresh input serial #needs-verification.

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| A Bar split button with a radio submenu, a countdown digit and an in-Bar message | a shell capture control; MD3 has no such element | [[ADR-0029 Desktop density and type scale]] |
| Sizes 32, 24, 24 dp with a 24 dp trailing button instead of the 40, 32, 28 of [[Split Button]] | Bar items keep the shell sizes; 24 dp is the pointer minimum | [[ADR-0024 Shell tray and task item sizes]] |
| In-Bar message (a flyout in a vertical Bar) instead of a [[Snackbar]] | the result belongs to the module; no queue, no action, no in-window layer | none (design choice, proposed ADR: in-Bar message) |

## Sources

- XDG Desktop Portal Screenshot interface (`Screenshot`, options `modal`, `interactive`, `target`; targets 1 Screen, 2 Window, 4 Area, 8 Active Window; property `AvailableTargets`; result `uri`; interface version 3): https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Screenshot.html, read 2026-12-07. Not stated there and so #needs-verification: which dialogs the KDE backend shows, how a denied permission is reported, the parent window for a layer surface, where the returned file lives.
- XDG Desktop Portal Request (`Close`, `Response` codes 0 success, 1 canceled, 2 ended in another way): https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Request.html, read 2026-12-07.
- [[Split Button]], [[Menu]], [[Menu Item]], [[Snackbar]], [[Tray Item]], [[Run Button]], [[Power Menu Module]], [[Notifications]], [[Bar]], [[Tooltip]].
- WAI-ARIA Authoring Practices menu button pattern: https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/
- WCAG 2.2 SC 1.4.1 Use of Color, 2.1.2 No Keyboard Trap, 2.2.1 Timing Adjustable, 2.5.3 Label in Name, 2.5.8 Target Size (Minimum), 4.1.3 Status Messages: https://www.w3.org/TR/WCAG22/
