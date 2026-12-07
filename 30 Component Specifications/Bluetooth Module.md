---
title: Bluetooth Module
type: component
status: draft
owner: phil
created: 2026-12-07
updated: 2026-12-07
tags: [component, module, bar, bluetooth, popup]
related: ["[[Bar]]", "[[Tray Item]]", "[[Network Module]]", "[[Audio Module]]", "[[Battery Module]]", "[[Power Menu Module]]", "[[Notification Mirror Module]]", "[[Popup]]", "[[Switch]]", "[[List]]", "[[List Item]]", "[[Button]]", "[[Progress Indicator]]", "[[Tooltip]]", "[[Icon Button]]", "[[Empty States]]", "[[Error States]]", "[[Keyboard Navigation]]", "[[Focus Ring]]", "[[State Layers]]", "[[Iconography]]", "[[14 Accessibility Basics#Announcements and live regions|Accessibility Announcements]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[Deviations from MD3]]"]
depends_on: ["[[ADR-0001 MD3 role names are the specification vocabulary]]", "[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0024 Shell tray and task item sizes]]", "[[ADR-0027 Shell popup and tooltip fade]]", "[[ADR-0029 Desktop density and type scale]]"]
---

# Bluetooth Module

> [!info] Summary
> The Bluetooth Module (`Bluetooth`) is a Bar entry whose icon shows the adapter state (off, on, connected, connected with the battery level of a device) and opens a [[Popup]] with the adapter [[Switch]] and the list of paired devices, each with Connect or Disconnect. v1 powers the adapter on and off and connects and disconnects paired devices; pairing, scanning and removing devices stay in the desktop's settings. No Material Design 3 counterpart (Tesserae shell module; nearest patterns: an [[Icon Button]] that opens a flyout, and the [[Network Module]]). The shell vault owns the module design and the TDL keys; this note owns the UX behavior and the acceptance criteria. Status in code: see the section near the end.

## Purpose

Lets the user see at a glance whether Bluetooth is on and what is connected, switch the adapter, and connect or disconnect a device they already paired (headphones, a keyboard) without opening the system settings. The module is a thin front for BlueZ; it owns no device state.

## When to use and not

- Use when: the machine has a Bluetooth adapter and the Bar should offer its on and off switch and its paired devices.
- Do not use when: the user must pair a new device, remove one, rename one or set discoverability (the desktop's Bluetooth settings do that, see Behavior); the audio output is to be chosen ([[Audio Module]]); a connection is a network link ([[Network Module]]).
- v1 decision: connect, disconnect and the power switch are in; pairing (including the PIN or passkey step), scanning for nearby devices and removal are out. They are the settings application's job and a second, privileged code path in the Bar would duplicate it.

## Anatomy

1. Bar button: icon-button geometry of [[Tray Item]] ([[ADR-0024 Shell tray and task item sizes]]), role `button`, carries the tooltip. The glyph depends on the state (States).
2. Popup: a [[Popup]] flyout opened by the button, role `dialog` named "Bluetooth".
3. Switch row: the label "Bluetooth" and a [[Switch]] that sets the adapter power. Under it, when needed, one line of reason or error text.
4. Device list: a [[List]] named "Bluetooth devices", one [[List Item]] per paired device, in the place of the list a text when there is none (Empty and off).
5. Device row (two lines): type icon, name, a line of state text (`Connected, 80 %`, `Connecting`, `Not connected`, or the inline error), an action text [[Button]] (`Connect`, `Disconnect`, `Cancel` while connecting) and, while connecting, a ring ([[Progress Indicator]], circular).
6. Settings button: a text [[Button]] "Bluetooth settings" at the foot, present only when the shell can start the settings application (Behavior).

Keys (TDL style; the shell vault note of the module fixes the final names, so these are proposed for the shell vault; module parameters have no list type):
- `Show_Battery`: BOOL, default true. False shows no battery level anywhere (glyph, tooltip, rows) and the module does not read the battery interface.
- `Show_Unnamed`: BOOL, default false. False hides a paired device that has no name.
- `Icon`: the glyph name of the On state, default `bluetooth`. The other states keep their own glyphs, so that every state stays a different shape.
- `Settings_App`: the desktop entry id the Bluetooth settings button starts, default `kcm_bluetooth`; empty means no button.

Device type icon, from the BlueZ `Icon` property (a freedesktop icon name, not read from a live device, the exact value set is #needs-verification): `audio-headphones` is `headphones`, `audio-headset` is `headset`, `audio-card` is `speaker`, `input-keyboard` is `keyboard`, `input-mouse` is `mouse`, `input-gaming` is `gamepad-variant`, `input-tablet` is `tablet`, `phone` is `cellphone`, `computer` is `laptop`, `printer` is `printer`, `camera-photo` and `camera-video` are `camera`; any other value or none is `bluetooth`. All names exist in the shell icon set (`tess-shell:src/tess_shell/shipped/Icons/mdi.json`, read 2026-12-07). The icon is decoration: the name and state are text.

## Variants

| Variant | Use | Differences |
|---|---|---|
| With battery | Default | `Show_Battery` true: the glyph of a connected state carries the level, the rows and the tooltip show it |
| Without battery | Privacy or a plain look | `Show_Battery` false: `bluetooth-connect` only, no percentage anywhere |
| With unnamed | A tester or a lab | `Show_Unnamed` true: a device with no name is listed under its address as BlueZ gives it |

## States

State layers from [[State Layers]]: hover 8, focus 10, pressed 10 percent; disabled content 38 percent. Every state has its own glyph or words, never color alone (WCAG 2.2 SC 1.4.1).

| State | Visual change | Token values |
|---|---|---|
| Absent | No adapter on the system bus (no `org.bluez.Adapter1` object, or `org.bluez` has no owner): `Visible: false` on the root, no space in the [[Bar]], no spacing left, no placeholder, absent from the accessibility tree. It shows by itself when an adapter appears | root `Visible: <| adapter present |>` |
| Blocked | The adapter reports `off-blocked` (rfkill): glyph `bluetooth-off`; the popup opens, its switch is off and disabled, a reason line says why | `on_surface_muted` glyph |
| Off | Powered false: glyph `bluetooth-off` | `on_surface_muted` glyph |
| On | Powered, nothing connected: the glyph of `Icon` (`bluetooth`) | `on_surface` |
| Connected | At least one shown device connected: `bluetooth-connect` | `on_surface` |
| Connected with battery | `Show_Battery` true and the main device reports a level: `battery-NN-bluetooth` (rule below) | `on_surface` |
| Low battery | The main device reports below 10 percent: `battery-alert-bluetooth` | `warning` |
| Hover, focus, pressed | State layer in `on_surface`; focus ring ([[Focus Ring]]) | as [[Tray Item]] |
| Popup open | The button keeps its 10 percent layer, `expanded` true, no tooltip | [[Popup]] |
| Row rest, hover, focus | Layers 8 and 10 percent in `on_surface`, ring inset in the row | [[List Item]] |
| Row connecting | Ring (16 dp) before the action, state text `Connecting`, action `Cancel` | `primary` ring |
| Row error | Glyph `alert-circle` (16 dp) and the words `Could not connect` (or `Could not disconnect`) in place of the state text | `error` |
| Switch pending | The switch stays at the asked position and takes no input until BlueZ answers | [[Switch]] |
| Empty, off | `No paired devices`, or `Bluetooth is off` in the list's place | `on_surface_variant` |
| Loading | Before the first read the module is hidden; no spinner | not applicable |

Main device and level: the main device is the first connected shown device, in list order, that reports a level. Step glyph for a level of p percent: below 10 is `battery-alert-bluetooth`; 10 to 94 is `battery-NN-bluetooth` with NN equal to the nearest ten, half up (10 to 14 give 10, 15 to 24 give 20, 85 to 94 give 90); 95 to 100 is `battery-bluetooth`. Design choice #needs-verification-as-design-choice.

## Tokens used

[[Color Roles]]: popup `surface_container`; names and labels `on_surface`; state text, empty text and type icons `on_surface_variant`; error `error`; low battery `warning`; off glyph `on_surface_muted`; divider `outline_variant`; ring `primary`. [[Typography]] per Dimensions; [[Shape]]: button `shape.full`, popup `shape.medium_large`; [[Elevation]]: popup `elevation.level2`; [[Motion]]: popup fade 200 ms ([[ADR-0027 Shell popup and tooltip fade]]).

## Sizing and density

The button follows [[ADR-0024 Shell tray and task item sizes]] (32, 24, 24 dp; icon 20, 18, 18). The popup follows the density of its opener, the Bar ([[ADR-0029 Desktop density and type scale]]): width 320, 280, 240 dp; switch row 40, 32, 28; device row 60, 48, 40 (two lines, [[List Item]]); action button 40, 32, 28 (it sits inside a row of at least 40, so rows never grow because of it). Hit areas are at least 24 by 24 dp (WCAG 2.2 SC 2.5.8), 48 in a touch context.

## Dimensions and defaults

Button values keep [[Tray Item]] and the ADR; popup, row and ring values are Tesserae choices on [[Popup]], [[List Item]] and [[Progress Indicator]] #needs-verification-as-design-choice (proposed ADR: bluetooth popup layout). Text at default is 14/20 (`body_medium`) as in the other shell popups, not 16/24 #needs-verification-as-design-choice.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| button | height | - | 32 | 24 | 24 | [[ADR-0024 Shell tray and task item sizes]], [[Tray Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | min width | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | min height | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | padding | `space.*` | 6 6 6 6 | 3 3 3 3 | 3 3 3 3 | [[ADR-0024 Shell tray and task item sizes]] (container minus icon, halved) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | margin | - | N/A: the Bar places its modules and sets the outer space | N/A: as in Default | N/A: as in Default | [[Bar]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | gap | - | N/A: the button holds one glyph and no text | N/A: as in Default | N/A: as in Default | [[Tray Item]] Anatomy | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: the element has one child; tre: n/a: element absent in tre |
| button | border width | - | 0 | 0 | 0 | [[Tray Item]] (no border at rest) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | border color | - | N/A: the button draws no border | N/A: as in Default | N/A: as in Default | [[Color Roles]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | corner radius | `shape.full` | 16 | 12 | 12 | [[Shape]] (half the height) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | font | - | N/A: the button shows no text; the name is the tooltip and the accessible name | N/A: as in Default | N/A: as in Default | [[Tray Item]] Anatomy | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: the element shows no text; tre: n/a: element absent in tre |
| button | icon size | - | 20 | 18 | 18 | [[ADR-0024 Shell tray and task item sizes]], [[Iconography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | min width | - | 320 | 280 | 240 | [[Popup]], [[Notification Mirror Module]] (360, 320, 280), design choice, proposed ADR: bluetooth popup layout | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | padding | `space.3`, `space.2` | 8 0 8 0 | 4 0 4 0 | 4 0 4 0 | [[Popup]], [[Menu]] container, design choice, proposed ADR: bluetooth popup layout (rows carry the horizontal padding) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | margin | - | N/A: the Popup gap places it against the button | N/A: as in Default | N/A: as in Default | [[Popup]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | gap | - | 0 | 0 | 0 | [[Popup]] (the rows stack and carry their own heights) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | border width | - | 0 | 0 | 0 | [[Popup]] (no border drawn) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | border color | - | N/A: the popup draws no border; the shadow separates it | N/A: as in Default | N/A: as in Default | [[Popup]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | corner radius | `shape.medium_large` | 12 | 12 | 12 | [[Popup]] flyout, [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | elevation | `elevation.level2` | 2 | 2 | 2 | [[Popup]], [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| switch row | height | `density.control_height` | 40 | 32 | 28 | [[Spacing and Density]], [[Switch]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| switch row | padding | `density.row_padding_x` | 0 12 0 12 | 0 8 0 8 | 0 4 0 4 | [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| switch row | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] (label to switch) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| switch row | font | `title_small`, `title_dense` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| switch track | height | `density.switch_track_h` | 32 | 24 | 20 | [[Switch]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| switch track | min width | `density.switch_track_w` | 52 | 40 | 36 | [[Switch]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| device row | height | - | 60 | 48 | 40 | [[List Item]] (two lines), design choice, proposed ADR: bluetooth popup layout | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| device row | min height | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| device row | padding | `density.row_padding_x` | 8 12 8 12 | 6 8 6 8 | 2 4 2 4 | [[List Item]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| device row | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] (icon to text, text to action) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| device row | corner radius | `shape.none` | 0 | 0 | 0 | [[List Item]], [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| device name | font | `body_medium`, `body_dense` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (default keeps 14/20 as the shell popups do) | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| state and reason text | font | `body_medium`, `body_small` | 14/20/400/0.25 | 12/16/400/0.4 | 12/16/400/0.4 | [[List Item]] supporting text, [[Typography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| type icon | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[List Item]] leading icon, [[Iconography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| error glyph | icon size | - | 16 | 16 | 16 | [[Iconography]] (inline status icon, as [[Battery Module]]) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| connecting ring | height | - | 16 | 16 | 16 | [[Progress Indicator]] (dense ring 16, stroke 2), design choice, proposed ADR: bluetooth popup layout | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| action button | height | `density.control_height` | 40 | 32 | 28 | [[Button]] (text variant), [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| divider | border width | `md.comp.divider.thickness` | 1 | 1 | 1 | [[List Item]] Layout and overflow | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| divider | border color | `outline_variant` | `outline_variant` | `outline_variant` | `outline_variant` | [[Color Roles]] (decorative only) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |

## Layout and overflow

- The popup is one column: switch row, optional reason or error line, divider, list (or empty text), divider and settings button when present. Height is its content up to 60 percent of the output height; only the list scrolls, under the fixed switch row ([[ADR-0003 Scrollbar rule]]). It stays inside the output with the shell edge margin of 8 dp and flips under a bottom Bar ([[Popup]]).
- A name is one line with an ellipsis and a tooltip on the truncated name with the full name; state and error text is one line with an ellipsis. The reason line under the switch may wrap to two lines. Rows are sorted by name, case-insensitive, then address; a state change never moves a row, so the focused row stays.
- Right-to-left order mirrors the row.

## Behavior

- Pointer: a click on the button toggles the popup; a press outside closes it and is consumed ([[Popup]]). A click on the switch toggles power. The action button of a row connects, disconnects or cancels; a click on the rest of a row only focuses it, so no stray click connects a device.
- Keyboard: the button is one Tab stop (or reached by Shortcut Mode, [[Keyboard Navigation]]); Enter and Space open the popup. Focus lands on the first enabled control in the order switch, device list, settings button, and on the popup itself when none is enabled. Space toggles the switch (Enter does not, as in tess-shell, [[Switch]]). The list is one Tab stop; Up, Down, Home and End move over rows, a typed letter jumps to the next name that starts with it ([[List]]); Enter acts as the row's action button (Connect, Disconnect, or Cancel while connecting); the action button is not a second Tab stop. Tab and Shift+Tab cycle inside the popup; Escape closes it and focus returns to the button.
- Touch: a tap acts as a click; targets are 48 dp.
- Power: the switch asks BlueZ to set `Powered`; it shows the asked position and ignores input until the answer or the `PowerState` change arrives. A refusal puts the switch back and shows `Could not turn on` (or `Could not turn off`) in the reason line until the next attempt or until the popup closes. Turning off disconnects the devices at BlueZ; there is no confirmation (a switch applies at once, [[Switch]]). The module never writes rfkill: when blocked it says so and offers nothing to unblock.
- Connect: Enter or the button calls `Connect` on the device and shows the ring, `Connecting` and `Cancel`. `Cancel` calls `Disconnect`, which BlueZ documents as the way to cancel a pending `Connect`. The result is the device's `Connected` property; a method error shows the inline error. The module sets no timer of its own; whether a long connect ends with a bus timeout is #needs-verification. A device whose profiles are unavailable is an error like any other.
- Disconnect: calls `Disconnect`; the row says `Not connected` when the property changes.
- Pairing and everything else: not in v1. The module never pairs, scans, removes, trusts, blocks or renames a device and never changes discoverability. Where a desktop agent asks for a PIN or a passkey, that agent (the desktop's own, registered with BlueZ) shows it; this module registers no agent and shows no passkey. If the shell had to show passkey prompts, that is a separate module and out of scope for v1.
- Bluetooth settings button: shown only when `Settings_App` is not empty and `ctx.apps.get` finds that application (`tess-shell:docs/api/module-api.md`); a click starts it through `ctx.apps.launch`, closes the popup, and a failed start shows `Could not start Bluetooth settings` in the footer. The default id `kcm_bluetooth` exists as a desktop entry on the owner's Plasma machine (listed 2026-12-07) and is #needs-verification elsewhere; where absent the button and its divider are not there.
- Updates: signals only, never a poll. A level is applied when the integer changes.

## Source of state and privacy

- Source: BlueZ on the system bus, service `org.bluez` ([BlueZ D-Bus documentation](https://git.kernel.org/pub/scm/bluetooth/bluez.git/tree/doc/), pages `org.bluez.Adapter.rst`, `org.bluez.Device.rst`, `org.bluez.Battery.rst`, `org.bluez.Agent.rst` read 2026-12-07; none run against a live adapter). One read of the managed objects, then `InterfacesAdded`, `InterfacesRemoved` and `PropertiesChanged` on the system bus; `GetManagedObjects` support in the shell's bus layer is #needs-verification.
- Adapter (`org.bluez.Adapter1`): `Powered` read and written; `PowerState` read (`off-blocked` means rfkill; the property is documented experimental, so a bluetoothd without it is treated as not blocked and a refused write shows the error line #needs-verification). With several adapters the first by object path is used #needs-verification-as-design-choice. `Powered` is documented as not persistent across restarts; what the user's BlueZ configuration does at boot is not this module's.
- Devices (`org.bluez.Device1`): `Paired`, `Connected`, `Alias`, `Name`, `Icon` read; methods `Connect` and `Disconnect` called. Battery: `Percentage` of `org.bluez.Battery1` on the device object, absent while unknown; component batteries (left, right, case) are experimental and ignored.
- Never: `StartDiscovery`, `StopDiscovery`, `SetDiscoveryFilter`, `Pair`, `CancelPairing`, `RemoveDevice`, writes to `Discoverable`, `Pairable`, `Trusted`, `Blocked` or `Alias`, `RegisterAgent`, rfkill, any network access.
- Stored: nothing. No file, no cache, no setting beyond the TDL keys. Device names and addresses live in memory while the module runs; log lines carry no name and no address. The address is never displayed except as the name of an unnamed device under `Show_Unnamed`.

## Tooltip and overlay behavior

The button has one plain tooltip, 500 ms, 150 ms grace, at once on keyboard focus, none while the popup is open ([[ADR-0004 Tooltip rule]], [[ADR-0011 Tooltip hover grace for all tooltips]]). Text: the accessible name, then the main device and its level when shown: `Bluetooth, on, 1 connected, Headphones 80 percent`. Truncated names carry a tooltip on the text; rows, the switch row and the settings button have none. The popup is a non-modal flyout: focus moves in on open and back to the button on close; no scrim; an inline error never opens a modal, a toast or another layer.

## Motion

The popup fades in and out in 200 ms ([[ADR-0027 Shell popup and tooltip fade]]); switch handle and ring follow [[Switch]] and [[Progress Indicator]]; glyph, text and rows change in one frame. Reduced motion: the popup is instant, the switch jumps and the ring is drawn still (the words `Connecting` carry the state, [[Motion]]).

## Accessibility

- Button: role `button`, name `Bluetooth, off`, `Bluetooth, blocked`, `Bluetooth, on` or `Bluetooth, on, 1 connected` (`2 connected`, and so on; the count is of shown connected devices), `expanded` false or true; `haspopup` is a request if the engine lacks it #needs-verification. Description: `Headphones, 80 percent` when shown. The name updates in the tree without moving focus or speaking; speech comes from the announcements below. The glyph is hidden from assistive technology.
- Popup: role `dialog` named `Bluetooth`. Switch: role `switch`, name `Bluetooth`, `checked`; when disabled the reason line is its description and is also visible text. List: role `list` named `Bluetooth devices`; each row a `listitem` named `Headphones, connected, 80 percent`, `Mouse, disconnected`, `Speaker, connecting` or `Keyboard, disconnected, could not connect`; the action button is a `button` named `Connect Headphones` (`Disconnect`, `Cancel`) outside the Tab order, reachable in browse mode (an engine option to leave a button out of the Tab order while it stays in the tree is #needs-verification; shell List with `Selection: NONE` takes no keys today, so Enter on rows needs a hook, a request to tess-shell). Type icons, ring and error glyph are hidden.
- Announcements ([[14 Accessibility Basics#Announcements and live regions|Accessibility Announcements]]): always polite, once per event, never at module start: `Bluetooth on`, `Bluetooth off`; `Connected to Headphones`, `Disconnected from Headphones` on each change of a device's `Connected` (the user's action or the device's); `Could not connect to Headphones`, `Could not disconnect from Headphones`, `Could not turn on Bluetooth`. A level change announces nothing. Plasma may also notify on connect, so the speech may double #needs-verification.
- Keys as Behavior; no keyboard trap (WCAG 2.2 SC 2.1.2), focus returns to the button (SC 2.4.3). Contrast: text at least 4.5 to 1 and glyphs at least 3 to 1 against `surface_container` or the Bar surface; targets at least 24 by 24 dp.

## Dark and light

Roles only; the mode follows the system ([[Theme Following the System]], [[ADR-0005 Theme follows the system]]); the contrast criterion runs in Light, Dark and High_Contrast.

## Defaults

| Setting | Default |
|---|---|
| `Show_Battery` | true |
| `Show_Unnamed` | false |
| `Icon` | `bluetooth` (On state) |
| `Settings_App` | `kcm_bluetooth`, button only when installed |
| Without adapter | hidden, no gap |
| v1 scope | power, connect, disconnect; no pairing, scanning or removal |

## Acceptance criteria

- [ ] AC-BTM-1 (geometry check): button 32, 24, 24 dp with icon 20, 18, 18; popup 320, 280, 240 dp wide; switch row 40, 32, 28; track 52 by 32, 40 by 24, 36 by 20; device row 60, 48, 40; action button 40, 32, 28; every hit area at least 24 by 24 dp. Pass: bounds equal at each density.
- [ ] AC-BTM-2 (scripted input, absent): with no `org.bluez` owner, then with an owner and no adapter, the root has `Visible` false, width 0, no tree node and no gap in the Bar; when an adapter object appears the module shows without a restart; with two adapters the first by path is used. Pass: geometry, tree and adapter used equal.
- [ ] AC-BTM-3 (scripted input, glyphs): Powered false gives `bluetooth-off`; `off-blocked` gives `bluetooth-off`; Powered with none connected gives the `Icon` glyph; connected gives `bluetooth-connect`; with `Show_Battery` true levels 4, 9, 10, 14, 15, 94, 95 and 100 give `battery-alert-bluetooth`, `battery-alert-bluetooth`, `battery-10-bluetooth`, `battery-10-bluetooth`, `battery-20-bluetooth`, `battery-90-bluetooth`, `battery-bluetooth`, `battery-bluetooth`; with it false only `bluetooth-connect`. Pass: glyph names equal.
- [ ] AC-BTM-4 (pixel check): a grayscale render tells off, on, connected, battery and low battery apart by glyph shape alone, and the low glyph is not only a color change. Pass: renders differ pairwise.
- [ ] AC-BTM-5 (AT tree assertion, button): the button has role `button`, `expanded` false then true, a name from the set `Bluetooth, off`, `Bluetooth, blocked`, `Bluetooth, on`, `Bluetooth, on, 1 connected`, `Bluetooth, on, 2 connected`, the description `Headphones, 80 percent` only with `Show_Battery` true, a hidden glyph, and a tooltip equal to the name plus the main device and level. Pass: property equality in each state.
- [ ] AC-BTM-6 (scripted input, keyboard): the button is one Tab stop; Enter and separately Space open the popup with focus on the switch; Space toggles it and Enter does not; Tab goes switch, list, settings button, then cycles; Up, Down, Home and End move over rows; Escape closes and focus is the button; an outside press closes and is consumed. Pass: focus owner after each key.
- [ ] AC-BTM-7 (scripted input, power): a toggle writes `Powered` once; presses while pending write nothing; a refused write restores the switch and shows `Could not turn on` in the reason line, with no modal; turning off with a connected device asks nothing; blocked shows the switch off and disabled with the reason line as visible text and as its description and no write path. Pass: write count, switch state and text equal.
- [ ] AC-BTM-8 (scripted input, list): only paired devices are listed, sorted by name case-insensitively, and a state change moves no row; a device with no name is hidden by default and listed with `Show_Unnamed` true; type icons follow the mapping and unknown values give `bluetooth`; power off shows `Bluetooth is off` and no list node; power on with none paired shows `No paired devices`. Pass: row order, names and icon names equal.
- [ ] AC-BTM-9 (scripted input, connect and disconnect): Enter on a disconnected row calls `Connect` once and shows the ring, `Connecting` and `Cancel`; Enter then calls `Disconnect` once; on `Connected` true the row reads `Connected` (with ` 80 %` when shown) and Enter calls `Disconnect`; a click on a row away from its button calls nothing; a click on the button acts as Enter. Pass: call counts and row text equal.
- [ ] AC-BTM-10 (scripted input, errors): a failing `Connect` shows the glyph and `Could not connect` in the row, a failing `Disconnect` `Could not disconnect`, with no modal, no toast and no second layer; the text clears on the next attempt, on a state change and on close; the BlueZ error name is not shown; the log holds no name and no address. Pass: node, layer count and log text equal.
- [ ] AC-BTM-11 (AT tree assertion, popup): the popup is a `dialog` `Bluetooth` holding a `switch` `Bluetooth` with `checked`, a `list` `Bluetooth devices` and one `listitem` per device named `Headphones, connected, 80 percent`, `Mouse, disconnected`, `Speaker, connecting` and `Keyboard, disconnected, could not connect`; type icons, ring and error glyph are absent from the tree. Pass: roles, names and flags equal.
- [ ] AC-BTM-12 (scripted input, announcements): after the first read, each change of a device's `Connected` queues one polite announcement, a failed connect one `Could not connect to Headphones`, power on and off one each; the first read, a level change and a repeated value queue none; no announcement is assertive. Pass: queue contents equal.
- [ ] AC-BTM-13 (static check, scope): the module files hold no call or write named `StartDiscovery`, `StopDiscovery`, `SetDiscoveryFilter`, `Pair`, `CancelPairing`, `RemoveDevice`, `ConnectDevice`, `RegisterAgent`, no write to `Discoverable`, `Pairable`, `Trusted`, `Blocked` or `Alias`, no rfkill access; the only methods are `Connect` and `Disconnect` and the only write is `Powered`. Pass: zero matches and a bus log with only those.
- [ ] AC-BTM-14 (scripted input, settings button): with the app installed the button shows and a click calls the launch once with `Settings_App` and closes the popup; with the app missing or the key empty the button and its divider are absent; a failed launch shows `Could not start Bluetooth settings`. Pass: call count, node presence and text equal.
- [ ] AC-BTM-15 (static check, privacy): the module opens no file for writing, no socket other than the system bus, has no timer that reads state, and with `Show_Battery` false never reads `org.bluez.Battery1`. Pass: zero matches and a bus log without battery reads.
- [ ] AC-BTM-16 (geometry check, placement): the popup lies inside the output with an 8 dp margin, flips under a bottom Bar, is at most 60 percent of the output height with the list scrolling under the fixed switch row, and a 60 character name ends in an ellipsis with its tooltip text equal to the full name. Pass: bounds and text equal.
- [ ] AC-BTM-17 (scripted input, tooltip and motion): hover for 500 ms shows the button tooltip, Tab focus at once, none while the popup is open; with reduced motion the popup opens within one frame and the ring is still. Pass: tooltip count, text and frame count equal.
- [ ] AC-BTM-18 (contrast script): names and labels on `surface_container`, the glyph on the Bar surface and the error text and low glyph colors are at least 4.5 to 1 for text and 3 to 1 for glyphs in Light, Dark and High_Contrast. Pass: ratios at or above the limit.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-shell | none (read at `origin/main`: no Bluetooth module in `src/tess_shell/shipped/`; `git grep` for `bluez`, `bluetooth` and `rfkill` in `src` and `docs` finds only device kinds in the Audio and Network modules (`Audio_Module.py`, `Network_Module.py`), the hardware key `Bluetooth` in `schema/keys.py` and icon names) | absent. Parts that exist: `Toggle/Toggle_Module.tdl` (role `SWITCH`, Space flips, Enter does nothing), `List/List_Module.tdl` (role `LISTBOX` or `LIST`; `Selection: NONE` takes no keys, a gap for AC-BTM-6), `Run_Button` (in-place pattern), `ctx.apps.get` and `ctx.apps.launch` (`tess-shell:docs/api/module-api.md`), `ctx.dbus.system()`; no circular indicator (only `ProgressBar/`); icons `bluetooth`, `bluetooth-off`, `bluetooth-connect` and `battery-NN-bluetooth` are in `Icons/mdi.json`. Nothing run |
| shell-vault | `shell-vault:40 Specifications/Modules/` | absent: none of the module notes at `origin/main` covers Bluetooth; the design page and the TDL keys are the shell vault's; the keys above are proposed for it |
| tess-ui | none | not applicable: `git grep` at `github/main` finds only a schema fixture and component docs, no widget |
| tre | none | not applicable: no Bluetooth code in `crates` or `docs` |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| The element exists though MD3 has no Bluetooth control | a desktop shell needs a radio switch and device list | [[ADR-0001 MD3 role names are the specification vocabulary]] |
| Button 32, 24, 24 dp and icon 20, 18, 18 dp | the shell keeps its Bar item sizes | [[ADR-0024 Shell tray and task item sizes]] |
| Text at the default level is 14/20, not 16/24 | shell popups hold dense status rows | proposed ADR: bluetooth popup layout |

## Sources

- BlueZ D-Bus documentation: https://git.kernel.org/pub/scm/bluetooth/bluez.git/tree/doc/ (`org.bluez.Adapter.rst`: `Powered`, `PowerState` values including `off-blocked`; `org.bluez.Device.rst`: `Connect`, `Disconnect` cancelling a pending `Connect`, `Pair`, `Paired`, `Connected`, `Alias`, `Icon`; `org.bluez.Battery.rst`: `Percentage`, absent while unknown; `org.bluez.Agent.rst` and `AgentManager`: the agent shows PIN and passkey). Read 2026-12-07; no live adapter was queried. Exact `Icon` values, `Alias` of a nameless device and bus-timeout behavior are #needs-verification.
- freedesktop D-Bus specification (`ObjectManager`, `PropertiesChanged`): https://dbus.freedesktop.org/doc/dbus-specification.html #needs-verification (not read for this note).
- WAI-ARIA Authoring Practices switch pattern: https://www.w3.org/WAI/ARIA/apg/patterns/switch/. WCAG 2.2 SC 1.4.1, 2.1.2, 2.4.3, 2.5.8, 4.1.3: https://www.w3.org/TR/WCAG22/.
- Notes: [[Network Module]], [[Power Menu Module]], [[Notification Mirror Module]], [[Switch]], [[List]], [[List Item]], [[Popup]], [[Progress Indicator]], [[Tray Item]]; code paths in Status in code. m3.material.io was not readable by tools #needs-verification.
