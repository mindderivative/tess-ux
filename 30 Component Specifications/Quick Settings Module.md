---
title: Quick Settings Module
type: component
status: draft
owner: phil
created: 2026-12-07
updated: 2026-12-07
tags: [component, module, bar, popup, settings]
related: ["[[Bar]]", "[[Popup]]", "[[Tray Item]]", "[[Tray Module]]", "[[Icon Button]]", "[[Switch]]", "[[Toggle]]", "[[Slider]]", "[[Segmented Button]]", "[[Audio Module]]", "[[Audio Outputs]]", "[[Network Module]]", "[[Bluetooth Module]]", "[[Battery Module]]", "[[Power Menu Module]]", "[[Notification Mirror Module]]", "[[Volume OSD]]", "[[Tooltip]]", "[[Keyboard Navigation]]", "[[State Layers]]", "[[Focus Ring]]", "[[Iconography]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[14 Accessibility Basics]]", "[[UXREQ-004 Accessibility roles]]"]
depends_on: ["[[Bar]]", "[[Popup]]", "[[Switch]]", "[[Slider]]", "[[Segmented Button]]", "[[ADR-0024 Shell tray and task item sizes]]", "[[ADR-0029 Desktop density and type scale]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0027 Shell popup and tooltip fade]]"]
---

# Quick Settings Module

> [!info] Summary
> The Quick Settings Module is one [[Bar]] button that shows the combined state of network, sound and power in a few small glyphs and opens a [[Popup]] panel with toggle tiles (Wi-Fi, Bluetooth, optionally Night Light and Airplane mode), a three-way power profile choice, and two sliders (output volume, display brightness). No Material Design 3 counterpart (Tesserae-specific; nearest patterns: an [[Icon Button]] that opens a flyout of [[Switch]]es and [[Slider]]s). The shell vault owns the module design page and the TDL keys; this note owns the UX behavior and the acceptance criteria. There is no Do Not Disturb tile: notifications are mirror only ([[Notification Mirror Module]]). Status in code: see the section near the end.

## Purpose

Put the settings people change many times a day (radios, sound, brightness, power mode) one press away, with their current state visible, without opening a settings application. The module is a thin front for system services; it owns no setting and stores none.

## When to use and not

- Use when: a Bar needs one compact control point for radios, volume, brightness and power profile.
- Do not use when: the user needs the details of one subsystem (the tile's chevron opens the module popup of [[Network Module]], [[Audio Module]] or [[Bluetooth Module]]); a setting needs an Apply step or many fields ([[Forms and Settings]]); only the level is to be shown ([[Battery Module]], [[Network Module]], read-only).
- A tile or slider whose hardware or service is absent is hidden, never shown disabled. The module hides itself when nothing is left to show.

## Anatomy

1. Bar button: the icon-button geometry of [[Tray Item]] (32, 24, 24 dp), role `button`, holds the status cluster or one fixed glyph.
2. Status cluster: up to three 16 dp glyphs, left to right: (a) network, the glyph of the [[Network Module]] icon table, replaced by `airplane` while Airplane mode is on; (b) sound, the glyph of the [[Audio Module]] (muted shape included); (c) battery, the glyph of the [[Battery Module]] when a battery is present, else the power profile glyph (`leaf`, `scale-balance`, `speedometer`) when the profile service exists. A glyph whose service is absent is left out. Colors and alert shapes are those of the module the glyph comes from; no second icon table. When no glyph is left the fixed glyph `tune-variant` shows.
3. Panel: a [[Popup]] flyout, role `dialog`, opened by the button. Content in the order of `Tiles`, then of `Sliders`.
4. Tile: a two-column pill with an icon, a title and a one-line subtitle that always says the state in words; a toggle (`switch`).
5. Chevron region: the end part of a tile that has details, with a `chevron-right` glyph; opens the details popup.
6. Power profile row: a title and a [[Segmented Button]] (single choice) with `Power saver`, `Balanced`, `Performance`; a segment the daemon does not list is absent.
7. Slider row: a leading control (mute toggle for volume, a decorative `brightness-6` glyph for brightness), a [[Slider]], the value as text, and for volume a chevron button to [[Audio Outputs]].

| Item | Key name | Icon | Subtitle | Details | Hidden when | Disabled when |
|---|---|---|---|---|---|---|
| Wi-Fi | `Wifi` | `wifi-strength-1` to `-4` connected, `wifi` on, `wifi-off` off | Off, Not connected, the network name | [[Network Module]] popup (not built) | no NetworkManager or no Wi-Fi device | hardware switch off: "Turned off by a switch" |
| Bluetooth | `Bluetooth` | `bluetooth`, `bluetooth-connect`, `bluetooth-off` | Off, On, the device alias, "2 devices" | [[Bluetooth Module]] popup | no adapter | adapter blocked by a hardware switch: "Blocked by a switch" |
| Night Light | `Night_Light` | `weather-night` | Off in settings, Paused, Scheduled, "On, 4500 K" | none | no compositor interface, or it says not available | not enabled in system settings, or paused by another application: the subtitle names the reason |
| Airplane mode | `Airplane` | `airplane`, `airplane-off` | Off, On, "Some radios stay blocked" | none | no radio the module can switch | never |
| Power profile | `Power_Profile` | none (segments carry labels) | row subtitle only for a reduced mode | none | no power profile service | never |

Which source decides each state is in Behavior. Subtitle wording is a design choice #needs-verification-as-design-choice.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Default | laptop or desktop | `Tiles` `Wifi, Bluetooth, Power_Profile`; `Sliders` `Volume, Brightness`; status cluster |
| Full | a project that wants every item | `Tiles` also lists `Airplane` and `Night_Light` (both opt-in) |
| Tiles only, sliders only | narrow needs | an empty `Sliders` or an empty `Tiles` means none |
| Fixed icon | a project that wants a plain glyph | `Icon` names one glyph (20, 18, 18 dp) instead of the cluster |

Keys (TDL style; proposed for the shell vault, which fixes them; list values are comma separated strings because module params have no list type):
- `Tiles`: names from `Wifi`, `Bluetooth`, `Power_Profile`, `Airplane`, `Night_Light`; default `Wifi, Bluetooth, Power_Profile`. The panel follows the order of the list. An unknown name is ignored with one warning in the log; an empty value shows none. A listed name never forces an absent item to show.
- `Sliders`: names from `Volume`, `Brightness`; default `Volume, Brightness`; same rules.
- `Icon`: an icon name; default empty, which means the status cluster.

## States

| State | Visual change | Token values |
|---|---|---|
| Button rest, hover, focus, pressed | glyphs `on_surface` (alert shapes as in their modules); layer in `on_surface` 8, 10, 10 percent; focus ring | [[Tray Item]], [[State Layers]], [[Focus Ring]] |
| Panel open | the button keeps its hover look and `expanded` true; no tooltip | [[Popup]] |
| Tile off | container `surface_container_highest`, title `on_surface`, icon and subtitle `on_surface_variant` | [[Color Roles]] |
| Tile on | container `primary_container`, icon, title and subtitle `on_primary_container` | [[Color Roles]] |
| Tile hover, focus, pressed | layer in the content color at 8, 10, 10 percent; focus ring 3 dp around the tile; the chevron region has its own layer | [[State Layers]], [[Focus Ring]] |
| Tile pending | keeps its look, `busy` true, subtitle "Turning on" or "Turning off"; a press is consumed and does nothing; ends when the service confirms, or after 5 s as an error | [[Loading States]] |
| Tile disabled | content `on_surface` at 38 percent, container `on_surface` at 12 percent; no focus, no key; the subtitle says why | [[State Layers]] |
| Item hidden | service or hardware absent: the node is not built, the grid closes up, nothing is left in the tree | [[Battery Module]] rule |
| Action failed | the item returns to the state the service reports; one warning in the log and one polite announcement; no toast, no dialog | [[Error States]] |
| Segment, slider, mute button | as [[Segmented Button]], [[Slider]], [[Icon Button]]; the mute button is `on_surface_muted` with the muted glyph while muted | [[Audio Module]] |

State is never color alone: the subtitle names it in words, and the Wi-Fi, Bluetooth and Airplane icons change shape.

## Tokens used

[[Color Roles]]: panel `surface_container`; tile and text roles above; selected segment `secondary_container` with `on_secondary_container`; slider as [[Slider]]. Type: tile title `label_large` (`title_dense` at dense), subtitle `body_small` ([[Typography]], [[ADR-0029 Desktop density and type scale]]). Shape: panel and tile `shape.medium_large`, button and segments `shape.full` ([[Shape]]). Elevation `elevation.level2` for the panel ([[Elevation]]). Motion per [[ADR-0027 Shell popup and tooltip fade]].

## Sizing and density

The panel follows the density of its opener, the Bar ([[ADR-0029 Desktop density and type scale]]). The button is 32, 24, 24 dp ([[ADR-0024 Shell tray and task item sizes]]); tiles are 56, 48, 44 dp high; slider rows 40, 32, 28 dp; every hit area is at least 24 by 24 dp, 48 dp in a touch context ([[Spacing and Density]]). Panel width 384, 336, 300 dp; two equal tile columns.

## Dimensions and defaults

Button, chevron and slider parts keep the values of their own notes; the panel, tile and row sizes are Tesserae choices #needs-verification-as-design-choice. The panel, tiles, rows and segments draw no border and no shadow of their own (border width 0, elevation 0; the panel's border and shadow are those of the [[Popup]]) and sit in the panel gap (margin 0).

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| button | height | - | 32 | 24 | 24 | [[ADR-0024 Shell tray and task item sizes]], [[Tray Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | padding | `space.*` | 0 6 0 6 | 0 4 0 4 | 0 4 0 4 | [[Spacing and Density]], design choice, proposed ADR: quick settings status cluster | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | margin | - | N/A: the Bar places its modules and sets the outer space | N/A: as in Default | N/A: as in Default | [[Bar]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button (cluster) | gap | `space.2` | 4 | 4 | 4 | [[Spacing and Density]], design choice, proposed ADR: quick settings status cluster | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | corner radius | `shape.full` | 16 | 12 | 12 | [[Shape]] (half the height) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | border width | - | 0 | 0 | 0 | [[Tray Item]] (no border at rest) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | border color | - | N/A: the button draws no border | N/A: as in Default | N/A: as in Default | [[Tray Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| status glyph | icon size | - | 16 | 16 | 16 | [[Iconography]] (inline status icon, as [[Network Module]]) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| fixed glyph (`Icon`) | icon size | - | 20 | 18 | 18 | [[ADR-0024 Shell tray and task item sizes]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| panel | min width | - | 384 | 336 | 300 | [[Spacing and Density]], design choice, proposed ADR: quick settings panel layout; [[Notification Mirror Module]] (360, 320, 280) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| panel | padding | `space.4`, `space.3`, `space.2` | 12 12 12 12 | 8 8 8 8 | 4 4 4 4 | [[Popup]] (flyout padding) | tess-ui: n/a: element absent in tess-ui; tess-shell: via Padding on the content block (not built); tre: n/a: element absent in tre |
| panel | gap | `space.3`, `space.2` | 8 | 8 | 4 | [[Spacing and Density]], design choice, proposed ADR: quick settings panel layout (between sections, rows and tiles) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| panel | corner radius | `shape.medium_large` | 12 | 12 | 12 | [[Popup]] flyout, [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the Popup Style (not built); tre: n/a: element absent in tre |
| panel | elevation | `elevation.level2` | 2 | 2 | 2 | [[Popup]], [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the Popup Style (not built); tre: n/a: element absent in tre |
| tile | height | - | 56 | 48 | 44 | [[Spacing and Density]], design choice, proposed ADR: quick settings panel layout (title line, subtitle line, room above and below) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| tile | min height | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| tile | padding | `space.*` | 0 12 0 12 | 0 8 0 8 | 0 8 0 8 | [[Spacing and Density]], design choice, proposed ADR: quick settings panel layout (right side 0 when a chevron region ends the tile) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| tile | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] (icon to text) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| tile | corner radius | `shape.medium_large` | 12 | 12 | 12 | [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| tile icon, chevron glyph | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[Iconography]], [[Icon Button]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| tile title | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (`title_dense` at dense) | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| tile subtitle | font | `body_small` | 12/16/400/0.4 | 12/16/400/0.4 | 12/16/400/0.4 | [[Typography]] (small text is the same at every density) | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| chevron region | min width | - | 32 | 28 | 24 | [[Spacing and Density]], design choice, proposed ADR: quick settings panel layout (full tile height, never below `target.min`) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| profile row | height | - | 64 | 56 | 50 | [[Spacing and Density]], design choice, proposed ADR: quick settings panel layout (title line, gap 4, control) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| segmented control | height | `density.control_height` | 40 | 32 | 28 | [[Segmented Button]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell (no Segmented Button yet); tre: n/a: element absent in tre |
| slider row | height | `density.control_height` | 40 | 32 | 28 | [[Slider]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| slider row | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| mute and chevron buttons | height | `density.icon_button_container` | 40 | 32 | 28 | [[Icon Button]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| slider | min width | - | 96 | 96 | 96 | [[Slider]] (minimum length; the slider takes the rest of the row) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| value text | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]] (same role as the [[Audio Module]] percentage; `title_dense` at dense) | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| value text | min width | - | 40 | 40 | 36 | [[Spacing and Density]], design choice, proposed ADR: quick settings panel layout (fits `100 %`, right aligned) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |

## Layout and overflow

- Tiles flow two per row in the order of `Tiles`; an odd last tile stays alone at the start of its row. `Power_Profile` takes a full row and ends the tile row before it. Sliders follow the tiles, one per row. Sections are one panel gap apart.
- Title and subtitle are one line each and end in an ellipsis; the accessible name keeps the full text and a truncated tile shows a tooltip with both (Tooltip and overlay behavior). The chevron column is reserved in every slider row while any slider row has a chevron, so the value texts and the sliders end at the same x.
- Placement: against the button on the side away from the Bar's screen edge, slid inside the output with the shell edge margin of 8 dp ([[Popup]]). Height is the content, at most 60 percent of the output; beyond it the panel scrolls under the scrollbar rule ([[ADR-0003 Scrollbar rule]]).
- The "Performance" segment is absent on a machine that does not list it; the row then has two segments sharing the width.

## Behavior

- Pointer: a press on the button toggles the panel; an outside press closes it and is consumed ([[Popup]]); hover opens nothing. A press on a tile body toggles it. A press on a chevron region, a secondary click on a tile that has details, or a long press (touch) opens its details. A press on a segment selects it. The sliders follow [[Slider]] (wheel changes nothing); the mute button toggles mute. Dragging sends at most 20 values a second and the final value on release.
- Keyboard: the button is one Tab stop (Shortcut Mode as in [[Keyboard Navigation]]). Enter or Space opens the panel with focus on the first enabled tile (else the first enabled control). Inside the panel: the tile grid is one Tab stop with roving focus; Left, Right, Up and Down move to the neighbor tile without wrapping (Up or Down from a tile moves to the nearest tile of the next row), Home and End to the first and last; disabled tiles are skipped. Space or Enter toggles the focused tile; Shift+Enter opens the details of a tile that has them and does nothing on one that has none. The chevron is not a Tab stop: the tile is the one stop, so a Bar button, a grid, a profile row and up to three slider-row controls make the whole order, and the chevron is still a `button` node for assistive technology. Why: a second stop per tile would double the Tab count for a rarely used action, and the APG grid pattern keeps one stop for a grid. The power profile row is one stop on the selected segment; Left and Right move and select ([[Segmented Button]]). Sliders: Left, Right, Down, Up change by 1 percent, Page Up and Page Down by 10 percent, Home and End to the ends ([[Slider]]); Shift+Enter on the volume mute button or slider opens [[Audio Outputs]]. Tab and Shift+Tab cycle the stops without leaving the panel; Escape closes it and focus returns to the button.
- Toggle flow (the tile reflects the service, not the press): a press sends one request, the tile goes pending, and the tile changes only when the service reports the new state. Failure or no answer within 5 s returns the tile to the reported state, logs one warning and queues one polite announcement ("Could not turn on Wi-Fi").
- Details: the chevron closes the panel and opens the details popup against the same button (one popup at a time, [[Popup]]); Escape in it closes it and focus returns to the button. A tile shows a chevron only when its details popup exists in the shell: the Wi-Fi chevron stays absent until the [[Network Module]] has one #needs-verification-as-design-choice.
- Services and writes (read-only introspection on the owner's session, 2026-12-07, no method called; nothing in code yet):
  - Wi-Fi: NetworkManager `WirelessEnabled` (writable) and `WirelessHardwareEnabled` (read-only; false means a hardware switch). Bluetooth: the BlueZ adapter `Powered` #needs-verification (BlueZ was not running on the machine used).
  - Power profile: `org.freedesktop.UPower.PowerProfiles` at `/org/freedesktop/UPower/PowerProfiles`, property `ActiveProfile` (`power-saver`, `balanced`, `performance`, writable), `Profiles` (the listed ones), `PerformanceDegraded` (`lap-detected`, `high-operating-temperature` or empty: the row subtitle says "Performance reduced", with the reason for the two known values and no reason for another). The module changes `ActiveProfile` only and calls no `HoldProfile`. Source: the daemon's D-Bus interface XML (Sources). Authorization by the system may refuse the write: that is the Failure path #needs-verification.
  - Night Light: the compositor interface `org.kde.KWin.NightLight` has `available`, `enabled`, `running`, `inhibited`, `currentTemperature` as read-only properties and the methods `inhibit` and `uninhibit`. The tile is on when `enabled` and not `inhibited`; pressing it off calls `inhibit` once and keeps the cookie, on calls `uninhibit` with that cookie; the module never writes `enabled` and never changes the schedule. The pause ends when the module's bus connection closes #needs-verification.
  - Brightness: the power management service `org.kde.Solid.PowerManagement` at `/org/kde/Solid/PowerManagement/Actions/BrightnessControl` (`brightness`, `brightnessMax`, `knownSafeBrightnessMin`, `setBrightnessSilent`, signal `brightnessChanged`), the source the Brightness OSD module already follows. The slider never writes below `knownSafeBrightnessMin`; it writes with `setBrightnessSilent` so the Brightness OSD does not pop over the panel #needs-verification.
  - Volume and mute: the shell's audio port, as the [[Audio Module]]; the slider ends at 100 percent.
  - Airplane mode: on switches off Wi-Fi and Bluetooth (and mobile broadband, `WwanEnabled` #needs-verification) and remembers in memory which were on; off turns those back on (Wi-Fi and Bluetooth when the shell restarted meanwhile). The tile is on only while every radio the module can switch is off, so it follows changes made elsewhere. A radio held off by a hardware switch stays off and the subtitle says so.
- Data: the module reads radio state, the connected network name, the Bluetooth device alias, power profile, volume, brightness and Night Light state, in memory, only to draw them. The status cluster subscribes to network, sound and battery all the time; the other services are read when the panel opens and watched only while it is open. It stores nothing, writes no file, uses no network, starts no Wi-Fi scan and no Bluetooth discovery, and writes network names and device names to no log.

## Tooltip and overlay behavior

The button has the one tooltip `Quick settings`, equal to its name ([[ADR-0004 Tooltip rule]]): 500 ms hover delay, at once on keyboard focus, none while the panel is open. A chevron region and a chevron button have a tooltip equal to their name ("Wi-Fi details"). A tile whose title or subtitle is truncated has a tooltip with the full title and subtitle; a tile that fits has none, and no group has one. The panel is a non-modal [[Popup]] with a keyboard grab, closed by an outside press, Escape, or opening a details popup; focus moves in on open and returns to the button on close.

## Motion

The panel opens with the shell fade (200 ms, no slide) and closes at once ([[ADR-0027 Shell popup and tooltip fade]]). Tile fill and layers change in `short3` 150 ms ([[Motion]]); the pending state has no spinner. Reduced motion: no fades, every change in one frame.

## Accessibility

- Button: role `button`, name `Quick settings`, description the status in words ("Wi-Fi Home-WiFi, volume 40 percent, battery 82 percent"), `expanded` false or true, popup kind dialog (`haspopup` is a request if the engine lacks it #needs-verification). The glyphs are decorative and hidden.
- Panel: role `dialog` named `Quick settings`. The tile grid is a `group` named `Quick settings tiles`; a `grid` role is requested in [[UXREQ-004 Accessibility roles]] (approved, not confirmed built). Each toggle tile is a `switch` with `checked`, name its title ("Wi-Fi"), description its subtitle ("Connected to Home-WiFi"), `busy` while pending, `disabled` when disabled; a screen reader says "Wi-Fi, switch, on, Connected to Home-WiFi". The chevron is a sibling `button` after its switch, named "Wi-Fi details", never a child of the switch.
- Power profile: a `group` named `Power profile` (a `radiogroup` once UXREQ-004 lands) with `radio` items named `Power saver`, `Balanced`, `Performance`, one `checked`. Sliders: role `slider` named `Volume` and `Brightness` with value, min, max and value text ("40 percent"); mute `button` `Mute` or `Unmute`; the brightness glyph is hidden.
- Announcements ([[14 Accessibility Basics#Announcements and live regions|Accessibility Announcements]]): after a state the user asked for is confirmed, one polite "Wi-Fi on", "Airplane mode off", "Power profile: Balanced"; a failure, one polite "Could not turn on Wi-Fi". Nothing for changes made elsewhere, none assertive, none for slider values (the slider's own value text is read).
- Contrast: text at least 4.5 to 1 and glyphs, rings and slider parts at least 3 to 1 on `surface_container`, the tile fills and the Bar surface. Targets at least 24 by 24 dp. A tile's state is also in its subtitle and the Wi-Fi, Bluetooth and Airplane icons change shape (WCAG 2.2 SC 1.4.1).

## Dark and light

Roles only, no literal color; the mode follows the system ([[Theme Following the System]], [[ADR-0005 Theme follows the system]]). The criteria run in Light, Dark and High_Contrast.

## Defaults

| Setting | Default |
|---|---|
| `Tiles` | `Wifi, Bluetooth, Power_Profile` (`Airplane`, `Night_Light` opt-in) |
| `Sliders` | `Volume, Brightness` |
| `Icon` | empty: the status cluster |
| Absent service or hardware | item hidden; module hidden when nothing is left |
| Stored data | none; no network use; no scan, no discovery |
| Initial focus in the panel | first enabled tile |
| Do Not Disturb | not offered (notifications are mirror only) |

## Acceptance criteria

- [ ] AC-QSM-1 (geometry check): the button is 32, 24, 24 dp high with 16 dp status glyphs (20, 18, 18 for a fixed `Icon`); the panel is 384, 336, 300 dp wide; tiles are 56, 48, 44 dp high, profile row 64, 56, 50, slider rows 40, 32, 28; paddings, gaps and fonts equal the Dimensions table at each density; every hit area is at least 24 by 24 dp. Pass: bounds equal.
- [ ] AC-QSM-2 (AT tree assertion, button): role `button`, name `Quick settings`, `expanded` false then true, a description naming the states, a tooltip equal to the name, glyph children hidden. Pass: equality in each state.
- [ ] AC-QSM-3 (scripted input, absent services): with fake services absent one at a time, the matching tile or slider is not built, the grid closes up and no node is left; with all absent the module root has `Visible` false, width 0 and no tree node; a disabled tile exists only for the cases in the item table. Pass: tree, geometry and states equal.
- [ ] AC-QSM-4 (scripted input, keys): `Tiles` of `Power_Profile, Wifi` orders the panel so; an unknown name logs one warning and is ignored; an empty `Tiles` or `Sliders` shows none of that kind; `Airplane` and `Night_Light` show only when listed and available; the default shows Wi-Fi, Bluetooth, profile, Volume, Brightness. Pass: shown order and log count equal.
- [ ] AC-QSM-5 (scripted input, toggle flow): a press on Wi-Fi sends one `WirelessEnabled` write, the tile is pending (`busy`, "Turning on") and a second press does nothing; the confirmation turns it on and queues one polite "Wi-Fi on"; with a fake failure or 5 s of silence it returns to the reported state, logs one warning, queues one polite "Could not turn on Wi-Fi" and shows no toast. Pass: call, state and announcement counts equal.
- [ ] AC-QSM-6 (AT tree assertion, tile): each toggle tile is a `switch` with `checked`, the title as name and the subtitle as description; a tile with details is followed by a sibling `button` named "{title} details"; no interactive node is inside a switch; the grid is a `group` named `Quick settings tiles`. Pass: roles, names and order equal.
- [ ] AC-QSM-7 (scripted input, grid keys): Enter or Space on the button opens the panel with focus on the first enabled tile; the grid is one Tab stop; arrows, Home and End move without wrapping and skip a disabled tile; Space and Enter toggle; Tab and Shift+Tab cycle grid, profile row, volume mute button, volume slider, brightness slider; Escape closes the panel and focus is the button. Pass: focus owner after each key.
- [ ] AC-QSM-8 (scripted input, details): the chevron press, Shift+Enter, a secondary click and a long press on a tile with details close the panel and open its details popup against the button, one popup at a time; Shift+Enter on a tile without details does nothing; a tile whose details popup does not exist has no chevron; Escape returns focus to the button. Pass: popup count, chevron presence and focus owner equal.
- [ ] AC-QSM-9 (scripted input, power profile): the segments equal the daemon's `Profiles` (no `Performance` segment when it is not listed); selecting one writes `ActiveProfile` once with the exact string and no `HoldProfile` call; an outside change moves the selection; `PerformanceDegraded` of `lap-detected` shows "Performance reduced" with the reason; the row is one Tab stop and Left and Right move and select; a refused write reverts. Pass: writes, segments and focus equal.
- [ ] AC-QSM-10 (scripted input, sliders): the volume and brightness sliders change by 1 percent on arrows and 10 percent on Page keys, go to the ends on Home and End, send at most 20 values a second while dragging and the final one on release, and ignore the wheel; the brightness value never goes below `knownSafeBrightnessMin`; the value text reads `40 %` and the slider value text `40 percent`. Pass: values, call rate and strings equal.
- [ ] AC-QSM-11 (scripted input, mute): the mute button is `Mute` or `Unmute`, toggles mute once per Enter or Space, shows the muted glyph and `on_surface_muted`, and the button cluster follows. Pass: calls, names and glyph equal.
- [ ] AC-QSM-12 (scripted input, Airplane mode): turning it on writes every switchable radio off once and remembers the ones that were on; turning it off restores them (Wi-Fi and Bluetooth with no memory); the tile is on only while every switchable radio is off, also after an outside change; a hardware-blocked radio stays off and the subtitle says so; no file is written. Pass: writes, state and file list equal.
- [ ] AC-QSM-13 (scripted input, Night Light): without the compositor interface no tile; with `available` false no tile; with `enabled` false the tile is disabled and says "Off in settings"; pressing off calls `inhibit` once and on calls `uninhibit` with the same cookie; the module never writes `enabled`; another application's inhibition makes the tile disabled with its reason. Pass: calls and states equal.
- [ ] AC-QSM-14 (scripted input, status cluster): the cluster shows network, sound and battery glyphs from the icon tables of their modules; `airplane` replaces the network glyph while Airplane mode is on; with no battery the power profile glyph shows; with no glyph `tune-variant`; `Icon` set shows that glyph alone. Pass: glyph names equal.
- [ ] AC-QSM-15 (static check, data and privacy): the module files open no network connection, write no file, call no Wi-Fi scan and no Bluetooth discovery, send no `HoldProfile`, and log no network or device name; the non-glyph services are read on open and unsubscribed on close. Pass: zero matches; subscription count 0 while closed.
- [ ] AC-QSM-16 (static check, no Do Not Disturb): the module has no Do Not Disturb tile, key or code and calls nothing on `org.freedesktop.Notifications`. Pass: zero matches.
- [ ] AC-QSM-17 (pixel check, state cue): a grayscale render of every tile in on, off and disabled shows the state in the subtitle words, and the Wi-Fi, Bluetooth and Airplane icons differ in shape. Pass: renders differ.
- [ ] AC-QSM-18 (scripted input, tooltip and announcements): hover for 500 ms shows `Quick settings`; none while open; a chevron shows "{title} details"; a truncated tile shows full title and subtitle and a fitting tile none; no group has one; announcements are polite, once per confirmed user action, none for outside changes or slider values. Pass: tooltip text, count and queue equal.
- [ ] AC-QSM-19 (geometry check, placement): the panel opens against the button away from the Bar's screen edge, inside the output with an 8 dp margin, flips under a bottom Bar, and is at most 60 percent of the output height with a scroll beyond it. Pass: rectangles inside and height at or below the limit.
- [ ] AC-QSM-20 (contrast script): title and value text at least 4.5 to 1, glyphs, focus ring and slider parts at least 3 to 1, on `surface_container` and on the tile fills, in Light, Dark and High_Contrast; reduced motion opens the panel within one frame. Pass: ratios at or above limits; frame count 1.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-shell | none (read at `origin/main` of the tess-shell checkout: no module named Quick, Settings, Bluetooth or Airplane in `src/tess_shell/shipped/`; `git grep` for `WirelessEnabled`, `org.bluez`, `NightLight`, `rfkill`, `setBrightness` in `src` and `docs` finds nothing; the only profile code is the read-only `ActiveProfile` in `tess-shell:src/tess_shell/shipped/Battery/Battery_Module.py`) | absent. Parts exist: `Toggle/Toggle_Module.tdl` and `Slider/Slider_Module.tdl` (see [[Switch]], [[Slider]] status), the named popup `Audio_Outputs/Audio_Outputs_Module.tdl`, the audio port with `set_volume` and `toggle_mute` (`tess-shell:src/tess_shell/services/api.py`), and the brightness read of `tess-shell:src/tess_shell/shipped/Brightness_OSD/Brightness_OSD_Module.py`. No Segmented Button in tess-shell. Nothing run |
| shell vault (`Tesserae Shell`) | `Tesserae Shell/40 Specifications/Modules/` on `origin/main` | absent: no quick settings note among the module notes (a file-name search for quick, bright, power, bluetooth, night, airplane and rfkill finds only the Audio, Volume OSD and Power Menu pages); the page owns the design and the keys `Tiles`, `Sliders`, `Icon` once written |
| tess-ui | none | absent: a file-name search of `github/main` for quick, bluetooth, night, airplane, power_profile and rfkill finds nothing; not applicable as a shell module |
| tre | none | not applicable |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| The element exists though MD3 has no quick settings panel | a desktop shell needs one control point for radios, sound and brightness | [[ADR-0001 MD3 role names are the specification vocabulary]] |
| Tiles, rows and panel sizes by density; button 32, 24, 24 dp | desktop density and the shell's Bar item sizes | [[ADR-0029 Desktop density and type scale]], [[ADR-0024 Shell tray and task item sizes]] |
| The slider shows no value bubble; the value is the adjacent text | the text is always visible, a bubble would repeat it | [[ADR-0004 Tooltip rule]] |
| The chevron is not a Tab stop; Shift+Enter opens details | one stop per tile; the node stays reachable for assistive technology | [[Keyboard Navigation]] |
| Details popup replaces the panel instead of nesting | one popup at a time | [[Popup]] |

## Sources

- power-profiles-daemon D-Bus interface (`ActiveProfile`, `Profiles`, `PerformanceDegraded`, `HoldProfile`, bus name `org.freedesktop.UPower.PowerProfiles`): https://gitlab.freedesktop.org/upower/power-profiles-daemon/-/raw/main/src/org.freedesktop.UPower.PowerProfiles.xml.in and the project README https://gitlab.freedesktop.org/upower/power-profiles-daemon/-/raw/main/README.md. Read 2026-12-07; `performance` is listed only on some systems (README).
- Read-only introspection on the owner's session, 2026-12-07 (no method called): `org.kde.KWin.NightLight`, `org.kde.Solid.PowerManagement.Actions.BrightnessControl`, the NetworkManager manager object and the power profile object. BlueZ could not be introspected (service not running).
- NetworkManager D-Bus API: https://networkmanager.dev/docs/api/latest/gdbus-org.freedesktop.NetworkManager.html #needs-verification (not read). BlueZ adapter API (`Powered`): https://git.kernel.org/pub/scm/bluetooth/bluez.git/tree/doc/org.bluez.Adapter.rst #needs-verification (not read).
- [[Switch]], [[Toggle]], [[Slider]], [[Segmented Button]], [[Popup]], [[Tooltip]], [[Tray Item]], [[Audio Module]], [[Network Module]], [[Battery Module]], [[Power Menu Module]], [[Notification Mirror Module]].
- WAI-ARIA Authoring Practices: [switch](https://www.w3.org/WAI/ARIA/apg/patterns/switch/), [slider](https://www.w3.org/WAI/ARIA/apg/patterns/slider/), [radio group](https://www.w3.org/WAI/ARIA/apg/patterns/radio/), [grid](https://www.w3.org/WAI/ARIA/apg/patterns/grid/). WCAG 2.2 SC 1.4.1, 1.4.3, 1.4.11, 2.1.2, 2.5.8, 4.1.3: https://www.w3.org/TR/WCAG22/.
