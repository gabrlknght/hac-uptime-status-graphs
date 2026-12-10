# card_mod

Community frontend module (install from the Marketplace) that lets any Lovelace card accept a `card_mod:` block of raw CSS, scoped to that card's shadow DOM. Two forms seen in this repo:

```yaml
card_mod:
  style: |
    ha-card { ... }
```

— a single CSS block targeting the card's own `ha-card` root.

```yaml
card_mod:
  style:
    .: |
      ha-card { ... }
    mushroom-state-info$: |
      .primary, .secondary { ... }
```

— a map form where each key is a CSS selector (`.` = the card itself) and `$` suffix means "pierce into this child component's shadow DOM" (needed because Mushroom's internal `mushroom-state-info` element has its own shadow root that normal CSS can't reach).

## Patterns used in this repo

- Stripping borders/shadows: `border-color: transparent; box-shadow: none;` — used to make stacked cards look like one merged unit (see [[cards/stack-in-card]]).
- Forcing text wrap: `white-space: normal !important; overflow: visible !important; text-overflow: clip !important;` on `.primary`/`.secondary` inside `mushroom-state-info$` — prevents long service names/status text from being clipped/ellipsized.
- Icon scaling: `transform: scale(2)` plus explicit width/height on `ha-icon`/`.icon` — used on the summary tile to make its icon visually larger than default.
- State-driven text color: card_mod styles are Jinja templates with a `config` variable holding the card's own config, so one copy-pasteable block can color `.secondary` by the card's entity:
  ```css
  .secondary {
    {% set s = states(config.entity) %}
    color: {{ 'var(--green-color, #4caf50)' if s == 'up'
              else 'var(--orange-color, #ff9800)' if s == 'unknown'
              else 'var(--red-color, #f44336)' }} !important;
  }
  ```
  Gotcha: this reads `entity:`, not whatever entity the card's `secondary:` Jinja checks. If the two differ, the text and its color disagree (a nonexistent entity reads as `unknown`, so you get orange "Online").
- Tightening a child card: negative margins on `ha-card > div` trim built-in padding (used on the uptime-card, see [[cards/uptime-card]]). The old `left: -N%; width: M%` overflow hack is retired: [[troubleshooting/card-mod-overflow-hack]].

## Gotcha

`$`-suffixed selectors only work if the target element actually uses Shadow DOM and card_mod knows how to pierce it. If a style isn't applying, check whether the target needs the plain `.` form instead, or a different child selector.
