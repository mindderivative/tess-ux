---
title: Clipboard History Module
type: component
status: draft
owner: phil
created: 2026-12-07
updated: 2026-12-07
tags: [component, module, bar, clipboard, popup, privacy]
related: ["[[Bar]]", "[[Tray Item]]", "[[Notification Mirror Module]]", "[[Power Menu Module]]", "[[Battery Module]]", "[[Run Button]]", "[[Confirm Popup]]", "[[Popup]]", "[[List]]", "[[List Item]]", "[[Search]]", "[[Text Field]]", "[[Switch]]", "[[Button]]", "[[Icon Button]]", "[[Tooltip]]", "[[Scrollbar and Scroll Container]]", "[[Empty States]]", "[[Keyboard Navigation]]", "[[14 Accessibility Basics#Announcements and live regions|Accessibility Announcements]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[Iconography]]", "[[Focus Ring]]", "[[State Layers]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[Deviations from MD3]]"]
depends_on: ["[[ADR-0001 MD3 role names are the specification vocabulary]]", "[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0024 Shell tray and task item sizes]]", "[[ADR-0027 Shell popup and tooltip fade]]", "[[ADR-0029 Desktop density and type scale]]"]
---

# Clipboard History Module

> [!info] Summary
> The Clipboard History Module (`Clipboard_History`) is a Bar entry, a clipboard icon, that opens a popup with a search field and the list of recent text the user copied: copy an entry back, pin it, delete it, clear the unpinned ones. Privacy is the design: history lives in memory only unless `Persist` is set, secrets flagged by their source are never stored, recording can be paused, and nothing leaves the machine. No Material Design 3 counterpart (Tesserae shell module; nearest patterns: a [[List]] with a [[Search]] field in a [[Popup]]). The shell vault owns the module design page and the TDL surface; this note owns the UX behavior and the acceptance criteria. Status in code: see the section near the end.

## Purpose

Lets the user get back text copied a moment ago without the shell keeping more than the user expects. The module is a small, honest copy of the clipboard: it records only plain text, shows what it holds, and makes stopping and clearing one press.

## When to use and not

- Use when: a Bar needs a short history of copied text on a compositor that lets a client watch the clipboard.
- Do not use when: the user needs images, files or rich text (not in version 1); a password manager is wanted (the module deliberately drops what a manager flags as secret); the compositor offers no capture protocol (the module hides itself, see Capture mechanism); a transient status is shown ([[Snackbar]]).
- KDE's Klipper keeps its own history. This module is independent: it does not read Klipper, does not call `org.kde.klipper` and does not share entries. A user who runs both has two histories.

## Anatomy

1. Bar button: icon-button geometry of [[Tray Item]]; glyph `mdi:clipboard-text-clock` (key `Icon`), role `button`. While recording is paused the glyph is `mdi:clipboard-text-off` (a shape change, not a color change).
2. Popup: a [[Popup]] flyout opened by the button, role `dialog`.
3. Header, row 1: the title "Clipboard history" and the text button "Clear history". Row 2: a [[Switch]] labeled "Record clipboard" (on by default). Header, in place of row 1 while confirming: the question, Cancel and the Clear button (see Behavior).
4. Search field: a [[Search]] field variant with a leading `mdi:magnify`, the placeholder "Search clipboard" and a clear button.
5. List: a [[List]] named "Clipboard entries", scrolling under the fixed header and search field. A section header "Pinned" and one "Recent" show only when both sections have entries.
6. Entry: a [[List Item]] with a preview (the first 2 lines of the text, each on one row, an ellipsis where cut), a meta line (the pin glyph `mdi:pin` when pinned; "{n} characters" when the text is cut; the relative time at the end) and two trailing icon buttons: Pin or Unpin (`mdi:pin-outline` when not pinned, `mdi:pin` when pinned) and Delete (`mdi:delete`).
7. Empty state: the text of [[Empty States]] in the list region.

Keys (shell-vault style; stable names proposed for the shell vault #needs-verification, list-valued params are comma separated strings because tess-shell module params have no list type): `Max_Entries` (number, default 25), `Max_Size` (number of characters, default 10000), `Persist` (BOOL, default false), `Ignore_Apps` (comma separated string, default empty; reserved, see Capture mechanism) and `Icon` (the button glyph, default `mdi:clipboard-text-clock`). `Max_Entries` outside 1 to 100 is set to the nearest limit with one warning; `Max_Size` below 1 is set to 1 with one warning #needs-verification-as-design-choice.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Recording | default | glyph `mdi:clipboard-text-clock`; switch on |
| Paused | the user turned "Record clipboard" off | glyph `mdi:clipboard-text-off`; the name ends with ", paused"; the list stays and can still be used |

## States

State layers from [[State Layers]]: hover 8, focus 10, pressed 10 percent; disabled content 38 percent.

| State | Visual change | Token values |
|---|---|---|
| Button rest, hover, focus, pressed | glyph `on_surface`; layers in `on_surface`; focus ring | [[Tray Item]], [[Focus Ring]] |
| Popup open | the button keeps the 10 percent layer; no tooltip | [[Popup]] |
| Entry rest, hover, focus | preview `on_surface`, meta `on_surface_variant`; layers in `on_surface` at 8 and 10 percent; focus ring around the entry | [[List Item]] |
| Entry pinned | the `mdi:pin` glyph in the meta line; the Pin button shows `mdi:pin` and reads "Unpin" | not by color alone |
| Pin disabled | the pinned count has reached `Max_Entries` minus 1: the button at 38 percent, description "Pin limit reached" | [[State Layers]] |
| "Clear history" disabled | no unpinned entries: label 38 percent, no focus, pointer or key | [[State Layers]] |
| Confirming | the header row 1 shows the question, Cancel and Clear; focus on Cancel | [[Run Button]] (in-place form) |
| Empty, no matches, paused and empty | the texts of Behavior, `body_medium`, `on_surface_variant`, centered | [[Empty States]] |
| Hidden (no capture) | `Visible: false`, no space in the [[Bar]], absent from the tree; one warning is logged | as [[Battery Module]] |

## Tokens used

[[Color Roles]]: popup `surface_container`; preview, title, button glyph `on_surface`; meta, section header, time, empty text, search placeholder `on_surface_variant`; "Clear history" label `primary`; the Clear button in the confirmation is a filled [[Button]] (`primary`, `on_primary`) as in [[Confirm Popup]]; divider `outline_variant`. [[Typography]] per Dimensions. [[Shape]]: popup `shape.medium_large`, button `shape.full`, search field `shape.extra_small`. [[Elevation]]: popup `elevation.level2`. [[Motion]]: popup fade 200 ms. A color change never stands alone (WCAG 2.2 SC 1.4.1).

## Sizing and density

The button and its icon follow [[ADR-0024 Shell tray and task item sizes]] (32, 24, 24 dp; icon 20, 18, 18). The popup follows the opener's density ([[ADR-0029 Desktop density and type scale]]): width 360, 320, 280; title row and switch row 40, 32, 28; search field 40, 32, 28; section header 40, 32, 24; entry at least 56, 48, 40 and 72, 68, 56 with a two-line preview. Hit areas are at least 24 by 24 dp (48 by 48 in a touch context). Popup height is its content up to 60 percent of the output height.

## Dimensions and defaults

Popup and entry values are Tesserae choices on [[Popup]], [[Search]] and [[List Item]] #needs-verification-as-design-choice. Switch and icon button parts keep the values of their own notes.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| button | height | - | 32 | 24 | 24 | [[ADR-0024 Shell tray and task item sizes]], [[Tray Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | padding | `space.*` | 6 6 6 6 | 3 3 3 3 | 3 3 3 3 | [[ADR-0024 Shell tray and task item sizes]] (container minus icon, halved) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | margin | - | N/A: the Bar places its modules and sets the outer space | N/A: as in Default | N/A: as in Default | [[Bar]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | corner radius | `shape.full` | 16 | 12 | 12 | [[Shape]] (half the height) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| button | icon size | - | 20 | 18 | 18 | [[ADR-0024 Shell tray and task item sizes]], [[Iconography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | min width | - | 360 | 320 | 280 | [[Side Sheet]] widths, design choice, proposed ADR: clipboard history popup layout | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | padding | `space.0` | 0 0 0 0 | 0 0 0 0 | 0 0 0 0 | [[Popup]] (flyout), design choice, proposed ADR: clipboard history popup layout (rows carry their own padding and run edge to edge) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | corner radius | `shape.medium_large` | 12 | 12 | 12 | [[Popup]] flyout, [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | elevation | `elevation.level2` | 2 | 2 | 2 | [[Popup]], [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| header title row | height | `density.control_height` | 40 | 32 | 28 | [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| header title | font | `title_small` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (`title_dense` at dense) | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| record switch row | height | `density.control_height` | 40 | 32 | 28 | [[Switch]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| search field | height | `density.control_height` | 40 | 32 | 28 | [[Search]] (search field variant), [[Text Field]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| search field | margin | - | 4 12 4 12 | 4 8 4 8 | 2 4 2 4 | design choice, [[Spacing and Density]], proposed ADR: clipboard history popup layout | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| search field | corner radius | `shape.extra_small` | 4 | 4 | 4 | [[Search]], [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| search field | font | `density.font_body` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (`body_dense` at dense) | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| search field | icon size | - | 24 | 20 | 20 | [[Search]], [[Iconography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| section header | height | `density.row_height` | 40 | 32 | 24 | [[List]] section header, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| section header | font | `title_small` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[List]] section header, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| entry | min height | - | 56 | 48 | 40 | [[List Item]] (two lines plus the 40, 32, 28 dp buttons), design choice, proposed ADR: clipboard history popup layout | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| entry (two-line preview) | height | - | 72 | 68 | 56 | [[List Item]], design choice, proposed ADR: clipboard history popup layout (two preview lines, the meta line and the vertical padding) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| entry | padding | `density.row_padding_x` | 8 12 8 12 | 6 8 6 8 | 2 4 2 4 | [[List Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| entry | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] (text column to buttons, pin glyph to count) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| preview | font | `density.font_body` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[List Item]] headline, [[ADR-0029 Desktop density and type scale]] (`body_medium`, `body_dense` at dense) | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| meta line | font | `label_small` | 11/16/500/0.5 | 11/16/500/0.5 | 11/16/500/0.5 | [[List Item]] trailing text, [[Typography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| pin glyph | icon size | - | 16 | 16 | 16 | [[Iconography]] (inline status icon, as [[Battery Module]]) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| pin and delete buttons | height | `density.icon_button_container` | 40 | 32 | 28 | [[Icon Button]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| pin and delete buttons | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[Icon Button]], [[Iconography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| empty text | font | `body_medium` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[List]] empty state, [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| divider | border width | `md.comp.divider.thickness` | 1 | 1 | 1 | [[List Item]] Layout and overflow (under the header, between the two sections) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| divider | border color | `outline_variant` | `outline_variant` | `outline_variant` | `outline_variant` | [[List Item]], [[Color Roles]] (decorative only) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |

## Capture mechanism

- Watching the clipboard on Wayland needs a data-control protocol (`ext-data-control-v1` or the older `wlr-data-control-unstable-v1`): an ordinary client is told about the selection only while it has focus. KWin implements `ext-data-control-v1` and not the wlroots one, and GNOME's Mutter implements neither, per a third-party compositor matrix read 2026-12-07 (Clipmer, "Wayland Clipboard Support Matrix"); KWin may also restrict which clients may bind it #needs-verification (read on a real session).
- What tre offers today: `Window.read_clipboard()` and `Window.write_clipboard(text)`, text only, backed by the `arboard` crate with its `wayland-data-control` feature (`tre:crates/engine-py/Cargo.toml`, `tre:python/tess_re/_core.pyi`). It has no change event and no list of offered mime types. The module needs both: a change event and the mime types of the current offer, so that the secret flag can be read before any text is read. This is a request to tre (candidate `UXREQ`, not yet filed); until it exists the module is hidden.
- The module never polls `read_clipboard()` on a timer: a poll would read secret text it cannot classify. It reacts to the change event, reads the mime types first, and reads the text only when the text mime type `text/plain;charset=utf-8` is offered and no secret flag is set. Images, files and other mime types are never read, listed or counted.
- The clipboard content at shell start, and the content at the moment recording resumes, are not captured: only a change seen while recording adds an entry.
- The secret flag: a source that holds a secret offers the mime type `x-kde-passwordManagerHint` with the data `secret` (the KDE convention; see KDE bug 508326 and the wl-clipboard issue 177) #needs-verification (the data value and which sources set it were not read in a spec). An entry with that flag is never stored, listed, counted, persisted or logged, not even its length. The module uses no guess from the text (no pattern for passwords): the flag is the only rule.
- Hidden when unavailable: when no capture protocol is bound, or tre lacks the change event or the mime types, the module has `Visible: false`, takes no space in the [[Bar]], is absent from the tree and logs one warning that names the reason. It does not show a dead button: a history that silently records nothing is worse than none, because the user trusts it. If capture is lost while running, the module hides and discards its in-memory entries.
- `Ignore_Apps`: the data-control protocol gives the mime types of an offer but no name of the source application #needs-verification, so the key is reserved and not in version 1: a non-empty value logs one warning and changes nothing. It becomes active only if a hook delivers the source application name.
- Copy back: `write_clipboard(text)` with the stored text and no other mime type; the module sends no key event and never pastes: the user pastes with their own keys.

## Data and privacy

- Read: the plain text of each clipboard change while recording, and only that. Nothing else: no window titles, no source application, no screen content.
- Kept in memory: the text, the capture time, the pinned flag. The list is in the shell's memory only by default and ends with the shell, pinned entries included (the Pin button description says so while `Persist` is false).
- `Persist` true: the same three fields are written to one file in the shell's state folder (`XDG_STATE_HOME/tesserae-shell`, `tess-shell:docs/architecture.md`), file name proposed `clipboard-history.json` #needs-verification, mode 600 and the folder 700, written to a temporary file of mode 600 and renamed. It is plain text, not encrypted: anyone who can read the user's state folder can read it. It is rewritten within 2 seconds of a change and at shell exit. At start the module reads it only if the file belongs to the user and has mode 600 (else one warning, the file is not read); an unreadable or corrupt file is ignored with one warning and replaced at the next write. Entries over `Max_Size` or beyond `Max_Entries` in the file are dropped.
- `Persist` false at start with a history file present: the module deletes the file (the user turned persistence off, so the data goes).
- Never: no network access of any kind; no copy of an entry to another process except the clipboard write the user asked for; no log line with entry text or length (logs hold counts and keys only); no entry flagged secret; no entry over `Max_Size` (it is dropped, not cut, because a cut text would look complete; nothing is shown for it); no whitespace-only entry.
- Deleting an entry, "Clear history" and the end of a session remove the text from memory and, with `Persist`, from the file at the next write. Memory is not wiped beyond what the runtime does #needs-verification.

## Layout and overflow

- The popup has a fixed width and a content height up to 60 percent of the output height; the list scrolls under the fixed header and search field with a visible thumb ([[ADR-0003 Scrollbar rule]], [[Scrollbar and Scroll Container]]). It stays inside the output with the shell edge margin of 8 dp and flips like any [[Popup]].
- Preview: the first 2 lines of the text after trimming leading and trailing white space; each line is one row with an ellipsis at its end when cut; a tab or other control character shows as a space; text is never interpreted (no markup, no link, nothing clickable). The meta line shows "{n} characters" (grouped, "1,234 characters") when the text has more than 2 lines or a line is cut.
- Order: the Pinned section first (newest pinned first), then Recent (newest first). A text equal to an existing entry moves that entry to the top of its section and refreshes its time; no duplicate exists. Copying back an entry therefore moves it up.
- Limit: when `Max_Entries` is exceeded the oldest unpinned entry is dropped. At most `Max_Entries` minus 1 entries can be pinned so that capture always has room.
- Time text: "Just now", "2 min ago", "3 h ago", "Yesterday", then a short date; it refreshes at each full minute while the popup is open and never while closed.

## Behavior

- Pointer: a click on the button toggles the popup; an outside press closes it and is consumed ([[Popup]]). A click on an entry copies it back. The Pin and Delete buttons act on their entry only. A press on the switch toggles recording.
- Keyboard: the button is one Tab stop in the Bar (reached through Shortcut Mode, [[Keyboard Navigation]]); Enter or Space opens the popup with focus on the search field (a popup with a text field focuses it). Tab order inside the popup: Record clipboard, Clear history, search field, the list (one stop), then from a focused entry its Pin and Delete buttons, then around. Typing filters at once; Down moves from the search field to the first entry; Up and Down move between entries, Home and End to the first and last; Up on the first entry returns to the search field. Enter on an entry copies it back and closes the popup. Ctrl+P or the Pin button toggles the pin of the focused entry (focus stays on it; it moves to its new place). Delete removes the focused entry with no confirmation (it is only a copy) and focus goes to the next entry, the previous when it was last, the search field when none is left. Space toggles the switch. Escape closes the popup (innermost first: it first cancels a confirmation) and focus returns to the button.
- Copy back: the text goes to the clipboard, the popup closes, and one polite announcement "Copied" is made once. Focus returns to the button; whether the keyboard then goes back to the application that had it, so that Ctrl+V reaches it, is a shell decision #needs-verification.
- Search: case-insensitive substring over the full stored text, not only the preview; no pattern syntax; pinned first. After 500 ms without typing the result count is announced once, politely ("3 entries"; "No entries match" at zero) #needs-verification-as-design-choice. The query is discarded when the popup closes and is never stored.
- Record clipboard: the switch pauses and resumes capture. Paused means the module stops listening for changes (it does not listen and ignore). The state is for the session: at shell start recording is on #needs-verification-as-design-choice. The switch's own state change is its announcement; the module adds none.
- Clear history: removes all unpinned entries; pinned entries stay (and stay in the file). A press shows the confirmation in place of header row 1: the question "Clear {n} entries? Pinned entries stay.", a Cancel button and a Clear button; initial focus is on Cancel; Enter on Cancel, Escape, Cancel and an outside press cancel (the outside press also closes the popup); only Clear runs it, once. After it focus goes to the search field and one polite announcement "History cleared" is made. There is no timeout (unlike [[Power Menu Module]]: a lost press here costs nothing).
- Empty states ([[Empty States]]): no entries and recording: "Nothing copied yet"; no entries and paused: "Recording is paused"; a query with no match: "No entries match "{query}"" with the text button "Clear search". No state has an action other than that one.
- Touch: tap acts as a click; targets are 48 dp.

## Tooltip and overlay behavior

The button has one plain tooltip equal to its name ("Clipboard history", plus ", paused"), 500 ms ([[ADR-0004 Tooltip rule]]); none while the popup is open. Pin or Unpin and Delete have their names as tooltips. Entries, the preview and the time have none. The popup is a non-modal flyout: focus moves in on open and back to the button on close; no scrim.

## Motion

The popup fades in and out in 200 ms ([[ADR-0027 Shell popup and tooltip fade]]); filtering, pinning, deleting and the switch to the confirmation change in one frame. Reduced motion: the popup is instant ([[Motion]]).

## Accessibility

- Button: role `button`, name "Clipboard history" or "Clipboard history, paused" (two message templates, not the first plus a fragment); the glyph is hidden from the tree.
- Popup: role `dialog` named "Clipboard history". Switch: role `switch` with `checked`, name "Record clipboard". Search: role `textbox` today named "Search clipboard" (`searchbox` is a candidate request, [[UXREQ-004 Accessibility roles]]). List: role `list` named "Clipboard entries"; section headers are `group`s named "Pinned" and "Recent"; each entry a `listitem` named "{preview}, {time}" with ", pinned" when pinned, for example "meeting notes for friday, 3 minutes ago, pinned", with the description "{n} characters, {absolute time}" (the count only when shown); Pin or Unpin, Delete and "Clear history" are `button`s. The confirmation is a `group` named "Clear history" today (`alertdialog` is a candidate request).
- Announcements ([[14 Accessibility Basics#Announcements and live regions|Accessibility Announcements]]), all polite, each once: "Copied" after a copy back; "Pinned" or "Unpinned" after the pin changes; "History cleared"; the search result count. A captured entry is never announced: it would read the user's text aloud without being asked. No assertive announcement exists.
- Keys: as Behavior; focus never leaves the popup until it closes (WCAG 2.2 SC 2.1.2, 2.4.3).
- Contrast: text at least 4.5 to 1, glyphs at least 3 to 1 against `surface_container` or the Bar surface (WCAG 2.2 SC 1.4.3, 1.4.11). Paused, pinned and secret-free states are told by glyph shape and words, not by color.
- Targets: at least 24 by 24 dp (WCAG 2.2 SC 2.5.8). Focus ring not clipped.

## Dark and light

Roles only, no literals; the mode follows the system ([[Theme Following the System]], [[ADR-0005 Theme follows the system]]); criteria run in light, dark and high contrast.

## Defaults

`Max_Entries` 25, `Max_Size` 10000, `Persist` false, `Ignore_Apps` empty (reserved), `Icon` `mdi:clipboard-text-clock`; recording on at every shell start; hidden when no capture is possible; text only.

## Acceptance criteria

- [ ] AC-CBH-1 (token test): button 32, 24, 24 dp with icon 20, 18, 18; popup 360, 320, 280; title row, switch row and search field 40, 32, 28; section header 40, 32, 24; entry min height 56, 48, 40 and 72, 68, 56 with a two-line preview; paddings and fonts as in Dimensions at each density. Pass: values equal.
- [ ] AC-CBH-2 (AT tree assertion): the button is a `button` named "Clipboard history" and "Clipboard history, paused" when paused, the glyph hidden; the popup is `dialog` "Clipboard history" holding a `switch` "Record clipboard", a `textbox` "Search clipboard", a `list` "Clipboard entries" and a `listitem` per entry named "{preview}, {time}" with ", pinned" when pinned. Pass: roles, names and flags equal.
- [ ] AC-CBH-3 (scripted input, capture): with a fake change source, three texts show newest first; an equal text moves its entry to the top with a new time and adds none; a whitespace-only text is not stored; the 26th entry with `Max_Entries` 25 drops the oldest unpinned one; an image-only or file-list offer adds nothing and its data is never read. Pass: order, counts and read calls equal.
- [ ] AC-CBH-4 (scripted input, size): with `Max_Size` 10000 a text of 10000 characters is stored whole and one of 10001 is not stored, not cut, not counted and not logged with its length. Pass: entries and log content equal.
- [ ] AC-CBH-5 (scripted input, secret): an offer with `x-kde-passwordManagerHint` data `secret` is never read, stored, listed, counted, written to the file or logged; the same text without the flag is stored; a hint with another data value is treated as normal; no text pattern changes either result. Pass: read calls, entries, file bytes and log equal.
- [ ] AC-CBH-6 (scripted input, pause): switching "Record clipboard" off removes the change listener, changes the glyph to `mdi:clipboard-text-off` and the name to end ", paused"; texts copied while paused add nothing; switching on adds nothing for the content already on the clipboard and captures the next change; the clipboard content at shell start is not captured. Pass: listener count, glyph, name and entries equal.
- [ ] AC-CBH-7 (static check, no polling, no network): the module files contain no timer that calls `read_clipboard`, no socket, HTTP or D-Bus call other than the capture hook, no call to `org.kde.klipper` and no use of another source than the change event. Pass: zero matches.
- [ ] AC-CBH-8 (scripted input, memory only): with `Persist` false no file is created anywhere in the state folder; an existing history file is deleted at start; after a restart the list is empty, pinned entries included; the Pin button description says pinned entries last until the shell ends. Pass: file listing and list equal.
- [ ] AC-CBH-9 (scripted input, persist file): with `Persist` true the file has mode 600 in a folder of mode 700, holds exactly text, time and pinned flag per entry (no application, no mime type, no secret entry), is written by rename of a mode 600 temporary file within 2 s of a change and at exit, and a restart restores the list. Pass: mode, keys and list equal.
- [ ] AC-CBH-10 (scripted input, bad file): a file of another owner or mode other than 600 is not read and one warning is logged; a corrupt file is ignored with one warning and replaced at the next write; entries above `Max_Size` or `Max_Entries` are dropped on read. Pass: list and warning count equal.
- [ ] AC-CBH-11 (pixel check, preview): a 5-line text shows its first 2 lines each ending in an ellipsis where cut, with the meta line "{n} characters" (1,234 grouped); a one-line text that fits shows no count; tabs and control characters show as spaces; a text with markup or a URL is plain and has no clickable node. Pass: strings and node roles equal.
- [ ] AC-CBH-12 (scripted input, time): with a simulated clock the time reads "Just now", "2 min ago", "3 h ago", "Yesterday", a short date; it refreshes at each full minute only while open; the accessible name uses "3 minutes ago" and the description the absolute time. Pass: strings and refresh count equal.
- [ ] AC-CBH-13 (scripted input, search): typing filters at once, case-insensitively over the full stored text (a match beyond the preview shows the entry), pinned first; 500 ms after the last key one polite count announcement is queued, "No entries match" at zero with the empty state and "Clear search"; closing the popup clears the query. Pass: rows, announcement and query equal.
- [ ] AC-CBH-14 (scripted input, keys): Enter and Space on the button open the popup with focus on the search field; Down enters the list, Up, Down, Home and End move, Up on the first entry returns to the search field; Tab order is Record clipboard, Clear history, search field, list, the entry's Pin then Delete; Escape closes and focus is the button. Pass: focus owner at each step.
- [ ] AC-CBH-15 (scripted input, copy back): Enter on an entry and a click each call `write_clipboard` once with the exact text, close the popup, queue one polite "Copied", send no key event and add no duplicate (the entry moves up); the secret flag is not set on the written offer. Pass: call count, text, announcements and list equal.
- [ ] AC-CBH-16 (scripted input, pin): Ctrl+P and the Pin button toggle the pin; a pinned entry moves to the Pinned section with the `mdi:pin` glyph, the button reads "Unpin" and one polite "Pinned" or "Unpinned" is queued; the 25th pin with `Max_Entries` 25 is refused (button disabled, description "Pin limit reached"); with `Max_Entries` 1 no entry can be pinned. Pass: sections, names and counts equal.
- [ ] AC-CBH-17 (scripted input, delete): Delete and the Delete button remove the focused entry with no confirmation and no announcement; focus goes to the next entry, the previous when last, the search field when none is left; with `Persist` the file no longer holds it after the next write. Pass: list, focus owner and file equal.
- [ ] AC-CBH-18 (scripted input, clear history): "Clear history" is disabled with no unpinned entry; a press shows the confirmation with focus on Cancel; Enter on Cancel, Escape and Cancel remove nothing; an outside press closes the popup and removes nothing; Clear removes only unpinned entries once, moves focus to the search field and queues one polite "History cleared"; pinned entries stay in the list and in the file. Pass: entries, focus owner and announcement equal.
- [ ] AC-CBH-19 (scripted input, empty states): no entries shows "Nothing copied yet" with recording on and "Recording is paused" when paused; no state has an action button except "Clear search"; no empty text is announced on first display. Pass: texts and announcements equal.
- [ ] AC-CBH-20 (scripted input, announcements): a captured entry queues no announcement; the only announcements are "Copied", "Pinned", "Unpinned", "History cleared" and the search count, each once and polite; no assertive message exists. Pass: queue equals.
- [ ] AC-CBH-21 (scripted input, hidden): with no data-control protocol, or no change event or mime types from tre, the root has `Visible` false, width 0, no tree node and no gap in the Bar, and one warning naming the reason is logged; when capture is lost while running the module hides and its unpersisted entries are discarded. Pass: geometry, tree, log and memory equal.
- [ ] AC-CBH-22 (static check, keys and logs): `Ignore_Apps` non-empty logs one warning and changes no capture; `Max_Entries` 0 and 500 become 1 and 100 with one warning each; no log line of the module holds entry text or its length. Pass: warning counts and a log scan equal.
- [ ] AC-CBH-23 (geometry check): at every density hit areas are at least 24 by 24 dp and do not overlap; the popup lies inside the output with an 8 dp margin, flips under a bottom Bar and is at most 60 percent of the output height with the list scrolling; the tooltips are the button's name, "Pin", "Unpin" and "Delete" only. Pass: bounds and tooltip texts at or above limits.
- [ ] AC-CBH-24 (token test, contrast script): popup `surface_container`, preview `on_surface`, meta and empty text `on_surface_variant`, "Clear history" `primary`, divider `outline_variant`, no color literal; in light, dark and high contrast text pairs are at least 4.5 to 1 and glyphs at least 3 to 1; with reduced motion the popup opens within 1 frame. Pass: role references, ratios and frame count equal.

## Owner to verify

- [ ] KWin lets the shell bind `ext-data-control-v1` and delivers a change event for a copy from Kate, Firefox and a terminal.
- [ ] A password manager (KeePassXC, KDE Wallet tools) offers `x-kde-passwordManagerHint` with the data `secret`, and tre can read the mime types before any text.
- [ ] Whether tre gets the change event and mime types hook (request to be filed); until then the module cannot ship.
- [ ] After a copy back, the keyboard returns to the application that had it, so Ctrl+V works at once.
- [ ] The data-control protocol gives no source application name, so `Ignore_Apps` stays reserved.
- [ ] Recording on at every shell start (pause is not persisted) is what the owner wants.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-shell | `tess-shell:src/tess_shell/shipped/`, `tess-shell:src/tess_shell/services/`, `tess-shell:docs/` | absent: no clipboard module or service; searched the three for `clipboard`, `data-control` and `passwordManagerHint`: only `tess-shell:src/tess_shell/surfaces/selection_copy.py` (Ctrl+C of a selected Text through `write_clipboard`) and the log rule in `tess-shell:docs/guide/security.md` (logs hold no clipboard content). Parts exist: `Applications/Applications_Module.tdl` (a TextBox with live filtering in a popup), `List/`, `Toggle/`, `Run_Button/`; the icons `clipboard-text-clock`, `clipboard-text-off`, `pin`, `pin-outline`, `delete`, `magnify` exist in `Icons/mdi.json` |
| shell-vault | `shell-vault:40 Specifications/Modules/` | absent: no note for it among the module notes; the module design page and TDL keys are the shell vault's to write |
| tess-ui | none | absent: only the app handlers `copy(text)` and `paste()` exist (`tess-ui:docs/changelog.md`, searched `src` and `docs` for clipboard and history) |
| tre | `tre:crates/engine-py/Cargo.toml`, `tre:python/tess_re/_core.pyi` | partly: `read_clipboard` and `write_clipboard`, text only through `arboard` with `wayland-data-control`; no change event, no mime type list (the module cannot meet AC-CBH-5, AC-CBH-6, AC-CBH-21 without them) |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| The element exists though MD3 has no clipboard history | a desktop shell needs one, with privacy rules MD3 does not cover | [[ADR-0001 MD3 role names are the specification vocabulary]] |
| Button 32, 24, 24 dp and icon 20, 18, 18 dp | the shell keeps its Bar item sizes | [[ADR-0024 Shell tray and task item sizes]] |
| The popup has no padding of its own (a flyout has 12, 8, 4 dp in [[Popup]]) | rows run edge to edge under a fixed header | [[ADR-0029 Desktop density and type scale]] |

## Sources

- Wayland protocol registry: [ext-data-control-v1](https://wayland.app/protocols/ext-data-control-v1) (search result read 2026-12-07; text not read in full #needs-verification). Clipmer, [Wayland Clipboard Support Matrix](https://clipmer.app/wayland-clipboard-support) (KWin: `ext-data-control-v1` only; Mutter: none), read 2026-12-07; a third-party source #needs-verification.
- `x-kde-passwordManagerHint`: [KDE bug 508326](https://bugs.kde.org/show_bug.cgi?id=508326) and [wl-clipboard issue 177](https://github.com/bugaevc/wl-clipboard/issues/177), found by search 2026-12-07; the page text was not read for the data value #needs-verification.
- WCAG 2.2 SC 1.4.1, 1.4.3, 1.4.11, 2.1.2, 2.4.3, 2.5.8, 4.1.3: https://www.w3.org/TR/WCAG22/. WAI-ARIA 1.2: https://www.w3.org/TR/wai-aria-1.2/. m3.material.io was not readable by tools #needs-verification.
