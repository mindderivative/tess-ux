---
title: Toolbar
type: component
status: draft
owner: phil
created: 2026-11-21
updated: 2026-11-28
tags: [component, navigation, toolbar, owner-feedback]
related: ["[[Top App Bar]]", "[[Tabs]]", "[[Status Bar]]", "[[Pagination]]", "[[Icon Button]]", "[[Button]]", "[[Floating Action Button]]", "[[Menu]]", "[[Switch]]", "[[Tooltip]]", "[[Divider]]", "[[Scrollbar and Scroll Container]]", "[[Keyboard Navigation]]", "[[Owner Feedback 2026-11-20]]", "[[Spacing and Density]]", "[[Colour Roles]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[State Layers]]", "[[Focus Ring]]", "[[10 Layout Overflow and Scrolling]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0006 MD3 baseline with named Expressive adoptions]]"]
depends_on: ["[[Icon Button]]", "[[Menu]]", "[[Spacing and Density]]", "[[State Layers]]", "[[Focus Ring]]", "[[10 Layout Overflow and Scrolling]]"]
---

# Toolbar

> [!info] Summary
> A row (or column) of actions for the content next to it, docked to an edge or floating over content, with an overflow menu for what does not fit. Material Design 3 counterpart: [Toolbars](https://m3.material.io/components/toolbars/overview). Source of truth in code: see Status in code. The config application builds its own toolbar of buttons by hand; that is the evidence for the labelled-button content option below.

## Purpose

Groups the commands that act on the content around it (format text, save, undo, check) in one place the user finds by keyboard with one Tab stop and by pointer without searching menus.

## When to use and not

- Use when: three or more commands apply to one region and are used often enough to deserve a fixed place.
- Do not use when: one primary action leads the screen (use [[Floating Action Button]]); the bar holds a title and navigation (use [[Top App Bar]]); the choices switch views (use [[Tabs]]); the bar reports state (use [[Status Bar]]); the commands are rare (use a [[Menu]]).
- A toolbar holds buttons, icon buttons, toggles, one dropdown or combo item at the end of a group after a divider (below), and at most one [[Switch]] (the labelled form only). It holds no text field or slider (they need the arrow keys that move focus in a toolbar, [WAI-ARIA toolbar](https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/)); the combo is the one exception and it is last in its group.

## Anatomy

1. Container (role: group today, `toolbar` in the specification; name required).
2. Items: [[Icon Button]]s, each with a name (and tooltip), or labelled [[Button]]s.
3. Group dividers (optional, [[Divider]], vertical 1 dp).
4. Trailing slot: author content after the items (a title, a [[Switch]], the action button).
5. Action button (optional): a small [[Floating Action Button]] at the end.
6. More button: an [[Icon Button]] (`dots_horizontal`, `dots_vertical` in a vertical toolbar), shown when items overflow, with the overflow [[Menu]].

## Variants

| Variant | Use | Differences |
|---|---|---|
| Docked | fixed to a window or panel edge, full width | square, `surface_container`, no shadow |
| Floating | a pill over content | shape `full`, elevation level 3 (tess-ui `Elevation: 3`), as long as its items, `Max_Length` for overflow |
| Vertical (floating only) | an edge rail of tools | a column, thickness equal to the docked height |
| Vibrant | emphasis | container `primary_container`, icons `on_primary_container` |
| Icon (Tesserae desktop) | the toolbar of a desktop application at compact and dense | icon-only [[Icon Button]]s with tooltips (name and shortcut), toggles, group dividers, overflow; no text |
| Labelled (Tesserae) | a command whose icon alone is ambiguous, or the primary action of the window (at most two per toolbar) | items are [[Button]]s with text; same keyboard, overflow and density rules |

Docked and floating, vibrant and standard are the MD3 forms; the MD3 toolbar page is script-rendered and its token values could not be fetched #needs-verification (they are the Expressive toolbar, [[ADR-0006 MD3 baseline with named Expressive adoptions]]). The labelled variant has no MD3 counterpart; MD3 toolbars hold icon buttons.

## States

The toolbar itself has no state layer. Each item has the states of [[Icon Button]] or [[Button]] ([[State Layers]]: hover 8, focus 10, pressed 10 percent, disabled content 38 percent).

| State | Visual change | Token values |
|---|---|---|
| Rest | container per variant | `surface_container`, `primary_container` (vibrant) |
| Item disabled | the item at 38 percent, no focus, pointer or key; skipped by arrow keys | [[State Layers]] |
| Toggle on (`pressed`) | the item container `secondary_container` and icon `on_secondary_container`, with the state layers of the item over it | [[Icon Button]] toggle (selected) |
| All disabled (`Disabled`) | every item and the action button disabled | review |
| Hidden (`Hidden`) | faded out (opacity 0, 200 ms), items out of the Tab order and the accessibility tree | tess-ui |
| More open | the More button `expanded` true, the menu open | [[Menu]] |

## Tokens used

[[Colour Roles]]: `surface_container`, `primary_container`, `on_surface_variant` and `on_primary_container` for icons. [[Shape]]: docked `corner_none`, floating `corner_full`. [[Elevation]]: floating level 3. [[Spacing and Density]]: heights, padding, gaps. [[Motion]]: fade.

## Sizing and density

Item sizes come from [[Icon Button]] (container 40, 32, 28 dp; icon 24, 20, 18 dp) and [[Button]] (40, 32, 28 dp). The toolbar thickness is the item size plus a padding on each side (design choice; the default equals MD3 and tess-ui at 64 dp; compact and dense are a desktop toolbar, one item plus 4 and 2 dp, [[ADR-0029 Desktop density and type scale]]):

| Level | Thickness (docked, floating, vertical) | Item | Padding across | Padding along (docked) | Gap between items | Gap to action button |
|---|---|---|---|---|---|---|
| default | 64 dp | 40 dp | 12 dp | 16 dp | 4 dp | 8 dp |
| compact | 40 dp | 32 dp | 4 dp | 8 dp | 4 dp | 8 dp |
| dense | 32 dp | 28 dp | 2 dp | 8 dp | 2 dp | 4 dp |

- Floating padding along the length: 8 dp default, 4 dp compact and dense; the pill is as long as its items plus padding.
- Every item hit area is at least 24 dp by 24 dp; adjacent hit areas do not overlap; in a touch context 48 dp ([[Spacing and Density]]).
- Items centre vertically in a docked toolbar by construction ([[10 Layout Overflow and Scrolling]]); a trailing title text is centred on the same line.

## Dimensions and defaults

Values agree with Sizing and density above; the thickness, paddings and gaps are Tesserae choices anchored on MD3 and tess-ui at 64 dp #needs-verification-as-design-choice. Thickness is the height of a horizontal toolbar and the width of a vertical one.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| container | height | - | 64 | 40 | 32 | design choice, [[ADR-0029 Desktop density and type scale]]; default equals tess-ui:src/tess_ui/views/Toolbar_Stylesheet.tdl | tess-ui: yes (style height); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| container, docked | padding | `space.4`, `space.5`, `space.3`, `space.2`, `space.1` | 12 16 12 16 | 4 8 4 8 | 2 8 2 8 | design choice, [[ADR-0029 Desktop density and type scale]], [[Spacing and Density]] | tess-ui: yes (style padding); tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| container, floating | padding | `space.4`, `space.3`, `space.2`, `space.1` | 12 8 12 8 | 4 4 4 4 | 2 4 2 4 | design choice, [[ADR-0029 Desktop density and type scale]], [[Spacing and Density]] | tess-ui: yes (style padding); tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| container | margin | - | N/A: the parent places the toolbar; a floating toolbar's offset is the author's | N/A: same as the default level | N/A: same as the default level | [[Spacing and Density]] | tess-ui: yes (style margin); tess-shell: n/a: element absent in tess-shell; tre: yes (margin) |
| container | gap | `space.2`, `space.1` | 4 | 4 | 2 | design choice, proposed ADR: toolbar thickness per density, [[Spacing and Density]] | tess-ui: yes (style gap); tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| container, with action button | gap | `space.3`, `space.2` | 8 | 8 | 4 | design choice, proposed ADR: toolbar thickness per density, [[Spacing and Density]] | tess-ui: yes (style gap); tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| container | border width | - | 0 | 0 | 0 | [[Toolbar]] Variants (no border drawn) | tess-ui: yes (style border_width); tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| container | border color | - | N/A: the toolbar draws no border; the container colour or the shadow separates it | N/A: same as the default level | N/A: same as the default level | [[Toolbar]] Variants | tess-ui: yes (style border_color); tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| container, docked | corner radius | `shape.none` | 0 | 0 | 0 | [[Shape]] | tess-ui: yes (style corner_radius); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| container, floating | corner radius | `shape.full` | 32 | 20 | 16 | [[Shape]] (half the thickness) | tess-ui: yes (style corner_radius); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| container, docked | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: yes (style elevation); tess-shell: n/a: element absent in tess-shell; tre: yes (shadows) |
| container, floating | elevation | `elevation.level3` | 3 | 3 | 3 | [[Elevation]], tess-ui:src/tess_ui/views/Toolbar_Stylesheet.tdl | tess-ui: yes (style elevation); tess-shell: n/a: element absent in tess-shell; tre: yes (shadows) |
| item | height | `density.control_height` | 40 | 32 | 28 | [[Icon Button]], [[Button]], [[Spacing and Density]] | tess-ui: yes (style height); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| item | min width | - | 40 | 32 | 28 | [[Icon Button]] (square container) | tess-ui: yes (style min_width); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| item | min height | - | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: yes (style min_height); tess-shell: n/a: element absent in tess-shell; tre: yes (min_height) |
| item | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[Icon Button]], [[Iconography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: via widget icon size; tess-shell: n/a: element absent in tess-shell; tre: yes (width, height of the svg node) |
| item, labelled | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Button]], [[Typography]]; compact and dense: [[ADR-0029 Desktop density and type scale]] | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| group divider | height | - | 1 | 1 | 1 | [[Divider]] (vertical line, 1 dp wide) | tess-ui: yes (style height); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| group divider | border color | `outline_variant` | `outline_variant` | `outline_variant` | `outline_variant` | [[Divider]] | tess-ui: yes (style background); tess-shell: n/a: element absent in tess-shell; tre: yes (background) |

## Layout and overflow

Overflow rule (chapter 10): a toolbar never scrolls, never clips an item and never wraps. Items that do not fit move into the overflow [[Menu]] under the More button, from the end of the item list backwards, in their order, with their icon, name and disabled state; a Menu row replaces the icon button. The More button's width is reserved before items are measured. Items are measured by their real width, not by a count times a constant (tess-ui assumes 44 px per item, which fails for compact, dense and labelled buttons).

- Priority: items keep the author's order; an author may pin an item before the overflow starts (not built; candidate request below).
- A docked toolbar measures its available width; a floating one uses `Max_Length`; a vertical one its available height.
- The More button is absent when everything fits and present, enabled, when any item moved. At least one item stays visible when the toolbar is wider than the More button plus one item; below that, only the More button shows.
- Trailing content (a title) shrinks first: single line, `Min_Width 0`, ellipsis ([[10 Layout Overflow and Scrolling]]); full text in a tooltip on that text. Then items overflow; the action button is last to move.
- Focus on an item that moves into the menu moves to the More button.
- A toolbar with a Switch moves the Switch into the menu as a toggle row only if the menu supports it; otherwise the Switch is pinned and never overflows (a project decides; the spec rule is that no control is lost).

Config app evidence (`tess-ui:apps/shell_config/src/tess_shell_config/Views/Main_View.tdl`, container `toolbar`): a horizontal Container with padding 8 and gap 8 holds six text Buttons (Save filled, Undo and Redo tonal, Format file, Check, Reload shell outlined), a Switch "Apply as I edit" and a title Text with `Min_Width 0` and an ellipsis. It has no height token (40 dp buttons plus 16 dp padding make 56 dp), no `Focus_Group` (every button is a Tab stop, seven in all), no overflow rule (the title yields; nothing moves the buttons into a menu), a role `group` named "Actions" with a description. It is not the shipped `Toolbar` because that view takes icon items only and measures 44 px per item.

## Behaviour

- Pointer: as the items. The More button opens the Menu on press; a press elsewhere closes it.
- Keyboard ([WAI-ARIA toolbar](https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/), [[Keyboard Navigation]]): the toolbar is one Tab stop (roving focus); Tab enters on the item that last had focus (the first on first entry); Left and Right (Up and Down in a vertical toolbar) move to the previous and next enabled item and wrap; Home and End go to the first and last; Enter or Space activates; Tab and Shift+Tab leave. Disabled items are skipped. The project documents a shortcut that moves focus to the toolbar from the content (APG recommends it where access is frequent). Escape in the open More menu closes it and returns focus to the More button.
- Desktop icon toolbar ([[ADR-0029 Desktop density and type scale]]): the items are [[Icon Button]]s with no text; a text label is allowed only where the icon alone is ambiguous or the command is the primary action of the window, at most two per toolbar. Commands that belong together form a group; groups are separated by a divider. A toggle command is a toggle [[Icon Button]] (`pressed`), not a [[Switch]]; the desktop form holds no Switch. Every command of the toolbar is also in the [[Menu Bar]] with the same name and shortcut; the toolbar is a shortcut to frequent commands, never the only place. A disabled command is disabled in both.
- Dropdown and combo items (owner decision, 2026-12-03): after a divider a toolbar may hold a dropdown, a [[Choice Picker]] button that picks one option (the shell shown in a preview, a zoom level), or a combo ([[Autocomplete]]); it sits at the end of its group, has the item height and a width fitted to its longest label, and is a view or mode choice, not a command, so it needs no menu entry (a toggle or command still does). The dropdown is a button for the keyboard (see AC-TLB-19); a combo is allowed because it is the last item of its group and the toolbar is left by Tab.
- View groups (owner decision, 2026-12-03): a group may belong to one view or tab. The group exists only while its view is shown (for example the host reacting to the shown-tab event); while the view is not shown the group is hidden, not disabled: it takes no room, no Tab stop and is not in the accessibility tree (AC-TLB-20). The toolkit has no per-item visibility key for this; a general key is added only when a second consumer needs it. Use it for controls that only make sense in one view; a command that works everywhere stays visible and is disabled when it cannot run.
- Touch: tap on 48 dp hit areas in a touch context; no swipe.
- Hidden toolbar: `Hidden` removes the items from the Tab order; a hidden toolbar takes no focus.

## Tooltip and overlay behaviour

Each icon item carries a tooltip on the item itself with its name, and its shortcut in parentheses when it has one ("Undo (Ctrl+Z)") ([[ADR-0004 Tooltip rule]], [[Tooltip]]): 500 ms hover, immediate on keyboard focus, dismissed on press. A labelled button needs one only when its label is truncated or it has a shortcut to show. The toolbar container has no tooltip. The only overlay is the overflow [[Menu]]; it opens below the More button (above for a bottom toolbar, to the side for a vertical one), takes focus on its first item and returns focus to the More button on close.

## Motion

Hide and show fade 200 ms (`short4`) in tess-ui; MD3 slides a floating toolbar out of the way with the scroll (not built; tess-ui fades only). State layers: `short3`. Reduced motion: the fade is immediate. Items moving to overflow on resize change at once without animation.

## Accessibility

- Role: `toolbar` ([WAI-ARIA toolbar](https://www.w3.org/TR/wai-aria-1.2/#toolbar)) with an accessible name ("Actions", "Text formatting") and an orientation. The tre role list of 0.6.11 includes `toolbar` (`tre:docs/reference/node.md`); a project on an older engine uses a `group` with the same name (candidate request below).
- Items: role `button` (toggle items `pressed`); the accessible name is the command name from the visible label or the icon's name, never the shortcut; the shortcut is the key shortcut of the item and appears in the tooltip ([[ADR-0004 Tooltip rule]]); an icon-only item has no visible text.
- More: name "More actions", `expanded` follows the menu.
- Keys: as in Behaviour; labelled and unlabelled items follow the same keys.
- Contrast: icons and labels at least 3 to 1 for icons, 4.5 to 1 for text against the container, in both schemes and for vibrant (WCAG 2.2 SC 1.4.3, 1.4.11).
- The focus ring of an item is not clipped by the toolbar ([[Focus Ring]]).
- A toolbar that changes content (items moved by resize) announces nothing; a disabled state change is read from the item.

## Dark and light

All roles follow the scheme; vibrant `primary_container` and `on_primary_container` invert with it ([[Theme Following the System]]).

## Defaults

Docked, standard (not vibrant), horizontal, `surface_container`, density per container (default 64 dp), no overflow menu until items do not fit, `Label` "Toolbar" in tess-ui (a project sets a real name).

## Acceptance criteria

- [ ] AC-TLB-1 (token test): thickness 64, 40, 32 dp at default, compact, dense; items 40, 32, 28 dp; paddings and gaps equal the Sizing table. Pass: values equal.
- [ ] AC-TLB-2 (geometry check): each item is vertically centred in a docked toolbar at each level (space above equals space below within 0.5 dp) and a trailing text line is centred on the same line. Pass: offsets within 0.5 dp.
- [ ] AC-TLB-3 (geometry check): item hit areas at least 24 dp by 24 dp (48 dp in a touch context) and do not overlap. Pass: bounds at or above limits, zero intersection.
- [ ] AC-TLB-4 (scripted input): the toolbar is exactly one Tab stop; Tab enters on the item that last had focus; Right, Left, Home, End (Down, Up, Home, End in a vertical toolbar) move to the next, previous (both wrapping), first and last enabled item; disabled items are skipped. Pass: focus owner equals after each key.
- [ ] AC-TLB-5 (scripted input): with the available width reduced one item at a time (resize), the item list shows a prefix of the author's order, every other item is a row of the overflow menu in the same order with the same icon, name and disabled state, the More button is present exactly when a row exists. Pass: visible plus menu items equal the full list at every width.
- [ ] AC-TLB-6 (geometry check): at every width no item or text pixel lies outside the toolbar, no two items overlap, and the toolbar paints the same count of visible items as it has non-overflowed items. Pass: zero pixels outside, zero overlap.
- [ ] AC-TLB-7 (scripted input): Enter on the More button opens the menu, focus lands on the first row, Escape closes it and focus returns to the More button; focus on an item that moves into the menu moves to the More button. Pass: focus owner equals at each step.
- [ ] AC-TLB-8 (AT tree assertion): the container has role `toolbar` (today `group`) and a non-empty name; each item has role `button` and a non-empty name; the More button has `expanded` equal to the menu state; a toggle has `pressed`. Pass: all equal.
- [ ] AC-TLB-9 (scripted input): hovering an icon item for 600 ms shows a tooltip equal to its name; keyboard focus shows it at once; press dismisses it; the container shows no tooltip. Pass: visibility and text equal.
- [ ] AC-TLB-10 (token test): docked container `surface_container`, vibrant `primary_container` with icons `on_primary_container`, floating shape `full` and elevation level 3; item state layers 8, 10, 10 percent. Pass: every colour is a role reference, values equal.
- [ ] AC-TLB-11 (contrast script): in light, dark and high contrast, item icons against the container at least 3 to 1, labels at least 4.5 to 1, for standard and vibrant. Pass: ratios at or above limits.
- [ ] AC-TLB-12 (scripted input): with `Hidden` true the items take no Tab stop and are absent from the accessibility tree; fade completes in 200 ms, within one frame with reduced motion simulated. Pass: tree walk and frame counts equal.
- [ ] AC-TLB-13 (geometry check): a labelled toolbar's text label that does not fit ends with an ellipsis and the full label is the accessible name. Pass: ellipsis present, zero pixels outside.
- [ ] AC-TLB-14 (geometry check, desktop sizes): at compact the docked toolbar is 40 dp high with 32 dp items and 20 dp icons; at dense 32 dp high with 28 dp items and 18 dp icons; every item is centred within 0.5 dp and its hit area is at least 24 by 24 dp. Pass: bounds equal.
- [ ] AC-TLB-15 (AT tree assertion, icon items): an icon-only item has role `button`, an accessible name equal to the command name without the shortcut ("Save"), the key shortcut exposed as its key shortcut (`Control+S`), and no visible text; a toggle has `pressed` true or false. Pass: properties equal for every item of the config app toolbar.
- [ ] AC-TLB-16 (scripted input, tooltip): hovering an icon item for 500 ms and focusing it by keyboard each show a tooltip reading the name followed by the shortcut in parentheses ("Save (Ctrl+S)"); an item without a shortcut shows the name only; a labelled item shows a tooltip only when its label is truncated or it has a shortcut ([[Tooltip]] AC-TIP-19: the tip is hidden from the tree and its text is the item's description). Pass: text, delay and tree equal.
- [ ] AC-TLB-17 (scripted input, toggle): Enter or Space on a toggle flips `pressed` once and runs its action; the pressed state shows container `secondary_container` and icon `on_secondary_container` and an unpressed one the plain item colours; the pressed state is not conveyed by colour alone (the `pressed` property is set and the tooltip says "on" or "off", for example "Apply as I edit, on"). Pass: state, colours and property equal in light and dark.
- [ ] AC-TLB-18 (geometry check, groups): items of one group have the item gap; a divider (1 dp wide, `outline_variant`, as high as an item minus 8 dp) with a `space.3` gap on each side separates two groups; a divider is not focusable and arrow keys skip it; overflow moves whole items, from the end, and a divider that would end a visible run or start the menu is dropped. Pass: rectangles equal, focus order skips dividers.
- [ ] AC-TLB-19 (scripted input, dropdown item): a [[Choice Picker]] button (a dropdown) after a divider is one roving stop: Left and Right move past it as past a button, Enter, Space and Alt+Down open its list and Escape closes it with focus back on the button; its name is the choice label and its value the current option; it opens a popup at the density of the toolbar ([[Spacing and Density]]). A combo item ([[Autocomplete]]) takes Left, Right, Home and End as caret keys while it has focus and the toolbar is left by Tab or by Escape; it is always the last item of its group. Pass: focus owner and open state after each key.
- [ ] AC-TLB-20 (scripted input, view groups): a group that belongs to one view or tab exists only while that view is shown (the host builds it on the shown-tab event, for example the tess-ui `Dock.on_shown`); while it does not exist it is absent, not disabled: its items and its divider take no room, are out of the Tab and arrow order, and are absent from the accessibility tree and from the overflow menu; showing the view brings the group back in the same frame without moving the other items more than the group's own width; hiding it while one of its items has focus moves focus to the first remaining item. Pass: rectangles, focus order and tree equal in both states.

## Status in code

| Project | Path | Status per spec |
|---|---|---|
| tess-ui | `tess-ui:src/tess_ui/views/Toolbar_View.tdl`, `tess-ui:src/tess_ui/views/Toolbar_Stylesheet.tdl`, `tess-ui:src/tess_ui/widgets/navigation.py` | partly meets. Docked and floating, vertical, vibrant, icon items with name and tooltip, `Fit` overflow into a Menu, action button, `Hidden`, `Focus_Group: both` (one Tab stop, arrows wrap, Home and End); thickness 64 dp fixed (AC-TLB-1 partly: default only, no density); `Fit` assumes 44 px per item and 48 px for More, so it fails for compact, dense and labelled buttons (AC-TLB-5, AC-TLB-6); role `group` not `toolbar` (AC-TLB-8); no pinned items; slide-away not built; docked padding 16 and gap 8 (the group gap is 4); icons only, no labelled buttons (AC-TLB-13); focus return to More not read (AC-TLB-7 unmeasured) |
| tess-ui | `tess-ui:apps/shell_config/src/tess_shell_config/Views/Main_View.tdl` (container `toolbar`) | partly meets: hand-built Container of seven controls (text buttons and a Switch; read at `origin/main`, not run); no `Focus_Group` so seven Tab stops (AC-TLB-4 fails); no overflow rule (AC-TLB-5, AC-TLB-6 fail at narrow widths); height 56 dp (AC-TLB-1 and AC-TLB-14 fail); text buttons instead of icon buttons with tooltips (AC-TLB-15, AC-TLB-16 fail); role `group` named "Actions" (AC-TLB-8 partly); title ellipsis meets AC-TLB-13; buttons have name and description. The owner's feedback of 2026-11-28 asks for the icon form; the command split between menu bar and toolbar is in [[Config App Layout]] |
| tess-shell | none (the shell has module bars, not toolbars; see [[Bar]]) | absent |
| tre | `tre:docs/reference/node.md` | not applicable as a component: no toolbar primitive. The role list of 0.6.11 in `node.md` includes `toolbar` (read on `origin/main`); whether a released tre ships it and whether tess-ui sets it were not checked |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| Thickness 64, 40, 32 dp; items 40, 32, 28 dp | desktop density; the compact and dense toolbars are one item plus a 4 or 2 dp padding on each side | [[ADR-0029 Desktop density and type scale]] (amends [[ADR-0002 Desktop density levels and target sizes]]) |
| Labelled variant (text buttons, an optional Switch in the trailing slot), now limited to commands whose icon is ambiguous or that are the primary action of the window | desktop commands need visible names only where an icon cannot carry the meaning | none (Tesserae-only variant) |
| Desktop icon toolbar: thickness 40 dp at compact and 32 dp at dense (MD3 64 dp), dense icon 18 dp, toggle buttons with a `pressed` state, tooltip with name and shortcut | The owner's feedback on the config app: the top bar of text buttons is not a toolbar and the sizes read as mobile; a desktop toolbar is a row of compact icon buttons with tooltips | [[ADR-0029 Desktop density and type scale]] |
| Overflow always by menu, never scroll or wrap | no hidden or clipped command (chapter 10 rule 3) | none (chapter 10) |
| Roving focus with Home, End and wrap; one Tab stop | WAI-ARIA toolbar, desktop keyboard-first | none |
| Fade, not slide, to hide | engine has no scroll-linked slide | none (code limit) |
| Compact and dense text follow the desktop type scale (body_medium 14/20, body_dense 13/18; title_dense for labels) | Desktop density: text must match 32 and 28 dp controls | [[ADR-0029 Desktop density and type scale]] |
| A dropdown or combo item at the end of a group, and view groups that are hidden, not disabled, while their view is not shown | desktop tools bind a view option (the shell shown in a preview) to the toolbar of its view; the owner asked for it after testing the configuration application 0.1.0 (2026-12-03); MD3 toolbars hold icon buttons only | none (owner decision, [[Config App Layout]]) |

## Sources

- [Material Web top app bar tokens](https://github.com/material-components/material-web/blob/main/tokens/versions/v0_192/_md-comp-top-app-bar-small.scss) are not toolbar tokens; the MD3 toolbar has no Material Web token file ([listing of v0_192](https://github.com/material-components/material-web/tree/main/tokens/versions/v0_192)) and the Android docs have no toolbar page at the tested path, so docked 64 dp, floating elevation and the vibrant colours rest on `tess-ui:docs/components/toolbars.md` #needs-verification.
- [WAI-ARIA Authoring Practices: toolbar](https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/): one Tab stop, arrows, Home and End, optional wrap, name by label, avoid controls needing the arrow keys, shortcut to reach the toolbar.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) SC 1.4.3, 1.4.11, 2.1.1, 2.5.8.
- Code: `tess-ui:docs/components/toolbars.md`, `tess-ui:src/tess_ui/views/Toolbar_View.tdl`, `tess-ui:docs/guide/view-language.md` (`Focus_Group`), `tess-ui:apps/shell_config/src/tess_shell_config/Views/Main_View.tdl`, `tre:docs/reference/node.md`.
- Candidate requests: engine roles `toolbar` and `status` (tre); `Toolbar` accepting labelled buttons, pinned items and measured overflow (tess-ui); `Fit` using measured widths (tess-ui).
