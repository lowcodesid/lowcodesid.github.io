# lowcodesid.github.io: Departures

Sid Lammata's personal hub. One passenger, many destinations. It is the layer above the CV, which lives in its own repo at [lowcodesid.github.io/sid-lammata](https://lowcodesid.github.io/sid-lammata/).

Plain HTML, CSS and a little JavaScript. No build step: push to `main` and GitHub Pages serves it.

## Files

| Path | What it is |
|------|------------|
| `index.html` | The hub: split-flap departures board, boarding pass, six gates, 50 before 50 tracker, side builds as luggage tags |
| `50before50/index.html` | Read-only, public version of the 50 before 50 map and tracker |
| `50before50/world-map.js` | World map paths from jsvectormap 1.5.3 (MIT), hosted locally so the map has no CDN dependency |
| `assets/site.css` | Styles and light/dark tokens for the hub |
| `assets/theme.js` | Light/dark mode: follows the device setting, the DAY/NIGHT button overrides it and is remembered across both pages |

## Common edits

- **Departures board rows:** in `index.html`, each `<a class="brow">` row. The `data-flap` text is what the flaps spell out (15 characters max).
- **Gates:** the six `.gcard` blocks under `#gates`.
- **Add a side build:** copy a `<a class="tag">` inside `#baggage`, then update the count in Gate 3 (`3 LIVE · 2 DEMO · 1 CLASSIFIED`).
- **50 before 50 data:** the JSON in `<script id="st">` inside `50before50/index.html`. Countries use `"s":"been"` or `"s":"plan"` with a year; experiences tick off with `"done":"YYYY-MM-DD"`. Also update the `30/50` figures on the hub.
- **Passenger photo:** replace the `SL` inside `.photo` in `index.html` with `<img src="assets/sid.jpg" alt="Sid Lammata">`.

## Design tokens

| Token | Light | Dark |
|-------|-------|------|
| Header bar | `#FFD21F` | `#FFD21F` |
| Background | `#EDEDE7` | `#0C0E10` |
| Board | `#FFFFFF` | `#15181B` |
| Flap text | `#FFFFFF` on `#16181A` | `#FFB31A` on `#22262B` |
| Amber accent | `#8A5A00` | `#FFB31A` |

Type: Archivo (display and body), JetBrains Mono (board, data).

## Contact

[LinkedIn](https://www.linkedin.com/in/sidlammata/) · [GitHub](https://github.com/lowcodesid) · [Instagram: @tothemenandback](https://www.instagram.com/tothemenandback/)
