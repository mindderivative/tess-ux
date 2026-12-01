---
title: ADR-0030 OS window frames on Windows and macOS
type: adr
status: accepted
owner: phil
created: 2026-12-01
updated: 2026-12-01
tags: [adr, window]
related: ["[[Window]]", "[[Title Bar]]", "[[Application Window]]", "[[ADR-0014 Window resize border and splitter alternative]]", "[[ADR-0015 System menu default in borderless windows]]"]
depends_on: ["[[ADR-0014 Window resize border and splitter alternative]]", "[[ADR-0015 System menu default in borderless windows]]"]
---

# ADR-0030 OS window frames on Windows and macOS

> [!important] Status
> `accepted`: accepted by bot:Orchestrator under the owner's delegation, 2026-12-01, implementing the direction the owner approved on 2026-11-28. The owner can overturn it. Amends [[ADR-0014 Window resize border and splitter alternative]] and [[ADR-0015 System menu default in borderless windows]].

> [!warning] Windows and macOS rules deferred
> [[ADR-0031 Platform scope, Linux only until the frameworks are stable]] (2026-12-02, owner decision) pauses Windows and macOS work in every Tesserae project. The rules of this record for Windows and macOS (the OS frame, `Borderless` ignored with a warning, the OS system menu and snap layouts) stay as the planned target and are `deferred`: they are not implemented or tested now. The Linux rules of this record are in force.

## Context

[[Window]], [[Title Bar]] and [[Application Window]] specify a `Borderless` window whose title bar, 1 dp border and 6 dp resize border the application draws, with rules for macOS (a transparent OS title bar with traffic lights and an inset) and Windows (46 dp window buttons, snap layouts as a gap). Evidence gathered for the owner (a research note from the Researcher bot, relayed by the Orchestrator; the vault did not re-fetch the sources):

- tess-ui already defaults to a bordered window (`Borderless` false); the borderless form is used where the application wants its own chrome.
- On macOS an undecorated window cannot be resized with the pointer through winit; tre keeps a transparent OS title bar with traffic lights, so the application never draws its own window buttons there.
- On Windows an undecorated winit window gets no snap layouts on maximise hover and no Alt+Space system menu; [[Title Bar]] AC-TTB-18 and [[Window]] AC-WIN-10 (the system menu) fail today and have no engine route.
- On Linux the picture differs: under GNOME Wayland the client draws the title bar (client-side decorations), and the system menu route is the application's own. The config application and tess-shell are Linux-only (a decision in the Shell vault), so nothing there changes.

What was not verified here: the winit and tre behaviour above (taken from the research note); whether tre can set the Windows title bar colour from the theme (unverified; by default it follows the system theme).

## Options

1. On Windows and macOS the application always uses the OS window frame; `Borderless: true` is honoured on Linux only and is ignored elsewhere with a logged warning (recommended; the owner's direction)
2. Keep the borderless form on all three platforms and build the missing OS behaviour (snap layouts, system menu, macOS resize) in the engine
3. Borderless on Windows, OS frame on macOS

## Decision

Option 1.

- On Windows and macOS every window has the OS frame: the OS draws the title bar, its buttons, the border and the resize band, and provides the system menu, snap layouts and keyboard move and resize. The application sets the title, the icon and, where the engine allows, the frame's theme; it draws no window chrome and has no window region.
- `Borderless: true` (`decorations=False`) is honoured on Linux only. On Windows and macOS it is ignored and the framework logs one warning at window creation (a platform that refuses an option reports it, [[Window]] AC-WIN-14).
- The rules for the borderless window (the application-drawn [[Title Bar]] window bar, the 6 dp resize border, the 1 dp window border, the system menu default of [[ADR-0015 System menu default in borderless windows]], the undecorated corner radius) apply on Linux only.
- The surface variant of the [[Title Bar]] (the header of a dialog or sheet) is unchanged on every platform: it is not a window frame.
- [[ADR-0014 Window resize border and splitter alternative]] keeps its decision on the 6 dp border for the Linux borderless window; its splitter rules apply everywhere.

## Consequences

- Costs accepted by the owner: no application content (a menu bar, search field or tabs) in the OS title bar on Windows and macOS; the look is not pixel-identical across platforms; the Windows title bar colour follows the system theme unless tre sets it #needs-verification.
- The Menu Bar and Toolbar sit below the OS title bar on every platform ([[Menu Bar]], [[Toolbar]]).
- [[Title Bar]] loses the macOS inset and the Windows 46 dp button rationale and the snap-layout row for the window bar; AC-TTB-14 and AC-TTB-17 drop their macOS and Windows clauses; AC-TTB-18 and AC-WIN-10 apply on Linux only.
- [[Window]], [[Application Window]] and the two ADRs get "applies to Linux only" notes (the next PR); the Deviations register is regenerated.
- tess-ui: ignore `borderless=True` off Linux and log the warning; no other change is required, since the default is already bordered.

## Affected notes

- [[Window]]
- [[Title Bar]]
- [[Application Window]]
- [[ADR-0014 Window resize border and splitter alternative]]
- [[ADR-0015 System menu default in borderless windows]]
