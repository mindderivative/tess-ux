---
title: ADR-0031 Platform scope, Linux only until the frameworks are stable
type: adr
status: accepted
owner: phil
created: 2026-12-02
updated: 2026-12-02
tags: [adr, platform, scope]
related: ["[[ADR-0030 OS window frames on Windows and macOS]]", "[[Window]]", "[[Title Bar]]", "[[Application Window]]", "[[01 Principles and Scope]]"]
depends_on: ["[[ADR-0030 OS window frames on Windows and macOS]]"]
---

# ADR-0031 Platform scope, Linux only until the frameworks are stable

> [!important] Status
> `accepted`: accepted by bot:Orchestrator under the owner's delegation, 2026-12-02; it records the owner's direct decision of the same day. The owner can overturn it. Amends [[ADR-0030 OS window frames on Windows and macOS]]: its Windows and macOS rules are `deferred`.

## Context

The Tesserae projects (tess-ui, tess-shell, tess-re, the libraries) were planned to run on Linux, Windows and macOS. The engine (tre) and the UI frameworks are not yet stable and mature, and supporting three platforms spreads the work thin. The owner's decision of 2026-12-02 drops Windows and macOS development across all Tesserae projects until tre and the UI frameworks are stable. It supersedes the decision of 2026-11-28 that tess-ui and tre stay cross-platform. The configuration application and tess-shell were already Linux-only (a decision in the Shell vault).

## Options

1. Linux only for now; Windows and macOS are deferred, not removed from the design (recommended; the owner's decision)
2. Keep all three platforms and test them
3. Remove Windows and macOS from the specifications

## Decision

Option 1, from 2026-12-02.

- **Paused** across every Tesserae project: Windows and macOS in continuous integration, in builds, in releases and in platform behaviour work (and specifications written only for those platforms are not implemented or tested now).
- **Not removed.** The specifications stay platform-neutral where that is cheap: dp units, tokens, density, roles, keyboard rules and the acceptance criteria keep their wording. Criteria and rules that exist only for Windows or macOS stay in the notes, marked `deferred (ADR-0031)`, so the target is not lost.
- **ADR-0030** keeps its content as the planned target for Windows and macOS (OS window frames; `Borderless` honoured on Linux only). Its Windows and macOS rules are `deferred`: they are not implemented and not tested now. Its Linux rules (the borderless window, the app-drawn title bar, the 6 dp resize border, the system menu) are in force.
- **Lifting the pause.** Only the owner decides when Windows or macOS work resumes, after tre and the UI frameworks are stable and mature. A lifting decision is a new ADR that supersedes this one and lists what is rebuilt first.

## Consequences

- A reader sees a "Platform scope" note in [[01 Principles and Scope]], [[Window]], [[Title Bar]] and [[Application Window]]; criteria that need Windows or macOS are marked `deferred (ADR-0031)` and are not counted as failures of a project.
- Adoption notes do not raise findings for Windows or macOS behaviour while the pause holds.
- No code change follows from this record in the vault; the projects remove Windows and macOS from their pipelines in their own repositories.
- Risk: a design choice made for Linux only may be hard on the other platforms later; the platform-neutral wording is the mitigation, and it is the reason the rules are kept and marked, not deleted.

## Affected notes

- [[ADR-0030 OS window frames on Windows and macOS]]
- [[01 Principles and Scope]]
- [[Window]]
- [[Title Bar]]
- [[Application Window]]
