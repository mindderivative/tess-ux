---
title: Breadcrumb
type: component
status: draft
owner: phil
created: 2026-12-07
updated: 2026-12-08
tags: [component, navigation, breadcrumb, tesserae-specific]
related: ["[[Link]]", "[[Button]]", "[[Menu]]", "[[Menu Item]]", "[[Tabs]]", "[[Toolbar]]", "[[Top App Bar]]", "[[File Dialog]]", "[[Pagination]]", "[[Navigation Rail]]", "[[Tooltip]]", "[[Icon Button]]", "[[Keyboard Navigation]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[Iconography]]", "[[State Layers]]", "[[Focus Ring]]", "[[10 Layout Overflow and Scrolling]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[UXREQ-004 Accessibility roles]]", "[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0029 Desktop density and type scale]]"]
depends_on: ["[[Button]]", "[[Menu]]", "[[Spacing and Density]]", "[[State Layers]]", "[[Focus Ring]]", "[[10 Layout Overflow and Scrolling]]"]
---

# Breadcrumb

> [!info] Summary
> A one-line trail of the places that lead to the current one (a folder path, a settings path), each ancestor a link, the last item the current place; items in the middle collapse into an overflow item that opens a Menu when the trail does not fit. A Tesserae element with no Material Design 3 counterpart (MD3 has no breadcrumb; the nearest MD3 parts are the [text button](https://m3.material.io/components/buttons/overview) and the [menu](https://m3.material.io/components/menus/overview)). Status in code: see the last sections.

## Purpose

Shows where the user is in a hierarchy and lets them jump to any ancestor in one step, without walking up one level at a time.

## When to use and not

- Use when: the content has a hierarchy of at most a dozen levels that the user can climb (folders, nested settings pages, a document outline path) and the current place is not already visible in a tree.
- Do not use when: the user must edit or paste a path (use a [[Text Field]]; the [[File Dialog]] keeps a path field beside its trail); the items are sibling views (use [[Tabs]]); the items are top-level destinations (use [[Navigation Rail]]); the steps are a sequence (a wizard or a progress control).
- A trail has at least 2 items; a single item is the current place and needs no trail.
- Not specified in v1: editing the path by double click or typing (a double click does nothing different from two clicks), drag and drop onto an item, a context menu on an item.

## Anatomy

1. Container: one row, role `navigation` named "Breadcrumb" (a `group` until the engine has the role).
2. Item (link): a text-[[Button]] look, label in the body role; every item but the last.
3. Separator: a `chevron_right` icon between items (the Trail variant) or a "/" character (the Path variant); decorative.
4. Current item: the last item, plain text in `on_surface`, not a link, not focusable.
5. Overflow item: a button labeled "…" (U+2026) that stands for the hidden middle items and opens a [[Menu]].
6. State layer and focus ring of each interactive part ([[State Layers]], [[Focus Ring]]).

Keys for tess-ui (stable names): `Items` (list of `{Name, Value}`, root first), `Variant` (`TRAIL`, `PATH`), `Label` (accessible name, default "Breadcrumb"), `Max_Item_Width` (dp, default 160), `Overflow_Label` (accessible name of the overflow item, default "More items"), `On_Navigate` (event with `Value` and `Index` of the chosen item).

## Variants

| Variant | Use | Differences |
|---|---|---|
| `TRAIL` (default) | settings paths, hierarchies of named pages | separator is the `chevron_right` icon; labels as given |
| `PATH` | file system paths | separator is the character "/" in `on_surface_variant`; the first item of an absolute path is the root, labeled "/", and no separator follows it; a path under the home folder starts with "~". Linux paths only ([[ADR-0031 Platform scope, Linux only until the frameworks are stable]]); not editable in v1 |

## States

State layer percentages from [[State Layers]]: hover 8, focus 10, pressed 10 percent; disabled content 38 percent. Item and overflow states follow the [[Button]] text variant.

| State | Visual change | Token values |
|---|---|---|
| Item rest | label `primary`, no container | [[Button]] text variant |
| Item hover, focus, pressed | state layer 8, 10, 10 percent in the label color; focus shows the ring | [[State Layers]], [[Focus Ring]] |
| Item disabled | label `on_surface` at 38 percent; no focus, pointer or key; stays in the trail | [[State Layers]] |
| Current item | label `on_surface` in the prominent weight (label role, 500); no state layer, no ring, no pointer response, default arrow cursor | [[Typography]] |
| Separator | icon or "/" in `on_surface_variant`; hidden from the accessibility tree | [[Color Roles]] |
| Overflow rest, hover, focus, pressed | as an item; while its menu is open the state layer 10 percent stays | [[Button]] text variant |
| Truncated item | label ends with "…"; plain tooltip with the full label | [[ADR-0004 Tooltip rule]] |

The current item differs from the links by weight and by being inert and not focusable, not by color alone (WCAG 2.2 SC 1.4.1).

## Tokens used

[[Color Roles]]: `primary` (item and overflow label), `on_surface` (current item), `on_surface_variant` (separator), `secondary` (focus ring). [[Typography]]: items `body_medium` (`body_dense` at dense), current item `label_large` (`title_dense` at dense, [[ADR-0029 Desktop density and type scale]]). [[Shape]]: items `shape.full`. [[Elevation]]: level 0. [[Motion]]: layer fade as [[Button]]. [[Spacing and Density]]: heights, paddings, gap. [[Iconography]]: `chevron_right` at 18 dp (16 dp dense) as the [[Button]] icon.

## Sizing and density

| Level | Height | Item padding (horizontal) | Separator icon | Gap around a separator | Overflow item min width | Label role |
|---|---|---|---|---|---|---|
| default | 40 dp | 12 dp | 18 dp | 2 dp | 40 dp | `body_medium` 14/20 |
| compact | 32 dp | 8 dp | 18 dp | 2 dp | 32 dp | `body_medium` 14/20 |
| dense | 28 dp | 8 dp | 16 dp | 2 dp | 28 dp | `body_dense` 13/18 |

- Heights follow [[Button]] (40, 32, 28 dp); item paddings follow its text variant. The label is centered vertically.
- Every item's hit area is at least 24 dp by 24 dp (WCAG 2.2 SC 2.5.8, [[ADR-0002 Desktop density levels and target sizes]]); in a touch context 48 dp high, items then spaced so that hit areas do not overlap.
- Maximum item width 160 dp (`Max_Item_Width`), a design choice #needs-verification-as-design-choice; longer labels truncate (see Layout and overflow).
- Window size class: the trail never changes form with the size class; only the collapse rule responds to the width.

## Dimensions and defaults

Values agree with Sizing and density. Paddings follow [[Button]]; the separator gap, the maximum item width and the current item weight are Tesserae choices #needs-verification-as-design-choice. tess-ui has no Breadcrumb element; the [[File Dialog]] builds its own crumbs.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| container | height | `density.control_height` | 40 | 32 | 28 | [[Button]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| container | padding | `space.0` | 0 0 0 0 | 0 0 0 0 | 0 0 0 0 | [[Breadcrumb]] Anatomy (items touch the container edge) | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| container | margin | - | N/A: the parent places the trail | N/A: same as the default level | N/A: same as the default level | [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (margin) |
| container | gap | `space.1` | 2 | 2 | 2 | design choice, proposed ADR: breadcrumb spacing and item width, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| container | border width | - | 0 | 0 | 0 | [[Breadcrumb]] Tokens used (no border drawn) | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| container | border color | - | N/A: the container draws no border | N/A: same as the default level | N/A: same as the default level | [[Breadcrumb]] States | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| container | corner radius | `shape.none` | 0 | 0 | 0 | [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| container | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (shadows) |
| item | height | `density.control_height` | 40 | 32 | 28 | [[Button]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| item | min width | - | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[ADR-0002 Desktop density levels and target sizes]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| item | min height | - | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[ADR-0002 Desktop density levels and target sizes]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (min_height) |
| item | padding | `space.4`, `space.3` | 0 12 0 12 | 0 8 0 8 | 0 8 0 8 | [[Button]] (text variant padding), [[ADR-0002 Desktop density levels and target sizes]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| item | corner radius | `shape.full` | 20 | 16 | 14 | [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| item | font | `body_medium` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]]; dense: [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| current item | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]]; dense `title_dense`: [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| current item | padding | `space.4`, `space.3` | 0 12 0 12 | 0 8 0 8 | 0 8 0 8 | as the item, so that the label does not shift when an item becomes current, [[Button]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| overflow item | min width | - | 40 | 32 | 28 | [[Breadcrumb]] Sizing and density | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| separator | icon size | - | 18 | 18 | 16 | [[Button]] (icon size), [[Iconography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (width, height of the svg node) |
| separator, path | font | `body_medium` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[Typography]]; dense: [[ADR-0029 Desktop density and type scale]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| focus ring | border width | - | 3 | 3 | 3 | [[Focus Ring]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| focus ring | border color | `secondary` | `secondary` | `secondary` | `secondary` | [[Focus Ring]], [[Color Roles]] | tess-ui: n/a: element absent in tess-ui; tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |

## Layout and overflow

- One row, never wraps; the container has `Min_Width 0` so it shrinks before it pushes its siblings ([[10 Layout Overflow and Scrolling]]). Items are start-aligned and vertically centered.
- Collapse rule (from the full trail, widths measured, no animation): if the trail fits, every item shows. If not, the overflow item takes the place after the first item and hides the items that follow the first, one at a time and in trail order, until the rest fits; the items nearest the current item stay longest. The first item and the last (current) item always show. The overflow item is absent when nothing is hidden. The first item is kept so that the user always sees the root (the root of the settings, the "/" of a path).
- Truncation: a label wider than `Max_Item_Width` ends with "…" (end ellipsis, never middle: each item is one segment) and carries a plain tooltip with the full label. When even the first item, the overflow item and the last item do not fit, the last item truncates first, then the first, each down to a minimum label width of 48 dp; below that the container clips at its end edge and the host should give the trail more room #needs-verification.
- The separator before a truncated item stays; a separator never starts or ends the trail; no separator follows the "/" root of the Path variant.
- Right-to-left: the trail order and the chevron mirror ([[14 Accessibility Basics]]); the overflow item keeps its place after the first item.
- No scrollbar and no horizontal scroll: the overflow menu is the way to the hidden items ([[Menu]]). The [[Tabs]] rule (scroll) does not apply because the trail is a path, not a set of peers.

## Behavior

- Pointer: a press and release on a link item or on the overflow item activates it; a press that leaves the item before release does not; the current item and separators take no pointer input; the pointer is a hand over interactive items only. One activation raises one `On_Navigate`.
- Keyboard ([[Keyboard Navigation]]): every link item and the overflow item is a Tab stop, in trail order (no roving group: a trail is short and the controls are links; this differs from [[Toolbar]] and [[Pagination]]). Enter and Space activate a link item; Enter, Space and Down Arrow on the overflow item open its menu with the first hidden item highlighted. The current item and disabled items are not Tab stops. Arrow keys, Home and End are not bound by the trail.
- Focus after activation: the trail is rebuilt by the host; if the focused item is now the current item or was removed, focus moves to the nearest remaining link item before it, and when none exists to the next focusable control after the trail (focus is never lost to the window). If the host moves focus into the content it opened, that rule yields to the host.
- Touch: tap; the overflow item and items have 48 dp hit areas in a touch context.

## Tooltip and overlay behavior

A tooltip is on the item that carries it, never on the trail ([[ADR-0004 Tooltip rule]], [[Tooltip]]): a truncated item shows its full label; the overflow item shows "More items" (it has no label of its own); a short, untruncated item shows none. The overflow item opens one [[Menu]] anchored below it, start-aligned, as [[Menu]] Layout and overflow states: items are the hidden items in trail order, plain [[Menu Item]]s, labels truncated by the Menu's rule with the full name as the accessible name. Choosing an item closes the menu and raises `On_Navigate`; Escape closes the menu and returns focus to the overflow item; Tab closes it and moves focus on ([[Menu]] AC-MEN-11).

## Motion

None for the trail: a width change collapses or expands items in the same frame, with no slide. The state layer fades as [[Button]]; the menu fades as [[Menu]]. Reduced motion: no change needed.

## Accessibility

- Roles: container `navigation` named "Breadcrumb" (WAI-ARIA [breadcrumb pattern](https://www.w3.org/WAI/ARIA/apg/patterns/breadcrumb/)); the engine has no `navigation` role today, so it is a `group` until [[UXREQ-004 Accessibility roles]] lands; inside, a `list` with one `listitem` per shown item. Link items are role `link` (they go somewhere) even though drawn as text buttons; tess-ui's Button sets `role="button"` unless overridden #needs-verification. The overflow item is a `button` named "More items" with the count of hidden items as its description; its menu is a `menu` of `menuitem`s. Separators are hidden from the tree. The current item is a `listitem` holding the text with `current` set to `page` (the engine has `current`; on a text node #needs-verification).
- Names: each link is named by its label; a label is the place's name ("Documents", not "Up one level"). A second `navigation` landmark on a page has a different name.
- Announcements: none for activation or collapse; the destination announces itself.
- Keys: as Behavior. Contrast: item and overflow labels on the surface at least 4.5 to 1; the separator icon and focus ring at least 3 to 1 (WCAG 2.2 SC 1.4.3, 1.4.11); disabled is exempt.
- Target size 24 dp minimum; focus ring 3 dp, 2 dp offset, not clipped ([[Focus Ring]]).

## Dark and light

All colors are roles and follow the scheme ([[Theme Following the System]]); the contrast criteria run in light, dark and high contrast.

## Defaults

`Variant` `TRAIL`, `Label` "Breadcrumb", `Max_Item_Width` 160, `Overflow_Label` "More items", density per container, all links enabled, the last item current.

## Acceptance criteria

- [ ] AC-BRC-1 (token test): height 40, 32, 28 dp at default, compact, dense; item padding 12, 8, 8 dp; separator icon 18, 18, 16 dp; gap 2 dp; label 14/20, 14/20, 13/18 (current item weight 500); radius 20, 16, 14. Pass: values equal.
- [ ] AC-BRC-2 (geometry check): every link, the overflow item and the current item has a box at least 24 by 24 dp (48 dp high in a touch context) and no two interactive boxes overlap; labels are centered vertically within 0.5 dp. Pass: bounds at or above limits, zero intersection.
- [ ] AC-BRC-3 (scripted input): with 4 links and a current item, Tab visits the 4 links in order and then leaves the trail (the current item is not a stop); Shift+Tab reverses; Left, Right, Home and End do nothing; Enter and Space each activate a focused link once. Pass: focus order and `On_Navigate` counts equal.
- [ ] AC-BRC-4 (scripted input): a pointer press and release on a link activates it once; press with release outside does not; the current item, a separator and a disabled link take no click, focus or key. Pass: activation counts equal.
- [ ] AC-BRC-5 (geometry check): for trails of 3, 6 and 10 items at widths from full down to the minimum, every width shows the first and the last item; when the trail does not fit, the overflow item sits second and hides the items next after the first, hidden count is the least that makes the rest fit; when it fits, no overflow item exists. Pass: shown and hidden lists equal.
- [ ] AC-BRC-6 (geometry check): at a width where only first, overflow item and last fit with a last label of 400 dp natural width, the last label ends with "…" and no pixel lies outside the container. Pass: ellipsis present, zero overflow pixels.
- [ ] AC-BRC-7 (scripted input): Enter, Space, Down Arrow or a click on the overflow item opens one Menu below it listing the hidden items in trail order with the first highlighted; choosing one raises `On_Navigate` once with its `Value` and closes the menu; Escape returns focus to the overflow item. Pass: menu rows, event count and focus owner equal.
- [ ] AC-BRC-8 (scripted input): hover for 500 ms on an item whose label exceeds `Max_Item_Width` shows a tooltip equal to the full label; a short item and the trail show none; the overflow item shows "More items". Pass: tooltip text per case equal.
- [ ] AC-BRC-9 (scripted input): after activating the item next to the current item, focus is on the nearest link before the new current item, or on the next control after the trail when none; focus is never on a removed node. Pass: focus owner equals.
- [ ] AC-BRC-10 (token test): rest label `primary`, current item `on_surface`, separator `on_surface_variant`, disabled `on_surface` at 38 percent; state layers 8, 10, 10 percent; ring `secondary` 3 dp. Pass: role references and values equal.
- [ ] AC-BRC-11 (pixel check): the current item differs from a link in a grayscale render (weight, no hover or ring), not by color alone. Pass: renders differ.
- [ ] AC-BRC-12 (AT tree assertion): the container is `navigation` (or `group`) named "Breadcrumb"; links are `link` (or `button` where the toolkit cannot set the role); the current item has `current` equal to `page`; separators are absent; the overflow item is a `button` named "More items" and its menu a `menu`. Pass: all equal.
- [ ] AC-BRC-13 (scripted input): the Path variant with `/data/projects/Docs` shows "/", "data", "projects", "Docs" with a "/" separator between the last three and none after the root; a double click on an item activates it twice and opens no editor. Pass: shown text and event counts equal.
- [ ] AC-BRC-14 (contrast script): in light, dark and high contrast the link and overflow labels meet 4.5 to 1 against the surface and the separator and ring 3 to 1. Pass: ratios at or above limits.
- [ ] AC-BRC-15 (scripted input): in a right-to-left layout the first item is at the right end, chevrons point left and the collapse rule keeps first, overflow item and last. Pass: positions and glyphs equal.

## Status in code

| Project | Path | Status per spec |
|---|---|---|
| tess-ui | `tess-ui:src/tess_ui/breadcrumb.py`, `tess-ui:src/tess_ui/views/Breadcrumb_View.tdl`, `tess-ui:src/tess_ui/views/Breadcrumb_Stylesheet.tdl`, `tess-ui:docs/components/breadcrumb.md`, `tess-ui:tests/test_breadcrumb.py` | partly meets, read at `github/main`, not run: the `Breadcrumb` view is shipped with `Items`, `Variant`, `Label`, `Max_Item_Width`, `Overflow_Label`, `Value`, `Index` and `On_Navigate`. Confirmed from tests (13 of 15): AC-BRC-1 (tokens, heights, padding, icon, 2 dp gap), AC-BRC-2, AC-BRC-3, AC-BRC-4, AC-BRC-5, AC-BRC-6, AC-BRC-7, AC-BRC-8, AC-BRC-9, AC-BRC-10 (link, current and separator roles; the 38 percent disabled opacity is in the stylesheet, state layer percentages and the `secondary` 3 dp ring are not asserted), AC-BRC-11, AC-BRC-12 (navigation, list, `current: page`, overflow button named "More items"; the role of the menu is not asserted #needs-verification), AC-BRC-13. Fail: AC-BRC-15 (no right-to-left mirroring, listed as not built in `tess-ui:docs/components/breadcrumb.md`). Not determined without running: AC-BRC-14 (no contrast test) |
| tess-shell | none | absent (searched `tess-shell/src` for "breadcrumb" and "crumb": no hits) |
| tre | `tre:docs/reference/node.md` | not applicable: the engine supplies `link`, `list`, `listitem`, `menu` and `current`, no `navigation` role ([[UXREQ-004 Accessibility roles]]) |

The [[File Dialog]] Layout rule collapses the leading crumbs including the first; this note keeps the first item. Whether the File Dialog now uses the `Breadcrumb` view was not found at `github/main` (no reference in `tess-ui:src/tess_ui/views/FileDialog_View.tdl`) #needs-verification.

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| The element exists although MD3 has no breadcrumb | hierarchy navigation for desktop apps | none (Tesserae element) |
| Heights 40, 32, 28 dp and a 24 dp minimum hit area | desktop density and target size | [[ADR-0002 Desktop density levels and target sizes]] |
| Compact and dense text follow the desktop type scale (`body_dense` 13/18, `title_dense`) | text must match 32 and 28 dp controls | [[ADR-0029 Desktop density and type scale]] |
| Every link is a Tab stop, with no roving group | a trail is short and its items are links, not tools | none |
| Space activates a link item (the [[Link]] note binds Enter only) | the items are text buttons; one rule for all trail controls | none |

## Sources

- No MD3 breadcrumb: the m3.material.io pages could not be fetched #needs-verification; item look from the text variant of [[Button]].
- [WAI-ARIA Authoring Practices: breadcrumb](https://www.w3.org/WAI/ARIA/apg/patterns/breadcrumb/): `navigation` landmark with a label, an ordered list of links, `aria-current="page"` on the current item.
- [WAI-ARIA 1.2 `aria-current`](https://www.w3.org/TR/wai-aria-1.2/#aria-current).
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) SC 1.4.1, 1.4.3, 1.4.11, 2.4.8, 2.5.8.
- Code: `tess-ui:src/tess_ui/views/FileDialog_View.tdl`, `tess-ui:docs/components/file-dialogs.md`; engine roles: [[UXREQ-004 Accessibility roles]].
