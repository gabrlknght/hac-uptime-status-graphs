# Retired: uptime-card `left: -67%` / `width: 150%` overflow hack

**Status: removed in `ee1b1d2` (2026-12-10).** Kept as a page so old links resolve and nobody reintroduces it.

## What it was

When each service was a `stack-in-card` in `mode: horizontal` (tile on the left, uptime bars on the right), every `custom:uptime-card` got:

```css
ha-card {
  position: relative;
  top: 0px;
  left: -67%;
  overflow: visible !important;
  width: 150%; /* 165% on the first block */
  border-color: transparent;
}
```

Horizontal `stack-in-card` splits its width evenly between children, so the bar chart only got half the row. The offset plus oversize width let the chart spill past its half. The explanation was never confirmed live, and the layout looked squashed in practice.

## What replaced it

The redesign switched to `mode: vertical`: the tile sits on top and the uptime-card below it, at full width, so no overflow trick is needed. The uptime-card's `card_mod` is now:

```css
ha-card {
  margin-top: 8px;
  padding: 4px 8px;
  overflow: visible !important;
  border-color: transparent;
  box-shadow: none;
}
ha-card > div {
  margin: -6px 0 -8px 0 !important;
  padding: 0 !important;
}
```

The negative margins on the inner `div` trim the uptime-card's built-in vertical padding so the bars sit close under the tile. `bar.spacing` also went from `10` to `2`, since 24 bars fit easily at full width. See [[cards/uptime-card]] and [[cards/stack-in-card]].
