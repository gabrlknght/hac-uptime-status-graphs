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
- `example.yml` — a sanitized, copy‑ready Lovelace snippet using placeholder sensor IDs. One explicit card block per service — no extra Marketplace dependencies beyond the ones listed below.
- `example-auto-entities.yml` — the same dashboard, with the per-service card blocks placed in a `custom:auto-entities` grid that arranges them in two columns automatically. Each service's block is still written out in full, as in `example.yml`; what you skip is pairing services into rows by hand. This is the layout the preview screenshot comes from. Requires the additional `auto-entities` card from the Marketplace (see Prerequisites).
- `README.md` — this guide.

## Prerequisites

Before using this dashboard you need a status-monitoring service and a few community dashboard cards:

- Uptime Kuma: this example expects uptime/status monitors created in Uptime Kuma to provide the status sensors that power the uptime graphs and status tiles. See https://uptime.kuma.pet/ for install and usage information.
- Home Assistant 2026.11 or later: the custom cards below are installed from the built-in Marketplace (**Settings → Marketplace**), which needs no setup beyond accepting its community-content notice the first time you open it. See https://www.home-assistant.io/integrations/marketplace/

Install the following cards from the Marketplace (filter to **Dashboards**) before using the example YAML:
- Mushroom (mushroom-template-card, mushroom-title-card)
- custom:stack-in-card
- custom:uptime-card
- card-mod (applies the `card_mod:` styling used throughout the examples)

If you use `example-auto-entities.yml` instead of `example.yml`, also install:
- auto-entities (`custom:auto-entities`)

Recommended Home Assistant version: latest stable release.

## Install

1. In **Settings → Marketplace**, search for each card listed in Prerequisites, open it, and select **Install**. The Marketplace registers each card as a dashboard resource for you; reload your browser afterwards so the cards load. (If you manage dashboard resources in YAML, the install dialog shows the resource line to add yourself.)
2. Open your Lovelace dashboard (Edit). Choose manual card and paste the contents of `example.yml` or `example-auto-entities.yml` (or use `raw config editor`).
3. Replace the placeholder sensor entity IDs with your own.

## Configuration

Each service appears in three places: the `services` list in `ts-services_up-down.yml`, the summary tile's `entities:` list and name lookup, and that service's own card block in the layout file. Replace the placeholders in all three with your actual status sensors. Each status sensor should expose a state that the templates can interpret (the example expects `up` for healthy services). If your sensors use different states, adapt the templates accordingly.

Placeholders used:
- `sensor.service_a_status` through `sensor.service_h_status` (labelled Service A–H)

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
1. Copy the code from `example.yml` (or `example-auto-entities.yml`) into a Lovelace manual card.
2. Replace the `sensor.service_*_status` placeholders with your sensors.
3. Optionally adjust `hours_to_show` and `bar.amount` in the `uptime-card` sections.
4. Use ok=['up'] or an equivalent setting to help translate the correct bar values as 'on' if your sensor reports back a different status value.

## Files
- `example.yml` — sanitized Lovelace YAML with placeholders, one explicit card block per service.
- `example-auto-entities.yml` — same dashboard, laid out in a `custom:auto-entities` grid instead of hand-paired rows (requires that extra card).
- `ts-services_up-down.yml` - meta service up/down/unknown check; template sensor.

## Credits
Built with Mushroom, `stack-in-card`, and `uptime-card`.

## License
MIT License — see the official [LICENSE]LICENSE text for terms.
