---
title: Application Window
type: component
status: draft
owner: phil
created: 2026-11-21
updated: 2026-12-01
tags: [component, surface, window, engine]
related: ["[[Window]]", "[[Title Bar|Window Title Bar]]", "[[Window#Anatomy|Window Root]]", "[[Spacing and Density#Window size classes|Window Size Classes]]", "[[Application Window#Variants|Window Transparency]]", "[[Layer Window]]", "[[Popup Window]]", "[[Dialog]]", "[[Panel and Surface]]", "[[Accessibility Tree]]", "[[10 Layout Overflow and Scrolling]]", "[[Spacing and Density]]", "[[Focus Ring]]", "[[Test Method]]", "[[Deviations from MD3]]"]
depends_on: ["[[10 Layout Overflow and Scrolling]]", "[[ADR-0002 Desktop density levels and target sizes]]"]
aliases: ["Application window"]
---

# Application Window

> [!info] Summary
> The Application Window is the engine's top-level OS window: a node tree, a minimum size, optional framework-drawn title bar and borders, and events for size, scale, color scheme and activity. This note states what the UX specification requires of it. MD3 describes content adapting to a window by window size classes, not the window itself ([Window size classes](https://m3.material.io/foundations/layout/applying-layout/window-size-classes)). The tess-ui `Window` view is the [[Window]] note; the title bar is [[Title Bar|Window Title Bar]].

> [!warning] Platform scope
> From 2026-12-02 Tesserae specifies and tests Linux only ([[ADR-0031 Platform scope, Linux only until the frameworks are stable]]). The Windows and macOS statements of this note ([[ADR-0030 OS window frames on Windows and macOS]]) are the planned target and are `deferred`.

## Purpose

Give applications a predictable frame: a size that adapts by class, a minimum that never hides content, a drag and resize behavior a keyboard user can match, and a state the UX can read.

## When to use and not

- Use when: a top-level application window is opened.
- Do not use when: the surface is a bar, panel or OSD placed by the compositor ([[Layer Window]]); a menu or flyout ([[Popup Window]]); a modal question inside the window ([[Dialog]], a layer in the same window).

## Anatomy

1. OS frame everywhere (title bar, buttons, border, resize band, system menu); framework chrome (`decorations=False`: [[Title Bar|Window Title Bar]], resize border) on Linux only ([[ADR-0030 OS window frames on Windows and macOS]]).
2. Root node: a flex row with 16 dp padding and 16 dp gaps by default; sized to the window ([[Window#Anatomy|Window Root]]).
3. Content tree; overlays are layers inside the window ([[Popup]], [[Dialog]]).
4. Optional dock zones.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Decorated | default apps | the OS draws title bar and borders |
| Undecorated | framework chrome, Linux only | `decorations=False`, own title bar, `resize_border`, drag region; ignored with one logged warning on Windows and macOS |
| Transparent | floating cards | `transparent=True`, root `fill` alpha below 255; see [[Application Window#Variants|Window Transparency]] |
| Fullscreen | media, presentations | borderless; drag and resize regions inactive |

Platforms: Windows and macOS always use the OS frame ([[ADR-0030 OS window frames on Windows and macOS]]).

## States

| State | Visual change | Token values |
|---|---|---|
| Active | normal appearance | `active` event true |
| Inactive | title bar and window controls dim to opacity 0.6 or the role `on_surface_variant`; content unchanged | opacity 0.6 is the engine example, #needs-verification as a design choice |
| Maximized, fullscreen | resize border off (Linux undecorated), corner radius 0 | none |
| Occluded | draws nothing (engine) | none |

## Tokens used

Window background `surface`; scheme per [[Theme Following the System]]; padding of the root 16 dp (`space.5`); corner radius of an undecorated window (Linux only) 12 dp `medium` when not maximized ([[Shape]]); no elevation, the OS or [[Application Window#Variants|Window Transparency]] owns shadows.

## Sizing and density

- Window size classes: width compact below 600 dp, medium 600 to 839, expanded 840 to 1199, large 1200 to 1599, extra-large from 1600; height below 480, 480 to 899, 900 and above ([[Spacing and Density]], [[Spacing and Density#Window size classes|Window Size Classes]]). A boundary value belongs to the larger class.
- Minimum size: `min_width` and `min_height` are set so that every shown pane has its minimum width (320 dp) and no content is unreachable ([[10 Layout Overflow and Scrolling]]); a project sets a floor of 320 by 240 dp unless its panes need more (Tesserae design choice #needs-verification).
- Density is independent of the window size class.
- Not a per-density element otherwise.

## Dimensions and defaults

The window root is the only painted part the engine owns; title bar, window controls and dock zones have their own notes. Density does not change the window, so the three level columns repeat one value. The 320 by 240 dp floor is a Tesserae design choice #needs-verification.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| window | height | - | N/A: the project and the OS set the window height; the engine example 200 is not a default to keep | N/A: set per window by the project | N/A: same, set per window | `tre:docs/reference/window.md` | tess-ui: yes (window style height); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| window | min width | - | 320 | 320 | 320 | design choice, proposed ADR window minimum size, [[10 Layout Overflow and Scrolling]] | tess-ui: yes (window min_width); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| window | min height | - | 240 | 240 | 240 | design choice, proposed ADR window minimum size, [[10 Layout Overflow and Scrolling]] | tess-ui: yes (window min_height); tess-shell: n/a: element absent in tess-shell; tre: yes (min_height) |
| window root | padding | `space.5` | 16 16 16 16 | 16 16 16 16 | 16 16 16 16 | `tre:docs/reference/window.md`, [[Spacing and Density]] | tess-ui: yes (root style padding); tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| window | margin | - | N/A: the OS or compositor places the window; it has no outer margin | N/A: same as the Default column | N/A: same as the Default column | [[Spacing and Density]] | tess-ui: n/a: the OS places the window, it has no margin; tess-shell: n/a: element absent in tess-shell; tre: n/a: the OS places the window, it has no margin |
| window root | gap | `space.5` | 16 | 16 | 16 | `tre:docs/reference/window.md`, [[Spacing and Density]] | tess-ui: yes (root style gap); tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| window | border width | - | 0 | 0 | 0 | `tre:docs/reference/window.md` (no painted border; the OS frame or resize border is not drawn by the root) | tess-ui: yes (root style border_width); tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| window | border color | - | N/A: the window root paints no border | N/A: same as the Default column | N/A: same as the Default column | `tre:docs/reference/window.md` | tess-ui: yes (root style border_color); tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| undecorated window (Linux only), not maximized | corner radius | `shape.medium` | 12 | 12 | 12 | [[Shape]], [[ADR-0030 OS window frames on Windows and macOS]] | tess-ui: yes (root style corner_radius on a transparent window, Linux only); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius with transparent, Linux only) |
| maximized or fullscreen window | corner radius | `shape.none` | 0 | 0 | 0 | [[Shape]] | tess-ui: yes (root style corner_radius); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| window | font | - | N/A: the window root draws no text; the title belongs to the title bar | N/A: same as the Default column | N/A: same as the Default column | [[Window]] | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| window | icon size | - | N/A: the window root draws no icon; window controls own theirs | N/A: same as the Default column | N/A: same as the Default column | [[Title Bar]] | tess-ui: via widget icon size; tess-shell: n/a: element absent in tess-shell; tre: yes (width, height of the svg node) |
| window | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] (the OS or the transparent variant owns shadows) | tess-ui: yes (root style elevation on a transparent window); tess-shell: n/a: element absent in tess-shell; tre: yes (shadows on the root of a transparent window) |
| resize border, Linux undecorated window only (grab zone, not painted) | min width | - | 6 | 6 | 6 | `tre:docs/reference/window.md`, [[ADR-0014 Window resize border and splitter alternative]], [[ADR-0030 OS window frames on Windows and macOS]] | tess-ui: yes (App resize_border, Linux only); tess-shell: n/a: element absent in tess-shell; tre: yes (resize_border, Linux only) |

## Layout and overflow

- The class is recomputed on each `resize` event and layout changes at class boundaries, not by clipping ([[10 Layout Overflow and Scrolling]]).
- A window smaller than its minimum is grown to it, except when maximized, fullscreen or held at a size by a tiling compositor, where `get("width")` is the truth; layouts must not assume the minimum was reached.
- Overflow of the window: content scrolls inside panes; the window never scrolls.
- Overlays are clipped to the window.

## Behavior

- Pointer: a primary press on a drag region (not on an interactive node) moves the window; double-click within 500 ms and 4 px toggles maximize; on Linux an undecorated window also resizes by a press within `resize_border` of an edge, and the cursor shows the matching resize cursor. On Windows and macOS the OS frame handles move and resize.
- Keyboard: Tab order and focus ring per [[14 Accessibility Basics]]; Alt+F4 or the OS shortcut closes; closing fires `close_requested`, which a handler may cancel (unsaved changes ask with a [[Dialog]]). On Windows, Alt+Space opens the OS window menu.
- Drag and resize have keyboard equivalents through the OS window menu (move, size) on Windows and macOS; on Linux an undecorated window offers none and needs in-app commands, otherwise it fails the equivalent rule (WCAG 2.2 SC 2.5.7 for dragging, and SC 2.1.1).
- Touch: the OS moves and resizes.

## Tooltip and overlay behavior

Not applicable on the window. Overlays inside it follow [[12 Overlays]]; losing window focus dismisses tooltips ([[ADR-0004 Tooltip rule]]).

## Motion

Window show, maximize and resize animation belongs to the OS. Inside, the window itself does not animate; reduced motion is read through `get("reduced_motion")` ([[14 Accessibility Basics]]).

## Accessibility

- The window is published as one window of the application with its title as name; the framework sets `title` (`set(title=...)`), which must be non-empty and describe the document or app ([[Accessibility Tree]]).
- `active` tells the reader whether the window has focus.
- Resize border target (Linux undecorated windows only): the engine grab zone is set in logical pixels (6 dp in its example), below the 24 dp minimum; it relies on the equivalent control exception (in-app keyboard commands) of WCAG 2.2 SC 2.5.8 #needs-verification. Windows and macOS use the OS resize band.
- The reduced-motion and high-contrast preferences are read at start and tracked.

## Dark and light

Follows the system scheme at start where the platform tells it (Linux portal known at start; macOS and Windows after the first frame) ([[Theme Following the System]]). The Windows OS title bar color follows the system theme unless the engine sets it #needs-verification.

## Defaults

Size 480 by 320 and title "Tesserae App" as `App()` gives without arguments (the engine alone gives 480 by 200, so the project sets its own); decorations on; resizable; transparent off; `Dark: SYSTEM`; `Density` the project's default; root 16 dp padding and gap; `partial_redraw` on.

## Window block (TDL)

The window is declared in the root `Window` block of a `Window_View.tdl` (owner request 2026-12-08, decided by bot:Orchestrator: window settings are design elements and live in TDL, not only in Python). There is one per app and no new file kind. The keys that exist today in tess-ui are `Title` (required), `Min_Width`, `Min_Height`, `Remember`, `Borderless`, `Fullscreen`, `Maximized`, `Transparent`, `Blur_Behind`, `Click_Through` and `Title_Bar`, and the size in `Style`. This section adds keys whose names match the `App()` arguments one to one:

| Key | Values | Default | Applies |
|---|---|---|---|
| `Width`, `Height` | length in dp, whole number, at least the minimum size | 480 and 320 | first open only; `Remember` wins from the second run on |
| `Icon` | an icon name such as `mdi:note` or a file path | none (the platform's default icon) | live |
| `Resizable` | `true` or `false` | `true` | live |
| `Start_Position` | `CENTER` or `DEFAULT` | `DEFAULT` | first open only; no effect on Wayland, one log line |
| `Theme_Seed` | a color, `"#RRGGBB"` | none: the app is themed as `App()` without a seed is | live |
| `Dark` | `SYSTEM`, `LIGHT` or `DARK` | `SYSTEM` | live |
| `Density` | `DEFAULT`, `COMPACT` or `DENSE` ([[ADR-0029 Desktop density and type scale]]) | the project's default | live |
| `Theme` | the name of a `*_Theme.tdl` file of the project, without the suffix | none (the Default theme) | live |

Decisions (all marked #needs-verification-as-design-choice where they are not a platform fact):

- Precedence, per key: an explicit Python argument beats the `Window` property, which beats the toolkit default; when the argument and the property both exist and differ, one line is logged naming the key and both values. `App(root=ROOT)` alone is enough.
- Live reload of view files is on by default in tess-ui for `app.run()` when the app opened a view file (decision relayed by bot:tess-ui 2026-12-10, superseding its earlier note that a flag was needed; the tess-ui change is pending). It is off with `run(hot_reload=False)`, with the environment variable `TESS_UI_HOT_RELOAD=0`, in a headless run (`max_frames`, `--check`) and in built apps; there an edit takes effect at the next start. The live keys below need no flag otherwise.
- Live keys: `Title`, `Min_Width`, `Min_Height`, `Theme_Seed`, `Dark`, `Density`, `Resizable` and `Icon` follow a hot reload at once, without reopening the window. `Width`, `Height` and `Start_Position` apply only when the window first opens, so a reload never resizes or moves a window the person has resized or moved; with `Remember` the remembered size wins from the second run on (the same idea as the yes/no keys, which are applied only when written).
- A value that is not allowed keeps the previous value (the default when there was none), shows one entry in the Problems list and never blanks or closes the window; the reader never raises. `Title` must stay non-empty.
- The Theme file keeps its own key `Seed`; the window's key is `Theme_Seed` so that it has one name with `App(theme_seed=...)`.
- `Borderless` and `Resize_Border` stay as they are ([[ADR-0030 OS window frames on Windows and macOS]]); `Style` `Width` and `Height` stay valid and the Window keys win when both are written (AC-APW-19).
- The tess-ui `App` reads the root `Window` block before it creates the OS window, so the first frame already has its size, title and scheme.

## Acceptance criteria

- [ ] AC-APW-1 (token test): `width_class(w)` and `height_class(h)` return the classes at the boundary values 599, 600, 839, 840, 1199, 1200, 1599, 1600 and 479, 480, 899, 900 as in [[Spacing and Density]].
- [ ] AC-APW-2 (geometry check): after `resize(300, 200)` on a window with minimum 320 by 240, the laid-out window is 320 by 240 (unless maximized or tiled), and no pane is narrower than 320 dp at the minimum size.
- [ ] AC-APW-3 (scripted input): a primary press on a node with `window_region: drag` and no interactive child sends `pointer_down` then `pointer_cancel` and no `click`; a press on a focusable child inside it is an ordinary press.
- [ ] AC-APW-4 (scripted input): two primary presses on a drag region within 500 ms and 4 px toggle maximize; outside those limits they do not.
- [ ] AC-APW-5 (scripted input, Linux undecorated window): with `resize_border` 6, a press at 3 dp inside the left edge starts a resize and never reaches a node; at 8 dp it is an ordinary press; while maximized or fullscreen the border is inert.
- [ ] AC-APW-6 (AT tree assertion): the window exposes a non-empty title as its name; after `set(title="B")` the name is "B".
- [ ] AC-APW-7 (scripted input): `close()` fires `close_requested` first, and a listener that cancels keeps the window open.
- [ ] AC-APW-8 (scripted input): a `resize` event re-evaluates the class and the pane count of [[10 Layout Overflow and Scrolling]] (AC-LAY-9) in the same frame.
- [ ] AC-APW-9 (pixel check): overlays opened near the window edge are clipped to the window and nothing paints outside it.
- [ ] AC-APW-10 (review): on Linux, an undecorated window offers a keyboard path to move, resize, minimize and close (in-app commands); the reviewer records which compositors lack it. Deferred (ADR-0031): Windows and macOS windows always use the OS frame, which provides it.
- [ ] AC-APW-11 (scripted input, precedence): with `Window { Width: 800 }` and no Python argument the window opens 800 dp wide; with `App(width=640)` as well it opens 640 wide and one log line names the key and both values; with neither it opens at the toolkit default (480). The same three cases hold for `Height`, `Title`, `Theme_Seed`, `Dark`, `Density`, `Resizable` and `Start_Position`. Pass: opened size and the log lines (exactly one per differing key) equal.
- [ ] AC-APW-12 (scripted input, first open, with live reload on for the reload part): `Width` and `Height` apply only when the window is first opened: after the person resizes the window, editing the `Window` block and reloading does not resize it; with `Remember` the remembered size wins over `Width` and `Height` from the second run on. Pass: window size after reload and after a restart equal.
- [ ] AC-APW-13 (scripted input, live keys): with live reload on (the default for `app.run()` with a view file; with it off the edit applies at the next start), editing `Title`, `Min_Width`, `Min_Height`, `Theme_Seed`, `Dark`, `Density`, `Resizable` or `Icon` in the open `Window` block changes the open window at once with no reopen; the window keeps its place, size and focus. Pass: window title, minimum size, theme roles, density and focus owner equal after each edit.
- [ ] AC-APW-14 (scripted input, invalid value): `Width: -5`, `Dark: PURPLE`, `Density: HUGE`, `Theme_Seed: "red"` or `Theme: Missing` keeps the previous value (the toolkit default when there was none), shows one Problems entry naming the key, the value and the allowed values, and never blanks or closes the window; the TDL reader does not raise. Pass: effective values and Problems entries equal.
- [ ] AC-APW-15 (AT tree assertion, title): an empty or missing `Title` is refused (AC-APW-14 rule) and the previous non-empty title stays; the window name equals the effective title after each edit. Pass: window name equal.
- [ ] AC-APW-16 (scripted input, theme keys): `Theme_Seed: "#6750A4"` themes the window as `App(theme_seed=(0x67, 0x50, 0xA4, 0xFF))` does; `Dark: SYSTEM` follows the system scheme and changes with it, `LIGHT` and `DARK` fix it; `Density: COMPACT` and `DENSE` apply the density levels of [[ADR-0029 Desktop density and type scale]] to the whole window; `Theme: Mine` loads `Mine_Theme.tdl` of the project and `Theme_Seed` still sets the seed it derives from. Pass: theme roles, scheme and control heights equal.
- [ ] AC-APW-17 (scripted input, size keys): `Resizable: false` removes the OS resize band and the maximize control and makes the window ignore resize requests (an undecorated Linux window also keeps no resize border); `Start_Position: CENTER` centers the window on its output at first open where the platform gives a position (Wayland gives none: the key has no effect there and one log line says so), `DEFAULT` leaves the placement to the platform; `Icon` shows the named icon or file as the window icon where the platform has one. Pass: window flags, position and icon equal; the Wayland case logs once.
- [ ] AC-APW-18 (static check, names): the new keys are written as `Width`, `Height`, `Icon`, `Resizable`, `Start_Position`, `Theme_Seed`, `Dark`, `Density` and `Theme`; `Dark` takes `SYSTEM`, `LIGHT` or `DARK`, `Density` takes `DEFAULT`, `COMPACT` or `DENSE`, `Start_Position` takes `CENTER` or `DEFAULT`; `Theme_Seed` takes the color kind (`"#RRGGBB"`); the Theme file keeps its own `Seed`; the schema export lists the keys with type, values, default and a one-line description. Pass: schema entries equal this list.
- [ ] AC-APW-19 (scripted input, size inside Style): a `Window` that sets both `Style { Width: 960 }` and `Width: 800` opens 800 wide (the Window key wins) and shows one Problems entry about the duplicate; a `Window` with only `Style` `Width` and `Height` opens as it does today (additive: no existing file changes meaning). Pass: opened size and entries equal.
- [ ] AC-APW-20 (scripted input, App with root only): `App(root=ROOT)` with a `Window_View.tdl` that has `Title`, `Width`, `Height`, `Theme_Seed` and `Dark` opens the window with those values and needs no other Python argument; the OS window is created after the root `Window` block is read, so the first frame already has the size, title and scheme (no resize or recolor after the first frame). Pass: the first frame's size, title and scheme equal the block's.

## Status in code

| Project | Path | Status per spec |
|---|---|---|
| tess-ui | `tess-ui:src/tess_ui/spec/window.py`, `tess-ui:src/tess_ui/appwindows.py`, `tess-ui:src/tess_ui/tokens.py` (width and height classes), `tess-ui:docs/components/window.md`, `tess-ui:docs/guide/windows-and-docks.md`, `tess-ui:docs/guide/window-options.md` | partly meets: size classes meet AC-APW-1; `Title`, `Borderless` (honored on Linux only, ignored with one logged warning on Windows and macOS: [[ADR-0030 OS window frames on Windows and macOS]]), `Min_Width`, `Min_Height`, `Remember`, `Fullscreen`, `Maximized`, `Transparent`, `Blur_Behind`, `Click_Through` and `Title_Bar` are keys of the root `Window` block (read in the two guide pages at `github/main`, not run); the size is `Style` `Width` and `Height` today; `Width`, `Height`, `Icon`, `Resizable`, `Start_Position`, `Theme_Seed`, `Dark`, `Density` and `Theme` as Window keys, and the precedence rule (AC-APW-11 to AC-APW-20) are not built (the App takes them as Python arguments only); second windows and modal dimming layer; no native menu bar; minimum size set per view, floor not enforced (AC-APW-2 not verified); keyboard path for undecorated Linux windows not verified (AC-APW-10) |
| tess-shell | none | not applicable: the shell draws layer surfaces ([[Layer Window]]); its settings app is a tess-ui window |
| tre | `tre:docs/reference/window.md`, `tre:crates/engine-platform/src/lib.rs` | meets AC-APW-3 to 5, 7 by documented behavior; `min_width` and `min_height` grow the window except where tiled; `parent`, `modal` and centring on a parent are not provided (winit); Wayland gives no window position |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| Desktop window with minimum size, drag regions and resize border | MD3 specifies content for window size classes, not the window | [[ADR-0002 Desktop density levels and target sizes]] |
| Minimum pane width 320 dp and the minimum window rule | desktop panes; chapter 10 | [[ADR-0010 Document structure of the specifications]] |
| Application-drawn window chrome exists on Linux only; Windows and macOS use the OS frame | the OS provides snap layouts, the system menu, keyboard move and resize and (macOS) pointer resize that an undecorated window lacks in the engine | [[ADR-0030 OS window frames on Windows and macOS]] |

## Sources

- `tre:docs/reference/window.md` (Window controls and state, Title bar and borders, Placement, Hidden windows), `tre:docs/guide/nodes-and-layout.md`, `tre:docs/guide/custom-title-bars.md`.
- `tess-ui:docs/components/window.md`.
- Window size classes verified: https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes. MD3 page (JavaScript app #needs-verification): https://m3.material.io/foundations/layout/applying-layout/window-size-classes.
- WCAG 2.2 SC 2.5.7, 2.5.8: https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html, https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html.
