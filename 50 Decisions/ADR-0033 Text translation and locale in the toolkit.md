---
title: ADR-0033 Text translation and locale in the toolkit
type: adr
status: proposed
owner: phil
created: 2026-12-20
updated: 2026-12-20
tags: [adr, i18n]
related: ["[[ADR-0031 Platform scope, Linux only until the frameworks are stable]]", "[[03 Typography and Text Rules]]", "[[15 Writing]]", "[[14 Accessibility Basics]]"]
depends_on: []
---

# ADR-0033 Text translation and locale in the toolkit

> [!important] Status
> `proposed`. Only the maintainer sets `accepted`. Proposed by bot:tess-ui (gap list item UI-1), taken into the vault by bot:ux-vault on 2026-12-20; the proposal was numbered ADR-0032 there, which is already taken here by [[ADR-0032 Resize handle hit region of 4 px]]. Nothing is built before acceptance. The claims about the code and about gettext below come from the proposal and were not re-checked by me.

## Context

- Every word a tess-ui widget shows is a literal in a view file or a Python string: the toolkit's own words (Cancel, OK, "Moved to position 3 of 5", "Enter a date as year-month-day", Dialog and Date Picker labels, weekday and month names) and the app's words.
- Numbers and dates have two helpers (`format_number`, `format_date`) that take no locale from the user's environment.
- There is no plural rule beyond `pluralize`, no catalog, and no way for an app author to ship a second language. The shell and the config app are English only.
- Linux desktop users set `LANG` and `LC_MESSAGES`; GNU gettext catalogs (`.po` and `.mo`) are the common tool on that platform and Python ships `gettext` ([[ADR-0031 Platform scope, Linux only until the frameworks are stable]]).
- [[15 Writing]] has a Localization and inclusion section that states rules for text but no mechanism.

## Options

1. gettext catalogs plus a `T()` expression function (recommended): toolkit words and app words are looked up with `T('Cancel')`, and `T('{n} files', n=3)` with plural rules through `gettext.ngettext`. One catalog directory per app (`locale/{lang}/LC_MESSAGES/{domain}.mo`); the toolkit ships its own domain `tess_ui` with the words of its shipped views, English as the source text. The locale comes from `LC_ALL`, `LC_MESSAGES` and `LANG` and can be set by `App(locale=...)`. A missing translation shows the source text and is never an error. Number, date and list formatting follow the same locale through the existing helpers (a small table for the Latin and CJK groups first, no new dependency). Cost: shipped views move their literals into `T(...)`, and one pinned test proves that every literal of a shipped view goes through `T`.
2. An app-level string table only (YAML or JSON), no toolkit words: smaller, but the toolkit's own dialogs stay English, which is the visible part of the problem.
3. Do nothing and let apps wrap strings themselves: cheapest, inconsistent, and the toolkit's words stay English.

## Decision

Option 1. Concretely, checkable by tests:

- `T(msgid, **fields)` is a built-in expression function and `tess_ui.i18n.translate(msgid, **fields)` is its Python twin; both return the source text when no catalog has an entry.
- The locale changes at run time through `app.set_locale('de')`; every bound text re-evaluates (the function reads a Signal, so no view is rebuilt by hand).
- A pinned test lists every user-visible literal of the shipped views and fails when one is not wrapped in `T`.
- Text length: layouts tolerate a string 40 percent longer than the English one (labels ellipsize, wrapping text wraps), which the label-wrapping test already enforces for single-line labels.
- Right-to-left is a separate decision (it needs an engine direction property); this record leaves room for it by keeping `T` independent of layout.

## Consequences

- Easier: a second language is a `.po` file; apps and the toolkit share one mechanism; screen-reader names, descriptions and tooltips translate together with the text.
- Harder: every new shipped view must wrap its words; docs and changelogs stay English.
- This vault: the strings that component notes quote (the live announcements, tooltip and error texts, accessible names) become msgids, so a change of such a string is a change of a message id for translators. Notes keep the English text as the source text; the Writing rules apply to it. Follow-up if accepted: a short rule in [[15 Writing]] that quoted strings are source texts, and a check of the notes whose accessible names are built from fields (for example "Page {n} of {N}") so that word order is not fixed by the code.
- Projects: tess-ui builds it; tess-shell moves its modules' words to its own domain later; tess-dl teaches the TDL language server `T(...)` as a known function.
- Not decided here: right-to-left layout, locale-aware sorting and collation, input methods.

## Affected notes

- [[03 Typography and Text Rules]]
- [[15 Writing]]
- [[14 Accessibility Basics]]
- every component note that quotes a user-visible string
