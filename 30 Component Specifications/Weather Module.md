---
title: Weather Module
type: component
status: draft
owner: phil
created: 2026-12-07
updated: 2026-12-07
tags: [component, module, bar, weather, popup, network]
related: ["[[Bar]]", "[[Tray Item]]", "[[Tray Module]]", "[[Icon Button]]", "[[Button]]", "[[Link]]", "[[Popup]]", "[[Anchored Placement]]", "[[List]]", "[[List Item]]", "[[Divider]]", "[[Progress Indicator]]", "[[Banner]]", "[[Tooltip]]", "[[Scrollbar and Scroll Container]]", "[[Clock Module]]", "[[Calendar Popup]]", "[[Battery Module]]", "[[Network Module]]", "[[Notification Mirror Module]]", "[[Power Menu Module]]", "[[Loading States]]", "[[Error States]]", "[[Empty States]]", "[[Keyboard Navigation]]", "[[State Layers]]", "[[Focus Ring]]", "[[Iconography]]", "[[Spacing and Density]]", "[[Color Roles]]", "[[Typography]]", "[[Shape]]", "[[Elevation]]", "[[Motion]]", "[[Theme Following the System]]", "[[14 Accessibility Basics]]", "[[Accessibility Rules]]", "[[Test Method]]", "[[Deviations from MD3]]"]
depends_on: ["[[Bar]]", "[[Popup]]", "[[List]]", "[[ADR-0001 MD3 role names are the specification vocabulary]]", "[[ADR-0004 Tooltip rule]]", "[[ADR-0024 Shell tray and task item sizes]]", "[[ADR-0027 Shell popup and tooltip fade]]", "[[ADR-0029 Desktop density and type scale]]"]
---

# Weather Module

> [!info] Summary
> The Weather Module is a Bar entry that shows a condition icon and the current temperature (`18 °C`) for one configured place and opens a [[Popup]] with the place name, a larger icon and temperature, feels-like, wind, humidity, today's low and high, the next 8 hours and the next 5 days. Its one network use is a forecast request for the configured coordinates to the provider named in `Provider`. No Material Design 3 counterpart (Tesserae shell module; nearest patterns: an [[Icon Button]] that opens a flyout, and a [[List]]). The shell vault owns the module design page and the TDL keys; this note owns the UX behavior and the acceptance criteria. Status in code: absent, see the end.

## Purpose

Show the outside conditions at a glance and a short forecast on demand, without a browser or an account. The place is chosen by the user in the module settings; the module never finds out where the machine is.

## When to use and not

- Use when: the Bar of a machine with network access should show one place's weather.
- Do not use when: the user needs maps, radar, alerts, history or several places in one popup (not in v1; one use per place); the machine's own state is shown ([[Battery Module]], [[Network Module]]); a time or date is wanted ([[Clock Module]], [[Calendar Popup]]).

## Anatomy

1. Bar item: icon-button geometry of [[Tray Item]], role `button`: condition glyph (`mdi:` name from the mapping), temperature text (`Show_Text`), status mark (only when stale or failed).
2. Popup: a [[Popup]] flyout opened by the item, role `dialog`, fixed parts: header and footer; the middle scrolls.
3. Header: place name (`Place`; the rounded coordinates when `Place` is empty) and the refresh [[Icon Button]] (`mdi:refresh`, tooltip "Refresh").
4. Current block: condition icon, temperature in `headline_medium`, condition text, then four detail cells (Feels like, Wind with a compass word, Humidity, Low and high of today).
5. Next hours: heading and at most 8 rows of a [[List]] (time, icon, temperature, precipitation chance).
6. Next days: heading and at most 5 rows (day, icon, low and high, precipitation chance).
7. Message row: the stale or failed message with Retry, or the loading, no-location and region error texts ([[Loading States]], [[Error States]], [[Empty States]]).
8. Footer: `Updated 14:05` (with an `mdi:information-outline` icon and `Updated 3 h ago` when stale) and the attribution [[Link]] the provider requires.

## Variants

| Variant | Use | Differences |
|---|---|---|
| With text | default | `Show_Text` true: temperature beside the glyph |
| Icon only | narrow Bar | `Show_Text` false: glyph and status mark; the name still carries the temperature |

Keys (shell vault style, proposed for the shell vault; module parameters have no list type; `Style`, `Name`, `Tooltip` and `Class` are block keys, never param names):
- `Latitude`, `Longitude`: numbers in degrees, WGS84, default empty; valid when latitude is between -90 and 90 and longitude between -180 and 180, else no location (one warning for an invalid value). `Place`: the display name, text, default empty; never looked up and never sent.
- `Units`: `METRIC` (`°C`, `km/h`) or `IMPERIAL` (`°F`, `mph`), default `METRIC`; any other value falls back to `METRIC` with one warning. `Provider`: `OPEN_METEO` (default and only value in v1); an unknown value sends nothing and shows the settings-not-valid state.
- `Refresh_Minutes`: number, default 30, minimum 10; a smaller or non-numeric value becomes 10 or 30 with one warning.
- `Show_Text`: BOOL, default true. `Icon`: the glyph name shown while loading and with no location, default `mdi:weather-cloudy-clock`.

## States

State layers from [[State Layers]]: hover 8, focus 10, pressed 10 percent. Color never carries a state alone: each state has a glyph or text of its own (WCAG 2.2 SC 1.4.1).

| State of the Bar item | Visual change | Token values |
|---|---|---|
| Loading (first fetch) | glyph `Icon`, text `-- °C`; `busy` true | [[Loading States]] rule 2 |
| OK | condition glyph, temperature `18 °C` | `on_surface` |
| Stale (no success for more than 2 refresh intervals), or failed with data kept | as OK plus the mark `mdi:information-outline` (stale) or `mdi:cloud-off-outline` (failed; it replaces the stale mark) | mark 16 dp |
| Failed, no data | glyph `mdi:cloud-off-outline`, text `-- °C` | no stale data to show |
| No location, settings not valid | glyph `Icon`, no text | the popup tells which |
| Hover, focus, pressed, popup open | layers in `on_surface`, focus ring; open keeps the 10 percent layer; the item is never disabled and never hidden | [[Tray Item]], [[Focus Ring]] |

| State of the popup | Content |
|---|---|
| Loading | header; after 200 ms a 40 dp indeterminate circular indicator and `Loading weather`; `busy` true; the region keeps the minimum height |
| OK, stale | all parts; stale: the footer shows the info icon and `Updated 3 h ago` |
| Refreshing | content stays; the refresh button shows a spinner in place of its icon; nothing else changes |
| Failed, data kept | a message row with the `mdi:cloud-off-outline` icon (`error`), the cause and `Showing data from 14:05`, and Retry, above the unchanged content |
| Failed, no data | region error: icon, message, Retry; the header and Refresh stay |
| No location, settings not valid | text only, no dialog, no button, no request: `No location set. Set Latitude, Longitude and Place in the settings of this module.` or the key named: `Latitude must be between -90 and 90`, `Provider is not supported` |

## Tokens used

[[Color Roles]]: glyph, text and marks `on_surface`; popup `surface_container`; secondary text (condition text, detail labels, precipitation, footer, section headings) `on_surface_variant`; failure icon `error`; Retry label `primary`; dividers `outline_variant`; spinner `primary`. [[Typography]] per Dimensions. [[Shape]]: item `shape.full`, popup `shape.medium_large`. [[Elevation]]: popup `elevation.level2`. Motion: [[ADR-0027 Shell popup and tooltip fade]]. No status color is used for state, so the high contrast scheme needs no extra role.

## Sizing and density

The item follows [[ADR-0024 Shell tray and task item sizes]] (32, 24, 24 dp); the popup follows the density of its opener ([[ADR-0029 Desktop density and type scale]]): width 320, 288, 256 dp, header 40, 32, 28, rows 40, 32, 24, body text 14/20 default and compact, 13/18 dense. Hit areas are at least 24 by 24 dp (48 in a touch context). Popup height is its content up to 60 percent of the output height; the middle scrolls under the fixed header and footer.

## Dimensions and defaults

Values marked design choice carry #needs-verification-as-design-choice. The popup values are Tesserae choices on [[Popup]] and [[List Item]].

| Part | Property | Token | Default | Compact | Dense | Source | Settable |
|---|---|---|---|---|---|---|---|
| item | height | - | 32 | 24 | 24 | [[ADR-0024 Shell tray and task item sizes]], [[Tray Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| item | min height | `target.min` | 24 | 24 | 24 | WCAG 2.2 SC 2.5.8, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| item | padding | `space.*` | 6 6 6 6 | 2 4 2 4 | 3 4 3 4 | [[ADR-0024 Shell tray and task item sizes]], design choice, proposed ADR: weather module layout | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| item | margin | - | N/A: the Bar places its modules and sets the outer space | N/A: as in Default | N/A: as in Default | [[Bar]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Margin); tre: n/a: element absent in tre |
| item | gap | `space.2` | 4 | 4 | 4 | [[Spacing and Density]] (glyph to text to mark) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| item | border width | - | 0 | 0 | 0 | [[Tray Item]] (no border) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| item | border color | - | N/A: the item draws no border | N/A: as in Default | N/A: as in Default | [[Tray Item]], [[Color Roles]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| item | corner radius | `shape.full` | 16 | 12 | 12 | [[Shape]] (half the height) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| item | elevation | `elevation.level0` | 0 | 0 | 0 | [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| condition glyph | icon size | - | 20 | 18 | 18 | [[ADR-0024 Shell tray and task item sizes]], [[Iconography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| status mark, precipitation icon | icon size | - | 16 | 16 | 16 | [[Iconography]] (inline status icon, as [[Battery Module]]) | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| temperature text | font | `label_large` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (dense is `title_dense`) | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| popup | min width | - | 320 | 288 | 256 | [[Calendar Popup]], design choice, proposed ADR: weather module layout | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| popup | padding | `space.4`, `space.3`, `space.2` | 12 12 12 12 | 8 8 8 8 | 4 4 4 4 | [[Popup]] flyout padding | tess-ui: n/a: element absent in tess-ui; tess-shell: via Padding on the content block; tre: n/a: element absent in tre |
| popup | gap | `space.3`, `space.3`, `space.2` | 8 | 8 | 4 | [[Spacing and Density]] (between current block, details and sections) | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Spacing); tre: n/a: element absent in tre |
| popup | corner radius | `shape.medium_large` | 12 | 12 | 12 | [[Popup]], [[Shape]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Corner_Radius in the Popup Style); tre: n/a: element absent in tre |
| popup | elevation | `elevation.level2` | 2 | 2 | 2 | [[Popup]], [[Elevation]] | tess-ui: n/a: element absent in tess-ui; tess-shell: yes (Elevation in the Popup Style); tre: n/a: element absent in tre |
| header | height | `density.control_height` | 40 | 32 | 28 | [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| place name | font | `title_small` | 14/20/500/0.1 | 14/20/500/0.1 | 13/18/500/0.1 | [[Typography]], [[ADR-0029 Desktop density and type scale]] (`title_dense` at dense) | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| refresh and Retry buttons | height | `density.icon_button_container` | 40 | 32 | 28 | [[Icon Button]], [[Button]], [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| refresh button, forecast row icon | icon size | `density.icon_button_icon` | 24 | 20 | 18 | [[Icon Button]], [[Iconography]], [[List Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| current icon | icon size | - | 48 | 40 | 32 | design choice, proposed ADR: weather module layout, [[Iconography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| current temperature | font | `headline_medium`, `headline_small` | 28/36/400/0 | 24/32/400/0 | 24/32/400/0 | [[Typography]], design choice, proposed ADR: weather module layout | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| condition text, row text | font | `body_medium`, `body_dense` | 14/20/400/0.25 | 14/20/400/0.25 | 13/18/400/0.25 | [[ADR-0029 Desktop density and type scale]], [[List Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| detail cell | height | - | 44 | 40 | 36 | [[Spacing and Density]], two line boxes (16 plus 20, 18 at dense) plus padding, design choice, proposed ADR: weather module layout | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| detail label, precipitation | font | `label_medium` | 12/16/500/0.5 | 12/16/500/0.5 | 12/16/500/0.5 | [[Typography]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |
| forecast row | height | `density.row_height` | 40 | 32 | 24 | [[Spacing and Density]], [[List Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| forecast row | padding | `density.row_padding_x` | 0 12 0 12 | 0 8 0 8 | 0 4 0 4 | [[Spacing and Density]], [[List Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| forecast row | gap | `density.icon_label_gap` | 8 | 8 | 4 | [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| divider | border width | `md.comp.divider.thickness` | 1 | 1 | 1 | [[Divider]], [[List Item]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| footer | height | - | 32 | 28 | 24 | design choice, proposed ADR: weather module layout, [[Spacing and Density]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via the module style file (not built); tre: n/a: element absent in tre |
| footer text, attribution link | font | `label_small` | 11/16/500/0.5 | 11/16/500/0.5 | 11/16/500/0.5 | [[Typography]], [[Link]] | tess-ui: n/a: element absent in tess-ui; tess-shell: via type role in the theme (not built); tre: n/a: element absent in tre |

## Provider and data

Provider `OPEN_METEO`: host `api.open-meteo.com`, path `/v1/forecast`, HTTPS only. Read 2026-12-07 at https://open-meteo.com/en/docs; one test request with the documentation's example coordinates returned the shape below (not run from the shell).

- Request: `latitude`, `longitude` (rounded to 2 decimals, about 1 km, finer than the 1 to 25 km model grids #needs-verification-as-design-choice), `current=temperature_2m,apparent_temperature,relative_humidity_2m,is_day,weather_code,wind_speed_10m,wind_direction_10m`, `hourly=temperature_2m,weather_code,precipitation_probability,is_day`, `daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max`, `forecast_hours=9`, `forecast_days=6`, `timezone=auto`, and for `IMPERIAL` `temperature_unit=fahrenheit` and `wind_speed_unit=mph`. Nothing else: no key, no cookie.
- Response: `hourly` holds 9 hours starting at the current hour (the 8 rows are the 8 hours after it), `daily` holds today and 5 days (the 5 rows are the 5 days after today), `current` the values. Times are in the place's zone (`timezone=auto`); the footer time is the machine's. When the place's UTC offset differs from the machine's, the hours heading reads `Next hours, Berlin time` (the place name). A null value shows `--` and drops that part of the row name.
- Limits (terms read 2026-12-07, https://open-meteo.com/en/terms): the free API is for non-commercial use only and under 10 000 calls per day, 5 000 per hour and 600 per minute per IP address. At the default one call per 30 minutes is 48 per day; at the minimum 144. A shared IP address (an office) may hit the limit earlier: a 429 answer shows the rate-limit cause.
- Distribution caveat: the free tier is for non-commercial use; a distribution of the shell to others needs the provider's commercial plan or another provider, which the `Provider` key allows; the personal setup of the owner is covered. v1 has no API key setting (owner decision 2026-12-07).
- Attribution (https://open-meteo.com/en/license, CC BY 4.0): a link next to any place the data are shown. The footer carries the link text `Weather data by Open-Meteo.com` to https://open-meteo.com/; the Bar tooltip carries the same text unlinked. Open (owner): whether the unlinked tooltip text suffices for the Bar item, whether a second link to the license and the statement that values are rounded and re-mapped (changes made) are required #needs-verification.
- Privacy: the module sends only the request above: the rounded coordinates, the variable names, the units and the machine's IP address (inherent in any request). The provider states it keeps IP addresses and web server logs that may contain coordinates for 90 days and shares neither (privacy section of the terms page). The module never reads the device's position (no GeoClue), never derives a place from the IP address, makes no other request, stores nothing on disk (the last data live in memory; a restart starts at Loading), and writes no coordinates to the log.
- Conditions: the API returns numeric WMO codes only. Descriptions below are the provider's table; the module's strings are its own, lowercase in names. The WMO original (code tables 4677 and 4680) was not read #needs-verification. Icons are `mdi:` names, all present in `tess-shell:src/tess_shell/shipped/Icons/mdi.json` (read at origin/main, 2026-12-07). `is_day` 0 selects the night icon.

| Code | Provider description | Icon, day | Icon, night |
|---|---|---|---|
| 0, 1 | Clear sky, mainly clear | `mdi:weather-sunny` | `mdi:weather-night` |
| 2 | Partly cloudy | `mdi:weather-partly-cloudy` | `mdi:weather-night-partly-cloudy` |
| 3 | Overcast | `mdi:weather-cloudy` | same |
| 45, 48 | Fog, depositing rime fog | `mdi:weather-fog` | same |
| 51, 53, 55, 61, 63, 80, 81 | Drizzle from light to dense; slight and moderate rain; slight and moderate rain showers | `mdi:weather-rainy` | same |
| 65, 82 | Heavy rain, violent rain showers | `mdi:weather-pouring` | same |
| 56, 57, 66, 67 | Light, dense freezing drizzle; light, heavy freezing rain | `mdi:weather-snowy-rainy` | same |
| 71, 73, 77, 85 | Slight, moderate snowfall, snow grains, slight snow showers | `mdi:weather-snowy` | same |
| 75, 86 | Heavy snowfall, heavy snow showers | `mdi:weather-snowy-heavy` | same |
| 95, 97 | Thunderstorm, heavy thunderstorm | `mdi:weather-lightning-rainy` | same |
| 96, 99 | Thunderstorm with slight, heavy hail | `mdi:weather-hail` | same |
| other | not in the provider table (the glyph choices are a design choice #needs-verification-as-design-choice; hail drops the lightning, the text keeps it) | `mdi:cloud-question`, text `Unknown conditions` | same |

## Layout and overflow

- Bar item: one row, glyph, text, mark, vertically centered; width follows content (`-40 °C` at most); nothing truncates. A number and its unit are separated by U+00A0 ([[15 Writing]] rule); the temperature is rounded to the whole degree, halves away from zero, and `-0` reads `0`.
- Popup: header and footer fixed; between them the current block, details (two columns), and the two lists scroll with a visible thumb ([[ADR-0003 Scrollbar rule]], [[Scrollbar and Scroll Container]]). Placement as the [[Calendar Popup]]: against the item, centered, 8 dp from the screen edge, below a top Bar and above a bottom Bar ([[Anchored Placement]]).
- Rows: time or day column 72, 68, 64 dp (`Tomorrow` and the abbreviated weekday fit), the icon, the temperature (`19°`, daily `12° / 19°`) right aligned, the precipitation chance (`mdi:water-percent` 16 dp and `40 %`) in a 56, 52, 48 dp column; the place name takes the rest of the header with an ellipsis and its full text in the name. Message texts wrap, at most 4 lines then an ellipsis ([[Error States]] rule). Hours use the system 12 or 24 hour form, day names are the locale's, and `Tomorrow` replaces the first day's name.

## Behavior

- Pointer: a press on the item toggles the popup; hover shows the tooltip; an outside press closes the popup and is consumed ([[Popup]]). Rows have no hover layer and no action: they are not buttons. A press on Refresh or Retry starts one request. A tap acts as a press; targets are 48 dp in a touch context.
- Keyboard: the item is one Tab stop (or reached by Shortcut Mode, [[Keyboard Navigation]]); Enter and Space open the popup and focus lands on the popup (role `dialog`) so the reader speaks its name and description. Tab order: Refresh, Next hours (one stop), Next days (one stop), the attribution link, then back to Refresh; Retry follows Refresh when shown. Inside a list Up, Down, Home and End move the focused row; Enter and Space do nothing. Escape closes and focus returns to the item.
- Fetching: the first request runs at start (none when the location or provider is not valid). The shell's minute tick asks whether `Refresh_Minutes` have passed since the last success; the wall clock decides, so a resume from suspend refreshes at the next tick. The request runs on a thread of its own and sends the result to the loop (`tess-shell:docs/guide/writing-a-module.md`, read). At most one request runs at a time; two starts are at least 10 s apart, a Refresh inside that window runs at its end. Timeout 10 s. Opening the popup sends nothing.
- Failure: after a failure the module retries after 1, 2, 4 and 8 minutes, then every `Refresh_Minutes`; one success resets this. Data are kept. Causes and texts (what happened, cause, next step): no connection or timeout `Could not load the weather. No connection to Open-Meteo. Try again.`; 429 `Open-Meteo is limiting requests. Try again later.`; other HTTP errors and a `reason` object `Open-Meteo reported an error. Try again later.`; unreadable data `Open-Meteo sent data this module cannot read.` Technical detail goes to the log without coordinates.
- Stale: no success for more than 2 × `Refresh_Minutes`. The relative text reads `N min ago` under 60 minutes, `N h ago` under 48 hours, then `N d ago`; it refreshes each minute while the popup is open. While open, new data replace the rows in one frame; focus stays on the same row index, clamped.

## Tooltip and overlay behavior

The Bar item has one plain tooltip, 500 ms, at once on keyboard focus, none while the popup is open ([[ADR-0004 Tooltip rule]]): `Berlin: 18 °C, partly cloudy, feels like 16 °C` plus `Updated 3 h ago` when stale or `Could not update` when failed, and the attribution text. It is also the accessible description. Refresh has the tooltip `Refresh`; rows, Retry and the link have none. The popup is a non-modal flyout with a keyboard grab, closed by Escape or an outside press; one popup of the shell at a time. No dialog is ever opened by the module.

## Motion

The popup fades in 200 ms and closes at once ([[ADR-0027 Shell popup and tooltip fade]]); data, glyph and text change in one frame. The loading indicator follows [[Loading States]] (200 ms delay, 400 ms minimum). Reduced motion: instant open and a still arc with the text `Loading weather`.

## Accessibility

- Item: role `button`, `expanded` false or true; the glyph and mark are hidden from the tree. Name: `Weather, Berlin, 18 degrees Celsius, partly cloudy` (`Fahrenheit`; negative values `minus 3`); stale appends `, out of date, updated 3 hours ago`; failed with data `, could not update`; failed without data `Weather, Berlin, unavailable, no connection`; loading `Weather, Berlin, loading`; with no `Place` the place part is omitted; no location `Weather, no location set`; invalid `Weather, settings not valid`. The visible `18 °C` is a short form of the spoken text (WCAG 2.5.3 #needs-verification).
- Popup: role `dialog` named `Weather, Berlin`, description the current sentence (`18 degrees Celsius, partly cloudy, feels like 16, wind northwest 14 kilometers per hour, humidity 62 percent, low 12 high 19`). The place is a `heading`. Current block `group` named `Now`. Lists: `list` named `Next hours` and `Next days`; rows `listitem` with names `14:00, partly cloudy, 18 degrees, precipitation 10 percent` and `Tomorrow, rain, 12 to 19 degrees, precipitation 40 percent`. The engine has no `status` role yet (request in [[UXREQ-004 Accessibility roles]]); the message row is a `group` with polite live text. Whether a focusable `listitem` in a read-only list is read well is #needs-verification (Orca on KDE, not run).
- Announcements ([[14 Accessibility Basics]]): one polite announcement, `Weather in Berlin: rain, 12 degrees Celsius`, when the condition glyph changes; none for a temperature change alone, none on first load; one polite `Weather data is out of date` on becoming stale; one polite `Could not update the weather` on the first failure of a run; after a press on Refresh or Retry one polite `Weather updated` or the failure text. A repeat within 2 s is dropped ([[Error States]] rule 7). The name always holds the current values.
- `busy` is true on the popup region and the refresh button from the start of a request. Keys: [[Keyboard Navigation]], no trap (WCAG 2.2 SC 2.1.2).
- Contrast: text at least 4.5 to 1 and glyphs at least 3 to 1 against `surface_container` and the Bar surface. Targets at least 24 by 24 dp (SC 2.5.8). Every state differs by glyph or text, never color only.

## Dark and light

Roles only, no literals; the scheme follows the system ([[Theme Following the System]]); the contrast criteria run in light, dark and high contrast.

## Defaults

`Latitude`, `Longitude` and `Place` empty (no location, no request); `Units` `METRIC`; `Provider` `OPEN_METEO`; `Refresh_Minutes` 30 (minimum 10); `Show_Text` true; `Icon` `mdi:weather-cloudy-clock`. Stale after 2 intervals; request timeout 10 s; request spacing 10 s; 8 hour rows and 5 day rows.

## Acceptance criteria

- [ ] AC-WTH-1 (geometry check, Bar item): the item is 32, 24, 24 dp high, at least 24 dp wide, with a 20, 18, 18 dp glyph, a 16 dp mark, gap 4 and the padding of the Dimensions table at default, compact, dense; the text is `label_large` (13/18 at dense). Pass: bounds and fonts equal within 0.5 dp.
- [ ] AC-WTH-2 (AT tree assertion, Bar item): with fixture data the item has role `button`, name `Weather, Berlin, 18 degrees Celsius, partly cloudy`, `expanded` false then true, a description equal to the tooltip, and no tree node for the glyph or mark; with `Show_Text` false the name is unchanged. Pass: properties equal.
- [ ] AC-WTH-3 (scripted input, Bar states): loading, OK, stale, failed with data, failed without data, no location and invalid settings show the glyph, text and mark of the States table and the names of Accessibility; a grayscale render tells the seven apart. Pass: glyph names, texts and names equal.
- [ ] AC-WTH-4 (token test, mapping): every code of the mapping table gives its icon, day and night where they differ; an unlisted code gives `mdi:cloud-question` and `Unknown conditions`; every icon name exists in the shipped icon set. Pass: all names resolve, zero fallback warnings.
- [ ] AC-WTH-5 (scripted input, units and text): `METRIC` shows `18 °C` and `km/h`; `IMPERIAL` sends `temperature_unit=fahrenheit` and `wind_speed_unit=mph` and shows `°F` and `mph`; 0.5 shows `1`, -0.5 shows `-1`, -0.4 shows `0`; number and unit are joined by U+00A0; an unknown `Units` falls back to `METRIC` with one warning. Pass: strings, request and log count equal.
- [ ] AC-WTH-6 (scripted input, request): a fake server records exactly one request at start with host `api.open-meteo.com`, HTTPS, coordinates rounded to 2 decimals and only the parameters of Provider and data; no key, no cookie; opening the popup sends none; with no location or an unknown `Provider` no request is sent. Pass: request count and parameter set equal.
- [ ] AC-WTH-7 (scripted input, schedule): with a fake clock and minute ticks, the next request starts at the first tick at or after `Refresh_Minutes`; `Refresh_Minutes` 5 acts as 10 and a non-number as 30, each with one warning; a clock jump of 2 hours starts one request at the next tick; two Refresh presses 3 s apart give one request at once and one at 10 s, never two in flight. Pass: request times and counts equal.
- [ ] AC-WTH-8 (scripted input, failure): a failing server leaves the data shown, adds the failure mark and message with Retry, and retries at 1, 2, 4 and 8 minutes then every `Refresh_Minutes`; a success clears the message and the schedule; each cause of Behavior gives its text; a failure without data shows the region error. Pass: texts, retry times and visible parts equal.
- [ ] AC-WTH-9 (scripted input, stale): with `Refresh_Minutes` 30, 60 minutes after the last success the data are not stale and at 61 minutes they are: mark, `Updated 3 h ago` style text with the info icon, data kept; fresh data show `Updated 14:05` and no icon; the relative text switches at 60 minutes and 48 hours and refreshes each minute only while open. Pass: texts and icons at each time equal.
- [ ] AC-WTH-10 (static check, privacy): the module code holds no geolocation call, no IP lookup, no host other than the provider table's, no HTTP URL, no file write and no coordinates in a log call; the key `Place` is never in a request. Pass: zero matches and the recorded traffic holds one host.
- [ ] AC-WTH-11 (AT tree assertion, popup): the popup is a `dialog` named `Weather, Berlin` with the described sentence; the place is a `heading`; `Now` is a `group`; `Next hours` and `Next days` are `list`s with 8 and 5 `listitem`s named as in Accessibility; Refresh is a `button` named `Refresh`. Pass: roles, names and counts equal.
- [ ] AC-WTH-12 (scripted input, content): with a fixture the hours list starts at the hour after the current one and holds 8 rows, the days list starts with `Tomorrow` and holds 5, today's low and high are in the details, a null probability shows `--`, hours use the system form, and a place at another UTC offset gets the heading `Next hours, Berlin time`. Pass: rows, texts and heading equal.
- [ ] AC-WTH-13 (geometry check, popup): the popup is 320, 288, 256 dp wide with header 40, 32, 28, rows 40, 32, 24, forecast icons 24, 20, 18 and the current icon 48, 40, 32; height is at most 60 percent of the output with a visible thumb and the header and footer fixed; it lies 8 dp inside the output and flips under a bottom Bar. Pass: bounds within 0.5 dp.
- [ ] AC-WTH-14 (scripted input, keys): the item is one Tab stop; Enter and separately Space open the popup with focus on the dialog; Tab visits Refresh, Next hours, Next days, the link and wraps; Up, Down, Home, End move rows and Enter on a row does nothing; Escape closes and focus is the item; Tab never leaves the open popup. Pass: focus owner after each key.
- [ ] AC-WTH-15 (scripted input, pointer and tooltip): a press toggles the popup, an outside press closes it without reaching the element below, hover alone opens nothing, a row press does nothing, a press on Refresh or Retry sends one request and a press during `busy` sends none; hover for 500 ms shows the Bar tooltip, Tab focus shows it at once, none shows while the popup is open, Refresh has `Refresh`, rows, Retry and the link have none. Pass: popup state, request count, tooltip counts and texts equal.
- [ ] AC-WTH-16 (scripted input, no location): with empty or invalid `Latitude` or `Longitude`, the popup shows the exact no-location or the key-naming text, has no dialog, no layer besides the popup, no button, and sends no request; the Bar item has no text and the name `Weather, no location set`. Pass: texts, layer count and request count equal.
- [ ] AC-WTH-17 (scripted input, loading): at the first fetch the popup shows no indicator at 150 ms, an indicator and `Loading weather` at 250 ms that stays at least 400 ms, `busy` true from the first frame, the same size as the OK popup minimum; Refresh shows a spinner of the icon's size in place of the icon. Pass: visibility, flags and bounds equal.
- [ ] AC-WTH-18 (AT tree assertion, announcements): a condition change queues one polite announcement and a temperature change alone none; first load none; becoming stale one; the first failure of a run one and later retries none; a Refresh press queues `Weather updated` or the failure text once; a repeat within 2 s is dropped. Pass: queue contents equal.
- [ ] AC-WTH-19 (pixel check, attribution): whenever data from the provider are shown (OK, stale, refreshing, failed with data kept) the footer shows the link `Weather data by Open-Meteo.com` to https://open-meteo.com/ and the Bar tooltip holds the same text; with no data (loading, failed without data, no location, settings not valid) no provider text is shown; activating the link opens the URL in the system browser once. Pass: text, target and opener count equal in each state.
- [ ] AC-WTH-20 (contrast script, roles and motion): body and secondary text at least 4.5 to 1 on `surface_container`, glyphs, marks and the failure icon at least 3 to 1, the Bar text on the Bar surface at least 4.5 to 1, in Light, Dark and High_Contrast; colors are the roles of Tokens used with no literal; the popup fades 200 ms and closes at once, with reduced motion it opens within one frame and the indicator is a still arc. Pass: ratios at or above the limits, role references, durations and frame counts equal.

## Status in code

| Project | Path | Status |
|---|---|---|
| tess-shell | none (read at `origin/main`: no file named weather, meteo or forecast in `src/tess_shell/shipped/`; `git grep` for `weather`, `open-meteo` and `forecast` in `src` and `docs` finds the icon names in `tess-shell:src/tess_shell/shipped/Icons/mdi.json` and a teaching class `Weather` in `tess-shell:docs/guide/writing-a-module.md` that fetches a temperature in a thread) | absent: all criteria not run. The pieces exist: `ctx.on_tick("minute")`, `ctx.send` from a thread, Popup, List, Link, Button, the icons of the mapping |
| shell-vault | `shell-vault:40 Specifications/Modules/` | absent: none of the 14 module notes covers it (read at origin/main); `shell-vault:10 Vision/Personas and Use Cases.md` names weather as an example module only; this note proposes the keys |
| tess-ui | none | not applicable: a file-name search and a `git grep` for weather in `src` and `docs` of `github/main` find nothing |
| tre | none | not applicable |

## Deviations from Material Design 3

| Deviation | Reason | ADR |
|---|---|---|
| The element exists though MD3 has no weather component; item 32, 24, 24 dp and popup rows 40, 32, 24 dp | a desktop shell Bar needs ambient status, at the shell and desktop sizes | [[ADR-0024 Shell tray and task item sizes]], [[ADR-0029 Desktop density and type scale]] |
| Loading shows one centered indicator, not a skeleton, in a popup with 15 rows | a skeleton of every row adds no information; deviation from the decision table of [[Loading States]] | none; design choice |
| The failure icon carries `error`, the message text stays `on_surface` | the 4.5 to 1 pair holds on `surface_container` in every scheme; icon and words carry the state ([[Error States]] rule 4 asks for `error` text) | [[ADR-0025 Shell outline and high contrast status colors, accent never text]] |

## Sources

- Open-Meteo Weather Forecast API: https://open-meteo.com/en/docs (parameters `current`, `hourly`, `daily`, `forecast_hours`, `forecast_days`, `timezone`, `temperature_unit`, `wind_speed_unit`; WMO code table; "The API only returns numeric weather codes"; error object). Read 2026-12-07, plus one test request with the documentation's example coordinates.
- Terms: https://open-meteo.com/en/terms (non-commercial limits, privacy). License: https://open-meteo.com/en/license (CC BY 4.0, link next to displayed data). Read 2026-12-07. Icon names and the module teaching example: `tess-shell:src/tess_shell/shipped/Icons/mdi.json`, `tess-shell:docs/guide/writing-a-module.md` (read at origin/main, 2026-12-07).
- [[Battery Module]], [[Network Module]], [[Clock Module]], [[Calendar Popup]], [[Notification Mirror Module]], [[Power Menu Module]], [[Popup]], [[List]], [[Loading States]], [[Error States]], [[Empty States]], [[Banner]], [[Progress Indicator]], [[UXREQ-004 Accessibility roles]].
- WCAG 2.2 SC 1.4.1, 1.4.3, 1.4.11, 2.1.2, 2.5.3, 2.5.8, 4.1.3: https://www.w3.org/TR/WCAG22/. WAI-ARIA 1.2 roles `dialog`, `list`, `listitem`, `heading`, `group`: https://www.w3.org/TR/wai-aria-1.2/. WMO code tables 4677 and 4680 not read #needs-verification.
