---
title: Power Menu Module
type: component
status: draft
owner: phil
created: 2026-12-07
updated: 2026-12-07
tags: [component, module, bar, session, menu]
related: ["[[Bar]]", "[[Icon Button]]", "[[Menu]]", "[[Menu Item]]", "[[Menu Bar]]", "[[Popup]]", "[[Run Button]]", "[[Confirm Popup]]", "[[Dialog]]", "[[Button]]", "[[Tooltip]]", "[[Battery Module]]", "[[Tray Module]]", "[[Keyboard Navigation]]", "[[State Layers]]", "[[Focus Ring]]", "[[Iconography]]", "[[Spacing and Density]]", "[[Colour Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[14 Accessibility Basics]]"]
depends_on: ["[[Bar]]", "[[Menu]]", "[[Run Button]]", "[[ADR-0029 Desktop density and type scale]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0027 Shell popup and tooltip fade]]"]
---

# Power Menu Module

> [!info] Summary
> The Power Menu Module is the session button of the shell [[Bar]]: one power icon that opens a [[Menu]] with Lock, Log out, Suspend, Restart and Shut down, and Hibernate when a project lists it and the machine can; the actions in `Confirm` (by default Log_Out, Hibernate, Restart and Shut_Down) ask first, in place, as the [[Run Button]] does. No Material Design 3 counterpart (Tesserae-specific; nearest pattern: an [[Icon Button]] that opens a menu). The shell vault note of the module design owns the TDL keys; this note owns the UX behavior and the acceptance criteria. Status in code: see the section near the end.

## Purpose

Give the user one always-findable place to leave the session, lock the screen or put the machine to sleep, with a guard against a stray press for the actions that cannot be undone. The module is a thin front for the system's session service; it does not own the machine's state.

## When to use and not

- Use when: a Bar needs session and power commands for a person at the machine.
- Do not use when: a single fixed command is wanted (use a [[Run Button]]); the choice is among arbitrary commands ([[Menu]]); the user must see unsaved documents or inhibitors (that is the session manager's job, see Behaviour).
- The module never hides: a Bar that carries it always shows it, so the way out of the session is never missing.

## Anatomy

1. Button: an icon-only [[Icon Button]] (standard variant) in the Bar, icon from the key `Icon` (default `mdi:power`), role `button`, carries the tooltip.
2. Menu: a [[Menu]] popup opened by the button, entries in the order below.
3. Entry: [[Menu Item]] with a leading icon, the label and an underlined mnemonic letter. Divider between the three groups.
4. Confirmation: in the same popup, replacing the entries: the question, a Cancel button and the action button (see Behaviour).

| Entry | Action name | Icon | Mnemonic | Asks by default (`Confirm`) | Availability source |
|---|---|---|---|---|---|
| Lock | `Lock` | `mdi:lock` | L | no | session lock request |
| Log out | `Log_Out` | `mdi:logout` | o | yes | session manager |
| Suspend | `Suspend` | `mdi:sleep` | S | no | `CanSuspend` |
| Hibernate | `Hibernate` | `mdi:power-sleep` | H | yes | `CanHibernate` |
| Restart | `Restart` | `mdi:restart` | R | yes | `CanReboot` |
| Shut down | `Shut_Down` | `mdi:power` | d | yes | `CanPowerOff` |

Groups: Lock and Log out; Suspend and Hibernate; Restart and Shut down. A divider sits where the group changes between two consecutive shown entries. Every mnemonic letter is a letter of its label and is underlined there (`Lock`, `Log out`, `Suspend`, `Hibernate`, `Restart`, `Shut down`); the letters are unique in the menu.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Default | Default | Lock, Log_Out, Suspend, Restart, Shut_Down; Hibernate is opt-in |
| Reduced | A project that wants fewer entries | `Actions` lists the names to show |
| With Hibernate | A machine that hibernates | `Actions` also lists `Hibernate` |

Keys (TDL style, stable; the shell vault note `Tesserae Shell/40 Specifications/Modules/Power Menu Module.md` fixes them):
- `Actions`: list of `Lock`, `Log_Out`, `Suspend`, `Restart`, `Shut_Down`, `Hibernate`; default Lock, Log_Out, Suspend, Restart, Shut_Down. The menu follows the order of the list. A name that is not in the set is ignored with one warning in the log; a list that leaves no name falls back to the default with one warning. Listing `Hibernate` never forces it: availability still decides.
- `Confirm`: list of the actions that ask for in-place confirmation; default Log_Out, Hibernate, Restart, Shut_Down. An action in `Actions` and not in `Confirm` runs at once. An empty list means none asks.
- `Confirm_Timeout`: seconds, default 10. An unanswered confirmation cancels itself after that time and the module returns to the closed state (menu closed, focus on the button).
- `Icon`: the icon name of the button, default `mdi:power`.

`Style`, `Name`, `Tooltip` and `Class` are block keys and never param names ([[Run Button]]).

## States

| State | Visual change | Token values |
|---|---|---|
| Rest | icon `on_surface_variant` | [[Icon Button]] standard variant |
| Hover, pressed | state layer in the icon color, 8 and 10 percent | [[State Layers]] |
| Focus (keyboard) | state layer 10 percent plus focus ring | [[Focus Ring]] |
| Menu open | the button keeps its hover look; `expanded` true | [[State Layers]] |
| Disabled | not applicable: the button is never disabled and never hidden | not applicable |
| Entry disabled | label and icon at 38 percent of `on_surface`; skipped by the keys | [[Menu]] |
| Confirming | the popup shows the question, Cancel and the action button; focus on Cancel; ends by itself after `Confirm_Timeout` seconds | [[Run Button]] |
| Service absent | the module and its button stay; every entry is disabled; the button description says `Session service not available` | [[Menu]] |

The icon is the one named by `Icon` (default `mdi:power`) in every state, at every density, open or closed, confirming or not; nothing in the module changes the glyph or colors it by state (an icon that changed with state would be a second cue to learn).

## Tokens used

[[Colour Roles]]: icon `on_surface_variant`; menu container `surface_container`; labels `on_surface`; the confirm action button is a filled [[Button]] (`primary`, `on_primary`) as in [[Confirm Popup]]. Type: the Menu entry roles of the density ([[Typography]], [[ADR-0029 Desktop density and type scale]]). Shape `shape.full` for the button, `shape.extra_small` for the menu ([[Shape]]); elevation `elevation.level2` for the menu ([[Elevation]]); motion per [[ADR-0027 Shell popup and tooltip fade]].

## Sizing and density

| Level | Button | Icon | Entry height | Entry icon | Entry padding x | Gap icon to label |
|---|---|---|---|---|---|---|
| default | 40 | 24 | 40 | 24 | 12 | 8 |
| compact | 32 | 20 | 32 | 20 | 8 | 8 |
| dense | 28 | 18 | 28 | 18 | 4 | 4 |

The popup follows the density of its opener, the Bar ([[ADR-0029 Desktop density and type scale]]). The button hit area is the container, at least 24 by 24 dp, 48 dp in a touch context ([[Spacing and Density]]). The popup is at least 112 dp wide ([[Menu]]); the confirmation keeps the width of the menu it replaces.

## Dimensions and defaults

The button takes the standard [[Icon Button]] values and the entries the [[Menu]] values, so the module adds no size of its own. The confirmation row is a design choice #needs-verification-as-design-choice.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| button | height | `density.icon_button_container` | 40 | 32 | 28 | [[Icon Button]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| button | min width | `density.icon_button_container` | 40 | 32 | 28 | [[Icon Button]] (width equals height) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width); tre: n/a: element absent in tre |
| button | min height | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], WCAG 2.2 SC 2.5.8 | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Height); tre: n/a: element absent in tre |
| button | padding | `space.*` | 8 8 8 8 | 6 6 6 6 | 4 4 4 4 | [[Icon Button]], design choice, [[ADR-0002 Desktop density levels and target sizes]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding); tre: n/a: element absent in tre |
| button | margin | - | N/A: the Bar places its modules and sets the outer space | N/A: as in Default | N/A: as in Default | [[Bar]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Margin); tre: n/a: element absent in tre |
| button | gap | - | N/A: the button holds one icon and no label | N/A: as in Default | N/A: as in Default | [[Icon Button]] Anatomy | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: the element has one child; tre: n/a: element absent in tre |
| button | border width | - | 0 | 0 | 0 | [[Icon Button]] (standard variant draws no border) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Width); tre: n/a: element absent in tre |
| button | border color | - | N/A: the standard variant draws no border | N/A: as in Default | N/A: as in Default | [[Icon Button]] Variants | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Color); tre: n/a: element absent in tre |
| button | corner radius | `shape.full` | 20 | 16 | 14 | [[Shape]] (half the height), [[Icon Button]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius); tre: n/a: element absent in tre |
| button | font | - | N/A: the button shows no text; the name is only the tooltip and accessible name | N/A: as in Default | N/A: as in Default | [[Icon Button]] Anatomy | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: the element shows no text; tre: n/a: element absent in tre |
| button | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[Iconography]], [[Icon Button]], [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height of the SVG block); tre: n/a: element absent in tre |
| button | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation percentage); tre: n/a: element absent in tre |
| menu | min width | - | 112 | 112 | 112 | [[Menu]] (Material Web `_menu.scss`) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Width in the Popup Style); tre: n/a: element absent in tre |
| menu | padding | `space.3`, `space.2` | 8 0 8 0 | 4 0 4 0 | 4 0 4 0 | [[Menu]], design choice, proposed ADR: menu container padding per density | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding in the Popup Style); tre: n/a: element absent in tre |
| menu | margin | - | N/A: the Popup gap places the menu against the button | N/A: as in Default | N/A: as in Default | [[Popup]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Margin); tre: n/a: element absent in tre |
| menu | gap | - | N/A: entries stack with no gap; each carries its own height | N/A: as in Default | N/A: as in Default | [[Menu]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| menu | border width | - | 0 | 0 | 0 | [[Menu]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Width in the Popup Style); tre: n/a: element absent in tre |
| menu | border color | - | N/A: the container draws no border; the shadow separates it | N/A: as in Default | N/A: as in Default | [[Menu]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Border_Color in the Popup Style); tre: n/a: element absent in tre |
| menu | corner radius | `shape.extra_small` | 4 | 4 | 4 | [[Shape]], [[Menu]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius in the Popup Style); tre: n/a: element absent in tre |
| menu | elevation | `elevation.level2` | 2 | 2 | 2 | [[Elevation]], [[Menu]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation in the Popup Style); tre: n/a: element absent in tre |
| entry | height | `density.menu_item_height` | 40 | 32 | 28 | [[Spacing and Density]], [[Menu Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| entry | min height | `target.min` | 24 | 24 | 24 | [[Spacing and Density]], WCAG 2.2 SC 2.5.8 | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Min_Height); tre: n/a: element absent in tre |
| entry | padding | `density.row_padding_x` | 0 12 0 12 | 0 8 0 8 | 0 4 0 4 | [[Spacing and Density]], [[Menu Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Padding); tre: n/a: element absent in tre |
| entry | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]], [[Menu Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| entry | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (dense is `title_dense`) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Font_Size, Font_Weight, Line_Height); tre: n/a: element absent in tre |
| entry | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[Iconography]], [[Menu Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Width, Height of the SVG block); tre: n/a: element absent in tre |
| confirmation buttons | height | `density.control_height` | 40 | 32 | 28 | [[Spacing and Density]], [[Confirm Popup]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Height); tre: n/a: element absent in tre |
| confirmation row | gap | `space.2` | 8 | 8 | 4 | [[Spacing and Density]], design choice, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |

## Layout and overflow

- The button is one square item in the Bar; it never shows a label. In a Bar slot too narrow for the container the Bar clips; the module does not shrink below 24 by 24 dp.
- The menu is one column, content-sized between 112 and 280 dp ([[Menu]]); labels are short and do not wrap; a longer translation ends in an ellipsis and the accessible name keeps the full label. Six entries never scroll at any density; the Menu scroll rule applies if a project font makes the menu taller than the output.
- Placement: against the button rectangle with the Popup gap, on the side away from the screen edge the Bar is on (below a top Bar, above a bottom Bar), slid to stay inside the output ([[Popup]]).
- The confirmation replaces the entries in the same popup, same anchor and width; the popup grows only in height.

## Behaviour

- Pointer: a press on the button opens the menu; a second press closes it. Hover opens nothing. A press on an action that is not in `Confirm` (by default Lock and Suspend) runs it at once and closes the menu. A press on an action that is in `Confirm` (by default Log out, Hibernate, Restart and Shut down) shows the confirmation and runs nothing. A press outside closes the menu and is consumed ([[Popup]]).
- Keyboard: the button is a Tab stop (or reached by Shortcut Mode); Enter and Space open the menu with the first enabled entry highlighted. Down, Up, Home and End move over the enabled entries and wrap ([[Menu]]). A mnemonic letter (L, o, S, H, R, d, case-insensitive; each is a letter of its label and underlined there) runs its entry as Enter would, so a confirmed action shows its confirmation; a disabled entry's letter does nothing. Mnemonics replace the first-letter typeahead of the Menu in this menu, so each letter is unique. Escape closes the menu and focus returns to the button. Tab closes the menu.
- Confirmation (in place, as the [[Run Button]] with `Confirm` true; this is not a modal [[Dialog]]): the popup shows the question `<Action>?`, a Cancel button and the action button labeled with the action name. Initial focus is on Cancel, not on the action button ([[Dialog]] rule for a destructive step). Enter or Space on Cancel cancels. To confirm, the user moves to the action button on purpose (Tab, Shift+Tab, Left or Right) and presses Enter or Space there; one press on Enter right after the confirmation shows therefore never runs the action. Escape, Cancel and a press outside cancel: nothing runs, the menu closes and focus returns to the module button. The action button runs the action once, closes the menu and returns focus to the button; a second press runs nothing. No countdown is shown.
- Confirm_Timeout: an unanswered confirmation cancels itself `Confirm_Timeout` seconds (default 10) after it showed: nothing runs, the menu closes, focus returns to the button (the closed state) and one polite announcement `Canceled: Shut down` (the action's name) is made #needs-verification-as-design-choice. The timer counts from the moment the confirmation shows.
- Availability: when the menu opens, the module asks the session service for each action (`CanPowerOff`, `CanReboot`, `CanSuspend`, `CanHibernate`) and reads the answer: `yes` and `challenge` enable the entry (`challenge` means the system may ask for authentication when it runs); `no` shows the entry disabled; `na` hides Hibernate and disables the others. The query runs on each open, not on a timer. Source: https://www.freedesktop.org/software/systemd/man/latest/org.freedesktop.login1.html. Lock and Log out are enabled while the session service answers; their mechanism is the project's #needs-verification.
- Unsaved work: the module does not know about unsaved documents and shows no such warning. Applications and the session manager (and the inhibitors they hold with the system) warn or delay; the module only asks the service and reports a refusal.
- Failure: when the service refuses or the call fails, the menu closes, one warning goes to the log and one polite announcement says `Could not <action>`; no modal and no toast #needs-verification-as-design-choice.
- Touch: a tap opens the menu and runs an entry as a press; the entries are at least 24 dp high and 48 dp in a touch context.

## Tooltip and overlay behaviour

The button has the one tooltip, `Power`, equal to its accessible name ([[ADR-0004 Tooltip rule]]): 500 ms hover delay, at once on keyboard focus, dismissed on press. While the menu is open no tooltip shows. Entries show no tooltip ([[Menu Item]]). The menu is a non-modal [[Popup]] with a keyboard grab, closed by outside press, Escape or a pick; the confirmation is inside that popup, never a second layer.

## Motion

The popup opens with the shell fade (default 200 ms, no slide) and closes at once ([[ADR-0027 Shell popup and tooltip fade]]); switching from entries to the confirmation is one frame, no animation. Reduced motion: instant open and close.

## Accessibility

- Button: role `button`, name `Power`, `expanded` false or true, popup kind menu (`haspopup` is a request if the engine lacks it #needs-verification). The icon is decorative and hidden from assistive technology.
- Menu: role `menu` named `Power`; entries `menuitem`, each with a name equal to its label; disabled entries expose `disabled`; dividers are `separator`. The mnemonic is exposed as the entry's access key and the underline is not the only cue ([[Menu Bar]]).
- Confirmation: role today `group` named `Confirm: Shut down` (the action's name); a candidate role `alertdialog` is a request to tre, not a promise. On showing it, focus is on the `Cancel` button and one polite announcement `Confirm: Shut down` is made; the question text is the group's description; the buttons are `button` named `Cancel` and the action name. When `Confirm_Timeout` ends it, one polite announcement `Canceled: Shut down` is made.
- Keys: as Behaviour; focus never leaves the popup until it closes and then returns to the button (WCAG 2.2 SC 2.4.3, 2.1.2).
- Contrast: label and icons at least 4.5 to 1 and non-text at least 3 to 1 on `surface_container` and on the highlighted entry; disabled entries are exempt but stay distinguishable by more than color ([[Colour Roles]]).
- Targets: at least 24 by 24 dp (WCAG 2.2 SC 2.5.8).

## Dark and light

All colors are roles and follow the scheme ([[Theme Following the System]]); the module sets no literal color. The acceptance criteria on contrast hold in Light, Dark and High_Contrast.

## Defaults

| Setting | Default |
|---|---|
| `Actions` | Lock, Log_Out, Suspend, Restart, Shut_Down (Hibernate is opt-in and still needs availability) |
| `Confirm` | Log_Out, Hibernate, Restart, Shut_Down |
| `Confirm_Timeout` | 10 seconds |
| `Icon` | `mdi:power`, every state |
| Initial focus in the confirmation | Cancel |
| Tooltip and name | `Power` |

## Acceptance criteria

- [ ] AC-PWM-1 (AT tree assertion, button): the button has role `button`, name `Power`, `expanded` false and then true while the menu is open, a tooltip equal to its name and a hidden icon child. Pass: property equality in each state.
- [ ] AC-PWM-2 (geometry check): the button is 40, 32 and 28 dp high with a 24, 20 and 18 dp icon at default, compact and dense, at least 24 by 24 dp; the menu entries are 40, 32 and 28 dp high at the opener's density. Pass: bounds equal.
- [ ] AC-PWM-3 (scripted input, keyboard): Enter and separately Space on the focused button open the menu with the first enabled entry highlighted; Down, Up, Home and End move over enabled entries and wrap; Escape closes it and focus is the button; hover alone opens nothing. Pass: highlighted id and focus owner after each key.
- [ ] AC-PWM-4 (AT tree assertion, menu): the menu has role `menu` named `Power`; with the default `Actions` the entries are `menuitem`s named Lock, Log out, Suspend, Restart, Shut down in that order, with dividers between the three groups; disabled entries expose `disabled`. Pass: ordered names and roles equal.
- [ ] AC-PWM-5 (scripted input, immediate actions): with the default `Confirm`, activating Lock or Suspend calls its service method once and closes the menu with no confirmation; with `Confirm` of `[Lock]` Lock asks and Log_Out runs at once; with `Confirm` empty none asks. Pass: call count 1 and confirmation node present or absent as set.
- [ ] AC-PWM-6 (scripted input, in-place confirmation): with the default `Confirm`, activating Log out, Hibernate, Restart or Shut down calls nothing and shows the confirmation in the same popup; Enter on Cancel, Escape and an outside press call nothing, close the menu and return focus to the button; Tab (or Right) to the action button then Enter calls the method once and a second press calls nothing; no `dialog` node and no second layer exists. Pass: call count, layer count and focus owner after each step.
- [ ] AC-PWM-7 (AT tree assertion, announcement): showing the confirmation for Shut down queues exactly one polite announcement `Confirm: Shut down`; the confirmation is a node named `Confirm: Shut down` with buttons `Cancel` and `Shut down`. Pass: announcement count and names equal.
- [ ] AC-PWM-8 (scripted input, availability): with a fake service answering `no` for `CanPowerOff` the Shut down entry is disabled and skipped by the arrows; with `challenge` it is enabled; with `Hibernate` in `Actions` and `na` for `CanHibernate` the Hibernate entry is absent; the answers are read again on each open and no timer exists. Pass: entry states after each answer set.
- [ ] AC-PWM-9 (scripted input, service absent): with no session service on the bus the module and its button are present and focusable, every entry is disabled, the description reads `Session service not available` and one warning is logged. Pass: presence, states and log count.
- [ ] AC-PWM-10 (scripted input, Actions): `Actions` of `[Shut_Down, Lock]` shows Shut down then Lock; the default shows Lock, Log out, Suspend, Restart, Shut down and no Hibernate; `Actions` with `Hibernate` added shows it only when `CanHibernate` is not `na`; an unknown name is ignored with one warning; an empty result falls back to the default with one warning. Pass: shown names and log count.
- [ ] AC-PWM-11 (scripted input, mnemonics): with the menu open L, o, S, H, R and d each activate Lock, Log out, Suspend, Hibernate, Restart and Shut down (the actions in `Confirm` show the confirmation); a disabled entry's letter does nothing; each letter is a letter of its label, underlined there, and unique in the shown set; each is exposed as the entry's access key. Pass: call and confirmation state after each letter.
- [ ] AC-PWM-12 (review, unsaved work): the module code contains no check for unsaved documents, no inhibitor listing and no warning text about them; it only asks the service and runs the action. Pass: reviewer finds none.
- [ ] AC-PWM-13 (static check, never hidden, same icon): the module root has no `Visible` condition, no `Enabled` condition and no state-dependent icon name; the icon is the value of `Icon` (default `mdi:power`) in rest, open, confirming and with every entry disabled. Pass: the rendered icon equals in all four.
- [ ] AC-PWM-14 (contrast script): entry labels on `surface_container` and on the highlighted entry are at least 4.5 to 1, the button icon on the Bar surface at least 3 to 1, in Light, Dark and High_Contrast. Pass: ratios at or above the limit.
- [ ] AC-PWM-15 (geometry check, placement): the menu opens against the button on the side away from the Bar's screen edge and its rectangle is inside the output; the confirmation has the width of the menu. Pass: rectangles inside and widths equal.
- [ ] AC-PWM-16 (scripted input, failure): a fake service call that fails closes the menu, logs one warning, queues one polite announcement `Could not shut down` and opens no modal and no toast. Pass: counts equal.
- [ ] AC-PWM-17 (scripted input, tooltip): hover for 500 ms shows the tooltip `Power`; focus by Tab shows it at once; while the menu is open none shows; no entry has a tooltip. Pass: tooltip count and text.
- [ ] AC-PWM-18 (scripted input, Confirm_Timeout): with the default `Confirm_Timeout` of 10 and a fake clock, a confirmation left alone for 9.9 s is still shown and at 10 s it is gone: nothing is called, the menu is closed, focus is the button, and one polite announcement `Canceled: Shut down` is queued; with `Confirm_Timeout` 3 it ends at 3 s; a press on the action button before the end runs the action and no cancel announcement follows. Pass: state, call count and announcement count at each time.
- [ ] AC-PWM-19 (scripted input, default focus on Cancel): for each action in `Confirm`, the focused node one frame after the confirmation shows is `Cancel`, not the action button; Enter on it runs nothing and cancels. Pass: focused node id and call count.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-shell | none (read at `origin/main` of the tess-shell checkout: no module named Power, Session or Logout in `src/tess_shell/shipped/`; a `git grep` for `login1`, `logind`, `CanPowerOff` and `Power_Menu` in `src` and `docs` finds nothing; `schema/keys.py` has `PowerOff`, `Suspend`, `Hibernate` only as hardware key names) | absent. The in-place confirmation to align with is built in `tess-shell:src/tess_shell/shipped/Run_Button/Run_Button_Module.tdl` (Asking row, focus and keys as in [[Run Button]]); menu rows are `tess-shell:src/tess_shell/shipped/Menu/Menu_Module.tdl` and `MenuItem/MenuItem_Module.tdl`; the icons `power`, `lock`, `logout`, `sleep`, `power-sleep` and `restart` are in `tess-shell:src/tess_shell/shipped/Icons/mdi.json`. Nothing run |
| shell vault (`Tesserae Shell`) | the page `Tesserae Shell/40 Specifications/Modules/Power Menu Module.md` on branch `feat/power-menu-spec` of phil/tess-shell-design (draft, PR 2; reported by the Orchestrator, not read by this note's author) | exists as a draft and owns the module design and the TDL keys `Actions`, `Confirm`, `Confirm_Timeout` and `Icon`; this note is the UX behavior and the acceptance criteria and uses its names (Lock, Log_Out, Suspend, Restart, Shut_Down, Hibernate); before this page no Power or Session note existed among the eleven module notes of the main branch |
| tess-ui | none | absent: a file-name search of `github/main` for power, logind and logout finds nothing; not applicable as a shell module |
| tre | none | not applicable |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| A Bar item that opens a Menu with an in-place confirmation | a shell session control; MD3 has no such element and its dialog is modal | [[ADR-0029 Desktop density and type scale]] |
| Confirmation in the popup instead of a modal [[Dialog]] or the anchored [[Confirm Popup]] | same decision as the [[Run Button]]: no second layer, the keys are unchanged when a real popup replaces it | none (tess-shell decision relayed by bot:Orchestrator, see [[Run Button]]) |

## Sources

- freedesktop logind D-Bus interface (`PowerOff`, `Reboot`, `Suspend`, `Hibernate`, `CanPowerOff`, `CanReboot`, `CanSuspend`, `CanHibernate` and their answers `yes`, `no`, `challenge`, `na`, and the inhibitor and authentication notes): https://www.freedesktop.org/software/systemd/man/latest/org.freedesktop.login1.html. The answer meanings are taken from that page, not run against a service.
- [[Run Button]], [[Confirm Popup]], [[Menu]], [[Menu Item]], [[Menu Bar]], [[Icon Button]], [[Bar]], [[Dialog]].
- WAI-ARIA Authoring Practices menu button pattern: https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/
- WCAG 2.2 SC 2.1.2 No Keyboard Trap, SC 2.4.3 Focus Order, SC 2.5.8 Target Size (Minimum), SC 4.1.3 Status Messages: https://www.w3.org/TR/WCAG22/
