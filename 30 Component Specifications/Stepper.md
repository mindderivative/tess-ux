---
title: Stepper
type: component
status: draft
owner: phil
created: 2026-12-07
updated: 2026-12-08
tags: [component, navigation, stepper, wizard]
related: ["[[Tabs]]", "[[Progress Indicator]]", "[[Pagination]]", "[[Button]]", "[[Icon Button]]", "[[Forms and Settings]]", "[[Validation]]", "[[Dialog]]", "[[Error States]]", "[[Tooltip]]", "[[Keyboard Navigation]]", "[[Accessibility Tree]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[State Layers]]", "[[Focus Ring]]", "[[Iconography]]", "[[10 Layout Overflow and Scrolling]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[ADR-0002 Desktop density levels and target sizes]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0029 Desktop density and type scale]]", "[[Deviations from MD3]]"]
depends_on: ["[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[State Layers]]", "[[Focus Ring]]", "[[10 Layout Overflow and Scrolling]]", "[[Progress Indicator]]"]
---

# Stepper

> [!info] Summary
> Shows where the user is in an ordered sequence of steps (a setup flow or wizard): a marker and label per step, connectors between them, a state per step, horizontal or vertical, with a compact "Step 2 of 5" form. A Tesserae element with no Material Design 3 counterpart (the MD3 component set has no stepper; the Material Design 2 stepper guidance was not read #needs-verification). Status in code: see Status in code.

## Purpose

Tells the user how long a flow is, which step is current, which are done, which have a problem, and (when the flow allows) lets them go back to a step.

## When to use and not

- Use when: a task has 2 to 7 ordered steps that the user completes in sequence and that the user must see as a whole (first-run setup, export, a migration).
- Do not use when: the views are peers, not a sequence (use [[Tabs]]); the flow is a fraction of one operation (use a [[Progress Indicator]]); the content is numbered result pages ([[Pagination]]); the flow is one form ([[Forms and Settings]]).
- Wizard in a [[Dialog]]: the stepper sits at the top of the dialog content and the host's Back and Next are the dialog actions. The [[Dialog]] note sends tasks with many steps to a page: up to 5 steps in a dialog, more on a page #needs-verification-as-design-choice.
- More than 7 steps: use the vertical form or the compact form.

## Anatomy

1. Container (role `list`, name "Steps" unless the host names it, for example "Setup").
2. Step (role `listitem` holding a `button`): the hit area with state layer, marker, label, optional description.
3. Marker: a circle with the step number, an author icon (key `Icon`), a check (completed), an alert glyph (error) or a dash (skipped).
4. Label: one line. Description (optional): one line under the label, `body_small`; for an error step it holds the error text instead.
5. Connector: a line from one step to the next (horizontal: between the steps; vertical: below the marker).
6. Compact form: text "Step 2 of 5", the current label and a 4 dp determinate bar; no step buttons.

Not part of the stepper: Back, Next, Finish and Cancel. They are ordinary [[Button]]s of the host (see Behavior). The panel of a step is the host's: below a horizontal stepper, beside a vertical one.

Keys (tess-ui style, stable names): `Steps` (list), `Current` (INT, 1-based, default 1), `Orientation` (`HORIZONTAL` default, `VERTICAL`), `Linear` (BOOL, default true), `Compact` (BOOL, default false: forces the compact form; narrow places choose it too), `On_Select` (event, argument the 1-based index). Per step: `Label`, `Description`, `Icon`, `State` (`NOT_STARTED`, `CURRENT`, `COMPLETED`, `ERROR`, `DISABLED`, `SKIPPED`), `Error_Text`, `Optional` (BOOL). `State` of the current step is `CURRENT` and follows `Current`; the host sets the others #needs-verification-as-design-choice.

## Variants

| Variant | Use | Differences |
|---|---|---|
| Horizontal (default) | flows of 2 to 7 steps in a wide place | marker, then label; connectors fill the space between steps |
| Vertical | many steps, narrow and tall places, descriptions | markers in a column, label and description to the end side, connector below the marker |
| Compact | narrow places (see Layout) | "Step 2 of 5", current label, 4 dp bar; read-only |
| Linear (`Linear` true) | steps must be done in order | selectable: steps before the current one (completed, skipped, error) and the current one; later steps are not |
| Non-linear (`Linear` false) | steps are independent (settings groups) | every step except `DISABLED` is selectable |
| Number or icon marker | default number; `Icon` when a glyph carries meaning | the glyph or number sits inside the circle |

The Linear rule extends the owner's brief (only completed and current): an `ERROR` or `SKIPPED` step before the current one is also selectable so that the user can go back to fix it.

## States

State layer percentages from [[State Layers]]: hover 8, focus 10, pressed 10 percent; disabled content 38 percent. A step is never told apart by color alone (AR-18): each state has its own glyph or text.

| State | Marker | Label and text | Also |
|---|---|---|---|
| Not started | no fill, 1 dp `outline` ring, number in `on_surface_variant` | label `on_surface_variant` | connector before it `outline_variant` |
| Current | fill `primary`, number `on_primary` | label `on_surface`, prominent weight 700 | `current` equals `step`; connector before it `primary` |
| Completed | fill `primary`, check glyph `on_primary` | label `on_surface` | connector after it `primary` |
| Error | fill `error`, alert glyph `on_error` | label `error`; error text line `error`, `body_small` | `invalid` true; description is the error text; text never replaced by color |
| Skipped | no fill, 1 dp `outline` ring, dash glyph `on_surface_variant` | label `on_surface_variant`, word "Skipped" as description | selectable like completed |
| Disabled | ring and content `on_surface` at 38 percent | label `on_surface` at 38 percent | no focus, pointer or key |
| Hover, focus, pressed | state layer 8, 10, 10 percent on the step, in `on_surface` | | focus ring on the step ([[Focus Ring]]) |
| Unavailable (Linear, later step) | as its own state | as its own state | no hover layer, no pointer reaction, skipped by arrows, `disabled` in the tree |

An `Optional` step shows "Optional" as its description. The error text states what is wrong and what is allowed ([[Validation]], rule 6).

## Tokens used

[[Color Roles]] as in States; `surface` behind. [[Typography]]: marker number `label_medium` (`label_small` at dense), label `label_large` (`title_dense` at dense), description `body_small` ([[ADR-0029 Desktop density and type scale]]). [[Shape]]: markers and step layer `shape.full`. [[Elevation]]: none. [[Motion]]: fills `short3`. [[Spacing and Density]]: `density.control_height`, `density.icon_label_gap`, `space.*`, `target.min`. [[Iconography]]: marker glyphs.

## Sizing and density

| Level | Step height | Step height with description | Marker | Marker glyph | Connector thickness | Connector min length |
|---|---|---|---|---|---|---|
| default | 40 dp | 40 dp | 28 dp | 18 dp | 2 dp | 16 dp |
| compact | 32 dp | 36 dp | 24 dp | 16 dp | 2 dp | 16 dp |
| dense | 28 dp | 34 dp | 20 dp | 16 dp | 1 dp | 12 dp |

- The step's hit area is the whole step (marker, label, description, padding), at least 24 dp by 24 dp at every level (`target.min`, WCAG 2.2 SC 2.5.8); 48 dp high in a touch context ([[ADR-0002 Desktop density levels and target sizes]]).
- Height with description is the label line plus the 16 dp description line, never below the level's control height (derived).
- Marker, label and description are centered on the step's middle line; the connector meets the marker's center line.

## Dimensions and defaults

Values agree with Sizing and density. Marker, connector and step sizes are Tesserae choices #needs-verification-as-design-choice; fonts follow [[ADR-0029 Desktop density and type scale]]. Vertical form: connector thickness is its width and its minimum length its height.

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| container | height | `density.control_height` | 40 | 32 | 28 | [[Spacing and Density]] | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (node property) |
| container | padding | - | 0 0 0 0 | 0 0 0 0 | 0 0 0 0 | [[Stepper]] Anatomy (steps touch the container edge) | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (node property) |
| container | margin | - | N/A: the parent places the control | N/A: same as the default level | N/A: same as the default level | [[Spacing and Density]] | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (node property) |
| container | gap | `space.3`, `space.2` | 8 | 8 | 4 | [[Spacing and Density]], design choice, proposed ADR: stepper dimensions by density | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (node property) |
| container | border width | - | 0 | 0 | 0 | [[Stepper]] States (no border drawn) | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (node property) |
| container | border color | - | N/A: the container draws no border | N/A: same as the default level | N/A: same as the default level | [[Stepper]] States | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (node property) |
| container | corner radius | `shape.none` | 0 | 0 | 0 | [[Shape]] | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (node property) |
| container | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (shadows) |
| step | min width | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| step | min height | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (min_height) |
| step, with description | height | - | 40 | 36 | 34 | [[Stepper]] Sizing and density, design choice, proposed ADR: stepper dimensions by density | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| step | padding | `space.3`, `space.2` | 0 8 0 8 | 0 8 0 8 | 0 4 0 4 | [[Spacing and Density]], design choice, proposed ADR: stepper dimensions by density, [[Spacing and Density]] | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (padding) |
| step | corner radius | `shape.full` | 20 | 16 | 14 | [[Shape]] (the state layer is a pill) | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| marker, label gap | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |
| marker | height | - | 28 | 24 | 20 | [[Spacing and Density]], design choice, proposed ADR: stepper dimensions by density | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| marker | min width | - | 28 | 24 | 20 | [[Spacing and Density]], design choice, proposed ADR: stepper dimensions by density (a circle) | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| marker | corner radius | `shape.full` | 14 | 12 | 10 | [[Shape]] (circle) | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (corner_radius) |
| marker | border width | - | 1 | 1 | 1 | [[Spacing and Density]], design choice, proposed ADR: stepper dimensions by density (not started and skipped ring) | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (border_width) |
| marker | border color | `outline` | `outline` | `outline` | `outline` | [[Color Roles]], [[Stepper]] States | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (border_color) |
| marker | icon size | - | 18 | 16 | 16 | [[Iconography]], design choice, proposed ADR: stepper dimensions by density | tess-ui: via widget icon size; tess-shell: n/a: element absent in tess-shell; tre: yes (width, height of the svg node) |
| marker | font | `label_medium` | 12/16/500/0.5 | 12/16/500/0.5 | `label_small` 11/16/500/0.5 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| label | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | `title_dense` 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| label, current | font | `label_large` | 14/20/700/0.1 | 14/20/700/0.1 | `title_dense` 13/18/700/0.1 | [[Typography]] (prominent weight 700) | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| description | font | `body_small` | 12/16/400/0.4 | 12/16/400/0.4 | 12/16/400/0.4 | [[Typography]] | tess-ui: via type role in the theme; tess-shell: n/a: element absent in tess-shell; tre: yes (font_size, font_weight, line_height) |
| connector | height | - | 2 | 2 | 1 | [[Spacing and Density]], design choice, proposed ADR: stepper dimensions by density | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| connector | min width | - | 16 | 16 | 12 | [[Spacing and Density]], design choice, proposed ADR: stepper dimensions by density | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (min_width) |
| compact bar | height | - | 4 | 4 | 4 | [[Progress Indicator]] (linear bar 4 dp) | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (height) |
| compact form | gap | `space.2`, `space.1` | 4 | 4 | 2 | [[Spacing and Density]], design choice, proposed ADR: stepper dimensions by density | tess-ui: yes (style key); tess-shell: n/a: element absent in tess-shell; tre: yes (gap) |

## Layout and overflow

- Horizontal: steps take their content width; connectors share the rest equally and never fall below their minimum length. Widths are measured with the prominent weight so that a step does not change width when it becomes current.
- When the steps do not fit, the form degrades in this order ([[10 Layout Overflow and Scrolling]]): (1) labels end with an ellipsis down to 72 dp each; (2) only the current step keeps its label, the other steps show markers (tooltip carries the label); (3) the compact form. The rule is by measured width, not by window size class, and never scrolls.
- Labels and descriptions are one line and end with an ellipsis; the full text is the accessible name and the tooltip.
- Vertical: width is the container's; text wraps never, it ends with an ellipsis; the connector between two markers is at least 16, 16 and 12 dp long and grows when a description needs height.
- Compact form: "Step 2 of 5" (`label_large`), the current label under it (`body_small`, `on_surface_variant`) and a 4 dp determinate bar of value 2 over 5 (track `surface_container_highest`, bar `primary`).

## Behavior

- Pointer: a click on a selectable step raises `On_Select` once with its index; press, move out, release raises nothing; a click on the current step raises nothing; an unavailable or disabled step ignores the pointer.
- Keyboard ([[Keyboard Navigation]]): one Tab stop (roving group). Tab enters on the current step (the last selectable step before it if the current one is disabled); the next Tab leaves. Horizontal: Left and Right move to the previous and next selectable step, no wrap; vertical: Up and Down; the other pair does nothing. Home and End go to the first and last selectable step. Enter and Space select the focused step. Unavailable and disabled steps are skipped.
- Touch: tap; no swipe.
- Host contract: the stepper never changes `Current` itself; `On_Select` is a request and the host answers by writing `Current` and the `State` values. Back and Next are host [[Button]]s: Back is disabled on step 1; Next on the last step reads "Finish". Next validates the current step by [[Validation]] (rule 9: the button stays enabled): with errors the host sets that step `ERROR` with `Error_Text`, keeps `Current` and focuses the first invalid control; without errors it sets the step `COMPLETED` and `Current` plus 1. After a selection by the stepper the host moves focus into the new step's panel only when the activation came from the keyboard Enter or Space.
- Selecting a step with unsaved input follows the host's rule ([[Forms and Settings]]); the stepper only reports.

## Tooltip and overlay behavior

A step whose label is fully visible needs no tooltip. A markers-only step, a truncated label or description and a truncated error text carry a plain tooltip on the step with the full text (500 ms on hover, at once on keyboard focus, [[ADR-0004 Tooltip rule]], [[Tooltip]]). The compact form carries none. No overlay.

## Motion

Marker fill and glyph change with the layer fade `short3` 150 ms, `standard`; the connector color changes with it (no draw-in); the compact bar uses the determinate change of [[Progress Indicator]] (`medium1`, 250 ms). A step change redraws at once without sliding. Reduced motion: all changes are immediate ([[14 Accessibility Basics]], AR-27).

## Accessibility

- Roles: container `list` with a name; each step a `listitem` that holds one `button`; the button carries the name, `current`, `disabled` and `invalid`. Marker, connector and compact bar are hidden from the tree. The engine has `list`, `listitem`, `button` and the `current` state ([[Accessibility Tree]]); it has no `navigation` landmark and no step-specific `current` value type is documented: the spec asks for `current` equal to `step` (ARIA `aria-current="step"`) as a request #needs-verification.
- Message templates (translatable, one per state; {n}, {N} and {label} are fields; the word order belongs to the translator, [[ADR-0033 Text translation and locale in the toolkit]]): "Step {n} of {N}: {label}, current", "Step {n} of {N}: {label}, completed", "Step {n} of {N}: {label}, not started", "Step {n} of {N}: {label}, error", "Step {n} of {N}: {label}, skipped", and each with ", optional" added as its own template for an `Optional` step; the compact form is "Step {n} of {N}: {label}".
- Names: "Step 2 of 5: Network, current"; "Step 1 of 5: Account, completed"; "Step 3 of 5: Review, not started"; "Step 2 of 5: Network, error"; "Step 4 of 5: Extras, skipped"; "optional" is appended for an `Optional` step. The description (or error text) is the button's description. Compact form: one text "Step 2 of 5: Network".
- Announcements: when `Current` changes the stepper makes one polite announcement with the new step's name ("Step 3 of 5: Review, current"); when a step becomes `ERROR` one polite announcement "Step 2 of 5: Network, error: {text}"; focus movement alone and repeating the same value announce nothing ([[14 Accessibility Basics]], WCAG 2.2 SC 4.1.3). The compact text is a polite live region.
- Keys: as in Behavior. Contrast: labels and glyphs on their fill and on `surface` at least 4.5 to 1; marker ring and filled marker against `surface` at least 3 to 1 (SC 1.4.3, 1.4.11); connectors are decorative.
- The focus ring is not clipped ([[Focus Ring]]); state is conveyed by glyph and text, not color alone (SC 1.4.1).

## Dark and light

All roles follow the scheme ([[Theme Following the System]]); contrast criteria run in light, dark and high contrast.

## Defaults

Horizontal, `Linear` true, `Current` 1, density per container, number markers, labels shown when they fit, no description, compact form only when the width requires it.

## Acceptance criteria

- [ ] AC-STP-1 (token test): step heights 40, 32, 28 dp (36 and 34 dp with description at compact and dense); marker 28, 24, 20 dp; marker glyph 18, 16, 16 dp; connector 2, 2, 1 dp and minimum length 16, 16, 12 dp; marker gap 8, 8, 4 dp; fonts as in Dimensions. Pass: values equal.
- [ ] AC-STP-2 (geometry check): marker, label and description are centered on the step middle line within 0.5 dp; the connector meets the marker center line; each step's hit area is at least 24 dp by 24 dp (48 dp high in a touch context) and hit areas do not overlap. Pass: offsets within tolerance, bounds at or above limits, zero intersection.
- [ ] AC-STP-3 (token test): marker, label and connector roles per state equal the States table; hover, focus and pressed layers 8, 10 and 10 percent; disabled content 38 percent; every color is a role reference. Pass: values equal, no literal color.
- [ ] AC-STP-4 (pixel check): not started, current, completed, error, skipped and disabled steps differ pairwise in a grayscale render (number, check, alert glyph, dash, bold label, error text), not by color alone. Pass: all renders differ.
- [ ] AC-STP-5 (scripted input): with `Linear` true the selectable steps are those before the current one plus the current one (not later steps, not `DISABLED`); with `Linear` false all but `DISABLED` are selectable; an unselectable step raises no `On_Select` by pointer or key. Pass: selectable sets and event counts equal.
- [ ] AC-STP-6 (scripted input): horizontal: the stepper is one Tab stop and Tab enters on the current step; Left, Right, Home and End move among selectable steps without wrap; Up and Down move nothing; Enter and Space raise `On_Select` once; focus stays on the activated step. Pass: focus owner and event counts equal at each step.
- [ ] AC-STP-7 (scripted input): vertical: Up and Down move, Left and Right do nothing, Home and End and Tab as in the horizontal form. Pass: focus owner equals.
- [ ] AC-STP-8 (scripted input): the stepper never changes `Current` or a `State` by itself; press, move out, release and a click on the current step raise no `On_Select`; after the host writes `Current` the markers, connectors and `current` flag update within one frame. Pass: values and counts equal.
- [ ] AC-STP-9 (AT tree assertion): the container is a `list` with a name; each step is a `listitem` with one `button` named as in Accessibility; exactly one button has `current` equal to `step`; an unavailable or disabled step has `disabled` set; markers, connectors and the compact bar are absent from the tree. Pass: roles, names and flags equal.
- [ ] AC-STP-10 (scripted input): changing `Current` raises exactly one polite announcement with the new step's name; a step turning `ERROR` raises one with the error text; moving focus or setting the same value raises none. Pass: announce queue equals.
- [ ] AC-STP-11 (AT tree assertion): an `ERROR` step has `invalid` true, its description equals `Error_Text`, its name contains "error", and the error text line is drawn under the label in `error` with the alert glyph. Pass: flags, names and pixels equal.
- [ ] AC-STP-12 (geometry check): as width shrinks the form passes labels with ellipsis, then current label only, then the compact form, in that order; a step keeps its width when it becomes current; no pixel lies outside the container. Pass: form per width equals, widths equal, zero pixels outside.
- [ ] AC-STP-13 (scripted input): the compact form shows "Step {n} of {N}", the current label and a bar of value n over N; it has no step buttons and no Tab stop; the text is a polite live region and the bar is hidden from the tree. Pass: text, value and tree equal.
- [ ] AC-STP-14 (contrast script): in light, dark and high contrast, labels, numbers and glyphs on their fill and on `surface` at least 4.5 to 1; ring and filled marker against `surface` at least 3 to 1. Pass: ratios at or above limits.
- [ ] AC-STP-15 (scripted input): a markers-only step, a truncated label or error text shows a tooltip with the full text after 500 ms on hover and at once on keyboard focus; press or Escape dismisses it; a fully visible step shows none. Pass: tooltip text equals, timings equal.
- [ ] AC-STP-16 (scripted input): marker and connector changes take 150 ms; with reduced motion simulated true they take one frame. Pass: frame counts equal.
- [ ] AC-STP-17 (review): in a wizard, Back and Next are host buttons outside the stepper; Back is disabled on step 1, Next reads "Finish" on the last step, Next with invalid values stays enabled, validates and sets the step `ERROR`. Pass: the reviewer finds each rule met in the host view.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-ui | `tess-ui:src/tess_ui/stepper.py`, `tess-ui:src/tess_ui/views/Stepper_View.tdl`, `tess-ui:src/tess_ui/views/StepperStep_View.tdl`, their `_Stylesheet.tdl` files, `tess-ui:docs/components/stepper.md`, `tess-ui:tests/test_stepper.py` (read from `github/main`, not run) | partly meets. Read in tests and passing by assertion: AC-STP-1, AC-STP-2 (middle line, no overlap, 24 dp minimum; the 48 dp touch height is not built), AC-STP-4, AC-STP-5, AC-STP-6, AC-STP-7, AC-STP-8, AC-STP-9, AC-STP-10, AC-STP-11, AC-STP-12, AC-STP-13. Partly: AC-STP-3 (state roles, connector roles, 38 percent disabled and role-only colors are tested; the 8, 10, 10 percent hover, focus and pressed layers are not asserted #needs-verification), AC-STP-15 (hover tooltip after a rest on a cut or markers-only label and none on a whole label are tested; the keyboard-focus tooltip and Escape dismissal are not asserted), AC-STP-16 (a 150 ms `Background` transition is set in the step stylesheet; reduced motion is not tested). Absent: AC-STP-14 (the docs say a contrast check across schemes is not built). Cannot determine: AC-STP-17 (review of the host view; the docs example shows only the Stepper, without Back and Next) #needs-verification. The docs list a right-to-left layout as not built |
| tess-shell | none (searched `src`, `docs` and the shipped module list: no stepper, wizard or progress-steps module; `ProgressBar` is a bar only) | absent |
| tre | `list`, `listitem`, `button`, `current`, live regions and `announce` per [[Accessibility Tree]]; tess-ui sets `current: step`, `invalid` and `disabled` on the step buttons with these | not applicable: no widget needed; the `current` value `step` is used by tess-ui, so no request is open #needs-verification (tre side not read) |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| The element exists although MD3 has no stepper | desktop setup flows and wizards need a step overview | none (Tesserae element) |
| Marker 28, 24, 20 dp, step 40, 32, 28 dp | desktop density | [[ADR-0002 Desktop density levels and target sizes]] |
| Compact and dense text follow the desktop type scale | text must match smaller controls | [[ADR-0029 Desktop density and type scale]] |
| One Tab stop with arrow keys, no wrap | desktop keyboard-first; same group rule as [[Pagination]] | none |
| Back and Next belong to the host | one validation and focus owner per flow | none |

## Sources

- No MD3 stepper: m3.material.io could not be fetched and the Material Design 2 stepper page was not read #needs-verification.
- [WAI-ARIA 1.2 `aria-current`](https://www.w3.org/TR/wai-aria-1.2/#aria-current): value `step` marks the current step of a process.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) SC 1.4.1, 1.4.3, 1.4.11, 2.5.8, 3.3.1, 4.1.3.
- Notes: [[Tabs]], [[Pagination]], [[Progress Indicator]], [[Validation]], [[Dialog]], [[Accessibility Tree]].
