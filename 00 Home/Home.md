---
title: Home
aliases: [Dashboard]
type: dashboard
status: active
owner: phil
created: 2026-11-21
updated: 2026-11-22
tags: [home]
related: []
depends_on: []
---

# Tesserae UX

The UX Design Specification and the UX Component Design Specification: the guiding principles and defaults for every Tesserae project that draws visual elements. Foundation: Material Design 3, with recorded Tesserae deviations.

## Status

| Item | Value |
|---|---|
| Phase | Phase 3: integration, quality pass and adoption plan |
| UX Design Specification | 17 chapters drafted ([[10 UX Design Specification]]); chapter 16 is [[Deviations from MD3]] |
| UX Component Design Specification | 113 component notes and 9 patterns drafted ([[30 Component Specifications]], [[40 Patterns]]); coverage per element in [[Inventory]] |
| Open decisions | [[Open Questions]] (none) |
| Defaults | [[Defaults Matrix]] (every component default and whether it is settable from Python), [[Hooks Needed]] |
| Adoption | [[Adoption Plan]] and audit worklists in [[70 Adoption]]; vault lint in [[Vault Lint]] |
| Platform scope | Linux only until the frameworks are stable; Windows and macOS rules are deferred ([[ADR-0031 Platform scope, Linux only until the frameworks are stable]]) |
| Updated | 2026-11-21 |

## Recent changes

- 2026-11-22: ADR-0022: the Bar `Auto_Hide` default is off (owner decision); Auto Hide, Bar and the shell worklist updated.
- 2026-11-22: Dimensions and defaults tables for all component notes with a Settable column, [[Defaults Matrix]], [[Hooks Needed]], UXREQ-008 and UXREQ-010 approved, ADR-0020 and ADR-0021.
- 2026-11-22: Phase 3 integration: ADR-0014 to ADR-0019, indexes, complete [[Deviations from MD3]] register, [[Inventory]] coverage mapping, audit worklists for tess-ui, tess-shell, tre and the libraries.
- 2026-11-21: Phase 2: chapters 03 to 17, 9 patterns, 100 component notes, blocks and engine surfaces.
- 2026-11-21: Phase 1, owner-feedback slice: ADR-0001 to ADR-0010 (accepted), 11 foundation notes, 6 chapters, 16 component notes, [[Deviations from MD3]], [[Test Method]], [[Accessibility Rules]], [[MD3 Verification Status]].
- 2026-11-21: Phase 0: [[Inventory]], [[Existing Tokens]], [[Plan]], [[Gaps and Contradictions]], templates and folder indexes.
- 2026-11-21: vault created. Scope and rules in AGENTS.md (local only).
