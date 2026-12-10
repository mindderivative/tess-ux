---
title: ADR-0005 Theme follows the system
type: adr
status: accepted
owner: phil
created: 2026-11-21
updated: 2026-11-21
tags: [adr]
related: ["[[Open Questions]]"]
depends_on: []
---

# ADR-0005 Theme follows the system

> [!important] Status
> `accepted`: accepted by bot:Orchestrator under the owner's delegation, 2026-11-21. The owner can overturn it. Question: OQ-07 in [[Open Questions]].

> [!note] Platform scope
> Linux only for now (owner decision 2026-12-02, [[ADR-0031 Platform scope, Linux only until the frameworks are stable]]): the designs of this record are Linux first; what it says about Windows or macOS is deferred, not deleted.

## Context

tess-ui follows the OS but macOS and Windows answer after the window opens (flash); an App without a seed ignores dark; the shell defaults to dark. Owner feedback F1.

## Options

1. Follow the system by default, persistent override, no first-frame flash (recommended)
2. Always dark default for the shell

## Decision

Themes follow the system by default. The user may override with system, light or dark and the override persists. The scheme is resolved before the first frame. Every surface uses color roles. An app without a seed uses the baseline scheme and still follows light and dark.

## Consequences

Projects whose platform answers late delay the first frame or draw a neutral surface until resolved.

## Affected notes

- [[Theme Following the System]]
- [[02 Color and Theming]]
