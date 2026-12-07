---
title: Notification Mirror Module
type: component
status: draft
owner: phil
created: 2026-12-07
updated: 2026-12-07
tags: [component, module, bar, notification, popup]
related: ["[[Bar]]", "[[Tray Module]]", "[[Tray Item]]", "[[Battery Module]]", "[[Badge]]", "[[Popup]]", "[[Side Sheet]]", "[[List]]", "[[List Item]]", "[[Button]]", "[[Icon Button]]", "[[Snackbar]]", "[[Banner]]", "[[Tooltip]]", "[[Scrollbar and Scroll Container]]", "[[Empty States]]", "[[Notifications]]", "[[Keyboard Navigation]]", "[[14 Accessibility Basics#Announcements and live regions|Accessibility Announcements]]", "[[Spacing and Density]]", "[[Colour Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[Focus Ring]]", "[[State Layers]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[Deviations from MD3]]"]
depends_on: ["[[ADR-0001 MD3 role names are the specification vocabulary]]", "[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0024 Shell tray and task item sizes]]", "[[ADR-0027 Shell popup and tooltip fade]]", "[[ADR-0029 Desktop density and type scale]]"]
---

# Notification Mirror Module

> [!info] Summary
> The Notification Mirror Module (`Notification_Mirror`) is a Bar entry, a bell with an unread count [[Badge]], that opens a popup listing the notifications the shell has seen, newest first, grouped by application. The shell does not own `org.freedesktop.Notifications`: Plasma keeps it and shows the toasts, so this module only mirrors what passes by. No Material Design 3 counterpart (Tesserae shell module; nearest patterns: MD3 [Badges](https://m3.material.io/components/badges/overview) on an icon, and a list in a [[Popup]]). Status in code: see the section near the end.

## Purpose

Lets the user read, after the toast has gone, what applications said, without the shell taking over the notification service. It is a read-only mirror: no toasts, no do-not-disturb, no actions, no replies.

## When to use and not

- Use when: Plasma (or another server) owns the notification service and the shell Bar should offer a history.
- Do not use when: the shell is the notification server (a different module, not specified: owner decision 2026-12); a message is a toast ([[Snackbar]], [[Notifications]]); a condition persists ([[Banner]]); a machine status is shown ([[Battery Module]]).

## Anatomy

1. Bell button: the Bar entry, icon-button geometry of [[Tray Item]]; glyph `notifications` (key `Icon`), role `button`.
2. Count badge: [[Badge]] large pill over the bell's top end corner; hidden at 0. With an unread critical entry the pill starts with a 12 dp `priority_high` glyph before the digits (shape, not color).
3. Popup: a [[Popup]] flyout opened by the bell, role `dialog`.
4. Header: the title "Notifications" and the text button "Clear list".
5. History list: a [[List]] named "Notification history", scrolling under the fixed header.
6. Group: a header (app icon, app name) and its entries; one group per application.
7. Entry: a three-line [[List Item]]: app icon, summary, body (3 lines, then "Show more"), a meta line with the urgency icon and word and the time, a dismiss icon button.
8. Empty state: the text "No notifications" ([[Empty States]]).

Keys (stable names, fixed with the shell vault): `Max_Entries` (number, default 50: the oldest entry is dropped first), `Icon` (the bell glyph name, default `notifications`), `Show_Body` (BOOL, default true: false keeps only the app and the summary of an entry, the body is not stored, not shown and not expandable) and `Ignore_Apps` (a comma separated string such as "Firefox, Slack", default empty: a notification whose `app_name` equals one of the names exactly, case-sensitively, is neither listed nor counted as unread; module parameters have no list type in tess-shell). Every other value is read from the `Notify` call (`app_name`, `app_icon`, `summary`, `body`, `hints`). `Max_Entries` 50 is the owner's value; the surface of the keys belongs to the shell vault.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Without unread | count 0 | bell only |
| With unread | count above 0 | pill with the count (`99+` above 99) |
| With unread critical | a critical entry arrived since the last open | the pill carries the `priority_high` glyph; color is the same `error` |

## States

State layers from [[State Layers]]: hover 8, focus 10, pressed 10 percent; disabled content 38 percent.

| State | Visual change | Token values |
|---|---|---|
| Bell rest, hover, focus, pressed | glyph `on_surface`; layers in `on_surface`; focus ring | [[Tray Item]], [[Focus Ring]] |
| Popup open | the bell keeps the 10 percent layer; no tooltip | [[Popup]] |
| Entry rest, hover, focus | layers in `on_surface` at 8, 10; focus ring around the entry | [[List Item]] |
| Entry expanded | the whole body shows; the expander reads "Show less" | none |
| Urgency low, normal, critical | icon and word in the meta line: `arrow_downward` "Low", `info` "Normal", `priority_high` "Critical"; critical text and icon in `error` | not by color alone |
| "Clear list" disabled | no entries: label 38 percent, no focus, pointer or key | [[State Layers]] |
| Empty | "No notifications", `body_medium`, `on_surface_variant`, centered | [[Empty States]] |
| Hidden (source absent) | the monitor could not start: `Visible: false`, no space in the [[Bar]], absent from the tree; one warning is logged | as [[Battery Module]] |
| Loading, error | not applicable: the list is built from messages as they pass | not applicable |

## Tokens used

[[Colour Roles]]: popup `surface_container`; text `on_surface`; body, time, group header, empty text `on_surface_variant`; badge `error` with `on_error`; "Critical" `error`; "Clear list" `primary`; divider `outline_variant`. [[Typography]] per Dimensions. [[Shape]]: popup `shape.medium_large`, bell `shape.full`. [[Elevation]]: popup `elevation.level2`. [[Motion]]: popup fade 200 ms. A color change never stands alone (WCAG 2.2 SC 1.4.1).

## Sizing and density

The bell and its icon follow [[ADR-0024 Shell tray and task item sizes]] (32, 24, 24 dp; icon 20, 18, 18). The popup follows the opener's density ([[ADR-0029 Desktop density and type scale]]): header 40, 32, 28 dp; group header 40, 32, 24; entry at least 60, 48, 40 and as tall as its text; width 360, 320, 280. Hit areas are at least 24 by 24 dp (48 by 48 in a touch context). Popup height is its content up to 60 percent of the output height.

## Dimensions and defaults

Popup and entry values are Tesserae choices on [[Popup]] and [[List Item]] #needs-verification-as-design-choice. Badge and button parts keep the values of their own notes.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| bell | height | - | 32 | 24 | 24 | [[ADR-0024 Shell tray and task item sizes]], [[Tray Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| bell | min width | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| bell | min height | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| bell | padding | `space.*` | 6 6 6 6 | 3 3 3 3 | 3 3 3 3 | [[ADR-0024 Shell tray and task item sizes]] (container minus icon, halved) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| bell | corner radius | `shape.full` | 16 | 12 | 12 | [[Shape]] (half the height) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| bell | icon size | - | 20 | 18 | 18 | [[ADR-0024 Shell tray and task item sizes]], [[Iconography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| count badge | height | `md.comp.badge.large.size` | 16 | 16 | 16 | [[Badge]] (one size at every density) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| count badge | margin | - | N/A: placed over the bell corner by anchored offsets, not margin | N/A: as in Default | N/A: as in Default | [[Badge]] Layout and overflow, [[Anchored Placement]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | min width | - | 360 | 320 | 280 | [[Side Sheet]] widths, design choice, proposed ADR: notification mirror popup layout | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | corner radius | `shape.medium_large` | 12 | 12 | 12 | [[Popup]] flyout, [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | elevation | `elevation.level2` | 2 | 2 | 2 | [[Popup]], [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| header | height | `density.control_height` | 40 | 32 | 28 | [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| header | padding | `density.row_padding_x` | 0 12 0 12 | 0 8 0 8 | 0 4 0 4 | [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| header title | font | `title_small` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (`title_dense` at dense) | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| clear button | height | `density.control_height` | 40 | 32 | 28 | [[Button]] (text variant), [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| group header | height | `density.row_height` | 40 | 32 | 24 | [[List]] section header, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| group header | font | `title_small` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[List]] section header, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| entry | min height | - | 60 | 48 | 40 | [[List Item]] (two lines), design choice, proposed ADR: notification mirror popup layout | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| entry | padding | `density.row_padding_x` | 8 12 8 12 | 6 8 6 8 | 2 4 2 4 | [[List Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| entry | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] (icon to text, urgency icon to word) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| app icon | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[List Item]] leading icon, [[Iconography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| urgency icon | icon size | - | 16 | 16 | 16 | [[Iconography]] (inline status icon, as [[Battery Module]]) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| summary | font | `density.font_body` | 16/24/400/0.5 | 14/20/400/0.25 | 13/18/400/0.25 | [[List Item]] headline, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| body | font | `body_medium` | 14/20/400/0.25 | 12/16/400/0.4 | 12/16/400/0.4 | [[List Item]] supporting text, [[Typography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| urgency word, time | font | `label_small` | 11/16/500/0.5 | 11/16/500/0.5 | 11/16/500/0.5 | [[List Item]] trailing text, [[Typography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| dismiss button | height | `density.icon_button_container` | 40 | 32 | 28 | [[Icon Button]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| divider | border width | `md.comp.divider.thickness` | 1 | 1 | 1 | [[List Item]] Layout and overflow (under the header and between groups) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| divider | border color | `outline_variant` | `outline_variant` | `outline_variant` | `outline_variant` | [[List Item]], [[Colour Roles]] (decorative only) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |

## Event source

Choice: a D-Bus monitor. One dedicated session-bus connection calls `org.freedesktop.DBus.Monitoring.BecomeMonitor` with the match rule `type='method_call',interface='org.freedesktop.Notifications',member='Notify'` and nothing else. A monitor only receives copies of messages and sends none; it sees the plain `app_name`, `app_icon`, `summary`, `body` and `hints` (key `urgency`, byte 0, 1, 2; absent or other means normal). The method returns and `NotificationClosed` are not requested.

Why not Plasma's own history: read-only introspection on the owner's session (2026-12-07, `busctl --user introspect`, no method called) shows on the notification object `Notify`, `CloseNotification`, `GetCapabilities`, `GetServerInformation`, `Inhibit`, `UnInhibit`, the property `Inhibited`, the signals `ActionInvoked`, `ActivationToken`, `NotificationClosed`, `NotificationReplied`, and `org.kde.NotificationManager` with `InvokeAction`, `RegisterWatcher`, `UnRegisterWatcher`: no call or property returns past notifications. The history lives inside plasmashell. `RegisterWatcher` is not used: what it changes in Plasma is not known #needs-verification. The monitor also works if another server owns the name.

The shell's bus layer (`tess-shell:src/tess_shell/services/bus.py`) adds signal matches on shared connections and has no `BecomeMonitor`; the monitor needs its own connection. Whether the session bus lets a normal client become a monitor without extra policy needs a real session #needs-verification. The old `eavesdrop` match flag is not used.

## What is lost compared with owning the service

- No do-not-disturb: Plasma's setting is Plasma's; entries still list while it is on.
- No actions, no `default` action, no inline reply: the list is read-only.
- No body markup beyond the subset below; no images or links.
- No history from before the shell started: a monitor sees only new `Notify` calls; the list is in memory and a restart empties it.
- No closed or replaced events: the ids come in the method return, which is not requested, so a notification that replaces another (`replaces_id`) is a second entry, and `NotificationClosed` removes nothing.
- It cannot close Plasma's notification: the module sends no `CloseNotification`.
- Notifications that do not pass through `Notify` (a sandboxed application through the desktop portal, Plasma's own jobs) may be missing #needs-verification.

## Layout and overflow

- The popup has a fixed width and a content height up to 60 percent of the output height; the list scrolls under the fixed header with a visible thumb ([[ADR-0003 Scrollbar rule]], [[Scrollbar and Scroll Container]]). It stays inside the output with the shell edge margin of 8 dp and flips like any [[Popup]].
- Summary: one line with an ellipsis; the full text is in the name and in a tooltip on the truncated text. Body: wraps at word boundaries and keeps the sender's line breaks, at most 3 lines then an ellipsis and "Show more". Meta line: urgency icon and word, then the time at the end. App name: ellipsis.
- Body text: the characters survive; `b`, `i` and `u` show as bold, italic and underline when the text node can draw runs, else as plain text #needs-verification; the entities `&amp;`, `&lt;`, `&gt;`, `&quot;`, `&apos;` are decoded. Stripped: `a` (the link text stays, the address is dropped, nothing is clickable), `img` (the tag goes, its `alt` text stays), every other tag (the tag goes, the text stays) and the image hints. The summary is plain text.
- Group key is `app_name`; an empty one uses the `desktop-entry` hint, else "Other". The app icon is `app_icon` (a name or a file path), else the fallback icon ([[Iconography]]).

## Behaviour

- Pointer: a click on the bell toggles the popup; an outside press closes it and is consumed ([[Popup]]). The dismiss button removes the entry from the shell's list; "Clear list" empties the shell's list. Neither tells Plasma: its tooltip says so ("Clears this list only. Plasma's notifications are not changed").
- Keyboard: the module is one Tab stop in the Bar (reached through Shortcut Mode, [[Keyboard Navigation]]); Enter or Space opens the popup and focus goes to the newest entry (to the popup when empty). Up and Down move between entries across groups (headers are skipped), Home and End to the first and last; Space or Enter toggles "Show more"; Delete removes the focused entry from the list and focus goes to the next entry (the previous when it was last). Tab goes from an entry to its own controls (expander, dismiss), then on; Tab cycles inside the popup. Escape closes the popup and returns focus to the bell.
- Touch: tap acts as a click; targets are 48 dp.
- Unread count: the entries added since the popup was last opened. Opening the popup sets it to 0 at once; an entry arriving while the popup is open is read at once and adds none. The shell start sets 0.
- Order: groups by their newest entry; entries newest first. The `transient` hint (spec: not to be kept in a history) is not listed.
- Time text: under 1 minute "Just now", then "2 min ago", "3 h ago", "Yesterday", then a short date. It refreshes at each full minute while the popup is open and never while closed.

## Tooltip and overlay behaviour

The bell has one plain tooltip equal to its name ("Notifications, 3 unread"), 500 ms ([[ADR-0004 Tooltip rule]]); none while the popup is open. The time carries the absolute date and time ("Dec 7, 2026, 14:32" in a US locale); keyboard and screen reader users read it in the entry's description. The dismiss button has the tooltip "Remove from list". The popup is a non-modal flyout: focus moves in on open and back to the bell on close; no scrim.

## Motion

The popup fades in and out in 200 ms ([[ADR-0027 Shell popup and tooltip fade]]); the badge, entries, expansion and removal change in one frame. Reduced motion: the popup is instant ([[Motion]]).

## Accessibility

- Bell: role `button`, name "Notifications, 3 unread" ("Notifications" at 0; the true count, not `99+`; "critical" is added to the unread phrase when one is critical: "3 unread, 1 critical"). The badge is hidden from the tree.
- Popup: role `dialog` named "Notifications". List: role `list` named "Notification history"; each group a `group` named by the app; each entry a `listitem` named "App name: summary" (prefixed "Critical:" when critical) with the urgency word, the body and the absolute time as description; expander, dismiss and "Clear list" are `button`s. The engine has no `feed` role (candidate request).
- Announcements ([[14 Accessibility Basics#Announcements and live regions|Accessibility Announcements]]): a new critical entry is announced once, assertively, as "Critical: App name: summary"; others once, politely, as "App name: summary"; the toast belongs to Plasma, so the polite one may duplicate its speech #needs-verification. Emptying the list by the user announces "No notifications" once, politely.
- Contrast: text at least 4.5 to 1, glyphs and the badge at least 3 to 1 against `surface_container` or the Bar surface (WCAG 2.2 SC 1.4.3, 1.4.11). The focus ring is not clipped.

## Dark and light

Roles only, no literals; the mode follows the system ([[Theme Following the System]], [[ADR-0005 Theme follows the system]]); criteria run in light, dark and high contrast.

## Defaults

`Max_Entries` 50, `Icon` `notifications`, `Show_Body` true, `Ignore_Apps` empty; hidden when the monitor cannot start.

## Acceptance criteria

- [ ] AC-NMM-1 (token test): bell 32, 24, 24 dp with icon 20, 18, 18; badge 16 dp; popup 360, 320, 280 dp; header 40, 32, 28; group header 40, 32, 24; entry at least 60, 48, 40; paddings and fonts as in Dimensions at each density. Pass: values equal.
- [ ] AC-NMM-2 (AT tree assertion): the bell is a `button` named "Notifications, 3 unread" with 3 unread and "Notifications" with 0; the badge is absent from the tree; the popup is `dialog` "Notifications" holding `list` "Notification history", a `group` per app and a `listitem` per entry. Pass: roles, names and flags equal.
- [ ] AC-NMM-3 (scripted input): entries from apps A, B, A show newest first within each group and the groups ordered by their newest entry; a `Notify` with `replaces_id` adds a second entry; a `NotificationClosed` signal removes none; a `transient` call is never listed; the 51st entry drops the oldest. Pass: order and counts equal.
- [ ] AC-NMM-4 (scripted input): the count is the entries added since the last open; opening sets 0; an entry arriving while open adds none; 0 hides the badge; 100 entries read `99+` while the name holds the true count. Pass: counts equal.
- [ ] AC-NMM-5 (pixel check): with an unread critical entry the pill carries the `priority_high` glyph and with none it does not, in a grayscale render. Pass: renders differ.
- [ ] AC-NMM-6 (geometry check): a body of 10 lines shows 3 lines and "Show more", expands to all and back; no pixel lies outside the popup. Pass: line counts equal.
- [ ] AC-NMM-7 (scripted input): a body with `b`, `i`, `u`, `a href`, `img alt`, an unknown tag and the five entities yields the kept runs, the link text without the address, the alt text, no other tag text and the decoded characters; no node of the entry is clickable except its buttons. Pass: strings and node roles equal.
- [ ] AC-NMM-8 (pixel check): each entry shows an urgency icon and the word "Low", "Normal" or "Critical" (absent or invalid hint is "Normal"); a grayscale render tells the three apart by icon and word. Pass: icon names and texts equal.
- [ ] AC-NMM-9 (scripted input): with a simulated clock the time reads "Just now", "2 min ago", "3 h ago", "Yesterday", a short date; it refreshes at each full minute only while open; the tooltip and the description hold the absolute time. Pass: strings and refresh count equal.
- [ ] AC-NMM-10 (scripted input): the dismiss button, Delete and "Clear list" change only the shell's list and send no bus message at all (no `CloseNotification`); "Clear list" is disabled with no entries and its tooltip says it clears this list only; after a dismiss focus is on the next entry, the previous when last. Pass: bus log empty, focus owner and tooltip equal.
- [ ] AC-NMM-11 (scripted input): the bell is one Tab stop; Enter and Space open the popup with focus on the newest entry (the popup when empty); Up, Down, Home, End, Space, Enter, Delete and Tab act as in Behaviour; Escape closes and focus returns to the bell. Pass: focus owner equals at each step.
- [ ] AC-NMM-12 (scripted input): a critical post queues one assertive announcement, a normal post one polite announcement, a repeat none, and emptying the list by the user one polite "No notifications". Pass: queue equals.
- [ ] AC-NMM-13 (static check): the module has no switch, no action button, no reply field and no toast layer, owns no bus name and calls no method on `org.freedesktop.Notifications`; its only bus use is one monitor connection with the `Notify` rule. Pass: zero matches in the module files and the bus log.
- [ ] AC-NMM-14 (geometry check): at every density hit areas are at least 24 by 24 dp and do not overlap; the popup lies inside the output with an 8 dp margin, flips under a bottom Bar and is at most 60 percent of the output height with the list scrolling. Pass: bounds at or above limits.
- [ ] AC-NMM-15 (token test): popup `surface_container`, text `on_surface`, secondary text `on_surface_variant`, badge `error` and `on_error`, "Clear list" `primary`, divider `outline_variant`; no color literal; with reduced motion the popup opens within 1 frame. Pass: role references and frame count equal.
- [ ] AC-NMM-16 (contrast script): in light, dark and high contrast text pairs are at least 4.5 to 1 and glyphs and the badge at least 3 to 1. Pass: ratios at or above limits.
- [ ] AC-NMM-17 (scripted input): when the monitor cannot start the root has `Visible` false, width 0, no tree node and no gap in the Bar, and one warning is logged. Pass: geometry, tree and log equal.
- [ ] AC-NMM-18 (scripted input, keys): with `Show_Body` false a posted notification with a body shows only app and summary, has no expand control and its body text is not kept; with `Ignore_Apps` set to "Firefox, Slack" a notification from "Firefox" is not listed and does not change the unread count, one from "firefox" or "Firefox Nightly" is listed. Pass: list entries and count equal.

## Owner to verify

Items that need a real session (not run here: they need a notification to be sent).

- [ ] A normal client can call `BecomeMonitor` on this session bus (dbus-broker or dbus-daemon) with no extra policy.
- [ ] A test notification from `notify-send` arrives as one `Notify` copy with summary, body, `app_name` and the `urgency` hint.
- [ ] Notifications from a sandboxed application (portal) and from Plasma's own jobs do or do not pass through `Notify`.
- [ ] Whether the shell should send `CloseNotification` for "Clear list", and what Plasma then does with its own history (needs the ids from the method return).
- [ ] Orca speaks Plasma's toasts; if so the polite announcement of this module is dropped.
- [ ] The engine draws bold, italic and underline runs in a text node; else all tags are stripped.
- [ ] Plasma's do-not-disturb on: entries still appear in the list and count as unread (accepted).
- [ ] The icon names `notifications`, `priority_high`, `arrow_downward` and `info` exist in the shell icon set, and `app_icon` paths resolve.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-shell | `tess-shell:src/tess_shell/shipped/`, `tess-shell:src/tess_shell/services/` | absent: no notification module or service; searched both and `tess-shell:src/` for `org.freedesktop.Notifications`, `BecomeMonitor` and "notif" (only `sd_notify` in `tess-shell:src/tess_shell/notify.py`). Parts exist: `Badge/Badge_Module.tdl` (pill 18 high, dot 8; the spec has 16 and 6) and `List/` |
| shell-vault | `shell-vault:40 Specifications/Modules/` | absent: none of the ten module notes covers it; the vault pages for notification history wait on this decision; `shell-vault:40 Specifications/Integration/D-Bus Service Layer.md` records the name as held by plasmashell |
| tess-ui | none | absent: no notification file in the tess-ui main tree (`Badge_View.tdl` exists as a part) |
| tre | none | not applicable |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| The element exists though MD3 has no notification history | a desktop shell needs a history | [[ADR-0001 MD3 role names are the specification vocabulary]] |
| Bell hit area 32, 24, 24 dp and icon 20, 18, 18 dp | the shell keeps its Bar item sizes | [[ADR-0024 Shell tray and task item sizes]] |
| Rows and text follow the desktop scale | 40, 32, 28 dp rows | [[ADR-0029 Desktop density and type scale]] |

## Sources

- freedesktop Desktop Notifications Specification: [index](https://specifications.freedesktop.org/notification-spec/latest/) (`Notify` parameters), [urgency levels](https://specifications.freedesktop.org/notification-spec/latest/urgency-levels.html) (0 low, 1 normal, 2 critical), [hints](https://specifications.freedesktop.org/notification-spec/latest/hints.html) (`urgency`, `transient`, `desktop-entry`), [markup](https://specifications.freedesktop.org/notification-spec/latest/markup.html) (`b`, `i`, `u`, `a`, `img`), [protocol](https://specifications.freedesktop.org/notification-spec/latest/protocol.html) (`NotificationClosed`, `replaces_id`). Read 2026-12-07.
- D-Bus specification, `org.freedesktop.DBus.Monitoring` (`BecomeMonitor`): https://dbus.freedesktop.org/doc/dbus-specification.html #needs-verification (not read for this note).
- WCAG 2.2 SC 1.4.1, 1.4.3, 1.4.11, 2.5.8, 4.1.3: https://www.w3.org/TR/WCAG22/. WAI-ARIA 1.2: https://www.w3.org/TR/wai-aria-1.2/.
- Code and vault: the paths in Status in code and the busctl introspection of 2026-12-07. m3.material.io was not readable by tools #needs-verification.
