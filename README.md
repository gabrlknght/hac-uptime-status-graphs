# uptime-status-graphs

![Uptime Status Card](./screenshots/uptime-status-card.png)

A compact Home Assistant Lovelace layout that provides service status tiles and uptime graphs. Built from Mushroom template cards, `stack-in-card`, and `uptime-card`, this example dashboard is easy to adapt for your own sensors.

Repository: `hac-uptime-status-graphs`

License: MIT License

<details>
<summary>The card in Home Assistant's dashboard editor</summary>

![Uptime Status Card in the Lovelace editor](./screenshots/uptime-status-editor.png)

</details>

---

## What this is

A small, opinionated Lovelace layout that:
- Shows a summary tile that reports “Everything's Online” or “Something's Wrong”.
- Presents per-service status tiles and uptime graphs.
- Uses Mushroom template cards for concise visuals and `uptime-card` for historical uptime bars.

This repo contains:
- `example.yml` — a sanitized, copy‑ready Lovelace snippet using placeholder sensor IDs. One explicit card block per service — no extra HACS dependencies beyond the ones listed below.
- `example-auto-entities.yml` — the same dashboard, but the per-service card blocks are generated from a single list via the `custom:auto-entities` card instead of hand-copied. Adding a service means editing one list instead of copy-pasting a card block. Requires the additional `auto-entities` HACS card (see Prerequisites). **This variant hasn't been verified against a live Home Assistant instance yet** — test it before relying on it as your primary dashboard, and fall back to `example.yml` if anything doesn't render.
- `README.md` — this guide.

## Prerequisites

Before using this dashboard you must first have a status-monitoring service and the Home Assistant Community Store (HACS) configured:

- Uptime Kuma: this example expects uptime/status monitors created in Uptime Kuma to provide the status sensors that power the uptime graphs and status tiles. See https://uptime.kuma.pet/ for install and usage information.
- HACS (Home Assistant Community Store): this project uses several custom Lovelace cards which are easiest to install and manage via HACS. Ensure HACS is installed and configured before proceeding: https://hacs.xyz/docs/use/configuration/basic/

Install the following custom cards (HACS recommended) before using the example YAML:
- mushroom (mushroom-template-card, mushroom-title-card)
- custom:stack-in-card
- custom:uptime-card

If you use `example-auto-entities.yml` instead of `example.yml`, also install:
- auto-entities (`custom:auto-entities`)

Recommended Home Assistant version: latest stable release.

## Install (Manual)

1. Install and configure HACS (see the link in Prerequisites), then install the dependencies above via HACS (recommended) or add them manually to `www/community/`.
2. Open your Lovelace dashboard (Edit). Choose manual card and paste the contents of `example.yaml` (or use `raw config editor`).
3. Replace the placeholder sensor entity IDs with your own.

## Configuration

This example uses a single `services` array in the templates. Replace placeholders with your actual status sensors. Each status sensor should expose a state that the templates can interpret (the example expects `up` for healthy services). If your sensors use different states, adapt the templates accordingly.

Placeholders used:
- `sensor.service_1_status`, `sensor.service_2_status`, ...

Default icons used in the example are Material Design Icons (mdi:). We recommend using mdi names that are already available in Home Assistant.

## Customization

- Icons: change the `icon:` property per card (e.g., `mdi:home-assistant`, `mdi:plex`).
- Colors: edit `badge_color` and `icon_color` values. If you want dynamic color controls, create an `input_select` or `input_text` helper and reference its state in the templates.

Example color helper (optional):
```yaml
# Create an input_select in your helpers with values [green, red, orange, blue]
# Then reference it in templates (pseudo):
badge_color: "{{ states('input_select.status_color') }}"
```

## Security / Privacy

This example contains only entity IDs and no credentials or hostnames. Before publishing, ensure you have replaced any site‑specific or private values.

## Example usage

0. Add the content of `ts-services_up-down.yml` to your Home Assistant's `configuration.yml` settings, under 'Sensors'. Make sure to customize the sensor names to your own systems' names. Restart HA. 
1. Copy the code `example.yaml` into a Lovelace manual card.
2. Replace the `sensor.service_*_status` placeholders with your sensors.
3. Optionally adjust `hours_to_show` and `bar.amount` in the `uptime-card` sections.
4. Use ok=['up'] or an equivalent setting to help translate the correct bar values as 'on' if your sensor reports back a different status value.

## Files
- `example.yml` — sanitized Lovelace YAML with placeholders, one explicit card block per service.
- `example-auto-entities.yml` — same dashboard, generated from a single service list via `custom:auto-entities` (requires that extra HACS card; not yet verified live — see Files note above).
- `ts-services_up-down.yml` - meta service up/down/unknown check; template sensor.

## Credits
Built with Mushroom, `stack-in-card`, and `uptime-card`.

## License
MIT License — see the official [LICENSE]LICENSE text for terms.
