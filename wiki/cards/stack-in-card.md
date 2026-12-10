# custom:stack-in-card

A community card (install from the Marketplace) that visually merges multiple child cards into one card-like container (single border/background) instead of showing them as separate cards. `mode: horizontal` lays children left-to-right; `mode: vertical` (default) stacks them.

## Pattern used in this repo

Each service in [example.yml](../../example.yml) and [example-auto-entities.yml](../../example-auto-entities.yml) wraps exactly two cards in one `stack-in-card` with `mode: vertical`:
1. A [[cards/mushroom-template-card]] on top: the status tile (icon, name, colored Online/Unknown/Offline text).
2. A [[cards/uptime-card]] below it, at full width: the historical bar graph.

Two of these blocks sit side by side per row: in an outer `horizontal-stack` in `example.yml`, or auto-flowed by a 2-column `grid` in the auto-entities version.

Until `ee1b1d2` (2026-12-10) this used `mode: horizontal`, tile left and bars right. That split the width 50/50, which squashed both halves and needed an overflow hack on the uptime-card ([[troubleshooting/card-mod-overflow-hack]]). Vertical mode gives each child the full width.

## Why it's used here instead of a plain horizontal-stack

`horizontal-stack` gives each child its own card chrome (border/shadow/background), which looks wrong when you want a tile and a graph to look like one unit. `stack-in-card` merges the chrome into a single card, then per-child `card_mod` styling (see [[concepts/card-mod]]) strips borders on the children so only the outer merged card has visible chrome.
