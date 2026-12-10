---
title: ADR-0014 Window resize border and splitter alternative
type: adr
status: accepted
owner: phil
created: 2026-11-21
updated: 2026-11-21
tags: [adr]
related: ["[[Window]]", "[[Splitter]]"]
depends_on: []
---

# ADR-0014 Window resize border and splitter alternative

> [!important] Status
> `accepted`: accepted by bot:Orchestrator under the owner's delegation, 2026-11-21. The owner can overturn it. Raised in the Phase 2 review (decision 1).

> [!note] Platform scope
> Linux only for now (owner decision 2026-12-02, [[ADR-0031 Platform scope, Linux only until the frameworks are stable]]): the designs of this record are Linux first; what it says about Windows or macOS is deferred, not deleted.

> [!note] Amended
> [[ADR-0030 OS window frames on Windows and macOS]] (accepted, 2026-12-01): the 6 dp window resize border of this record applies to the borderless window on Linux only; Windows and macOS windows use the OS frame. The splitter rules apply everywhere.

> [!note] Extended
> [[ADR-0032 Resize handle hit region of 4 px]] (accepted, 2026-12-03) applies the argument of this record, the keyboard path as the equivalent control, to the hit region of splitter and dock handles (4 px).

## Context

The 6 dp window resize border is below the 24 dp minimum pointer target of WCAG 2.2 SC 2.5.8, and a splitter resized by dragging needs a single-pointer alternative under SC 2.5.7. Evidence: [[Window]], [[Splitter]], [[Dock]].

## Options

1. Keep 6 dp for the window border with the platform resize path as the equivalent control; double-click collapse and a keyboard path as the dragging alternative for splitters (recommended)
2. Enlarge the border to 24 dp
3. Document the failure

## Decision

The window resize border stays 6 dp: the window manager's keyboard resize and the title bar maximize and restore controls are the equivalent control for SC 2.5.8. A splitter offers three ways to resize: drag, double-click to collapse and restore, and a keyboard path (arrow keys, Enter to collapse and restore, Home and End). The keyboard path is required, not optional.

## Consequences

Splitters without a keyboard path fail AC-SPL; tess-ui's Enter handling is a finding.

## Affected notes

- [[Window]]
- [[Splitter]]
- [[Dock]]
