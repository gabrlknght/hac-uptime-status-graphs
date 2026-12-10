# custom:uptime-card

Community card (install from the Marketplace) rendering a row of colored bars representing an entity's state history (like Uptime Kuma's own bar chart, but inside HA).

## Key options seen in practice

- `entity:` — the sensor whose history is shown (one entity per card instance — no multi-entity support observed in this repo's usage).
- `hours_to_show:` — time window represented by the bars (this repo uses `48`).
- `ok:` — list of state values that count as "healthy"/green (e.g. `[up]`). Anything else is treated as down. Use this when your sensor reports a different healthy-state string than `up`.
- `alignment.tooltip_first: true` — tooltip positioning tweak.
- `show.header` / `show.footer` / `show.status` — toggle the card's own header/footer/status text; this repo sets all three `false` because that information is already shown by the paired [[cards/mushroom-template-card]] in the same [[cards/stack-in-card]].
- `bar.height`, `bar.round`, `bar.amount`, `bar.spacing` — visual tuning of the bar chart (bar count, corner radius, gap, height in px).

## Styling in the vertical layout

In this repo the uptime-card sits full-width under its status tile inside a vertical [[cards/stack-in-card]], with `bar.spacing: 2`. Its `card_mod` adds `margin-top: 8px; padding: 4px 8px`, removes the border and shadow, and sets negative margins on `ha-card > div` (`-6px 0 -8px 0`) to trim the card's built-in vertical padding so the bars hug the tile. These values were tuned on a live dashboard, so check the rendered result before changing them.

The older horizontal layout used a `left: -67%` / `width: 150%` overflow hack instead. It was removed; see [[troubleshooting/card-mod-overflow-hack]].
