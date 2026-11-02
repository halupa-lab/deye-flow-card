# Deye Flow Card

Home Assistant card for a Deye hybrid inverter: live power flow between PV, grid, battery and the house, in the style of the Deye app.

One JavaScript file, no build step, no dependencies. Read-only: the card only shows states, it does not control anything.

> Work in progress. The card has one view now, the animated power flow (`flow`); more views come next.
> While the card is being rebuilt, its type is `custom:deye-flow-card-dev`.

## What it shows

- Four nodes around the inverter: PV, grid, battery, load, each with its power (W, or kW from 1000 W).
- Direction under the grid and battery: "імпорт" / "експорт", "заряд" / "розряд".
- Battery state of charge inside the battery node, with a battery icon that follows the charge level and charging.
- Moving dots on the lines in the direction of the energy; more power, faster dots.
- Grid outage (optional `grid_status`): grey grid node, crossed-out tower, dashed line.
- A node with no data (`unavailable`, `unknown`, missing entity) is shown dimmed with "—".
- Light and dark theme follow the Home Assistant theme.

## Install (HACS)

1. HACS → ⋮ → Custom repositories → paste this repository URL, category **Dashboard** → Add.
2. Open **Deye Flow Card** in HACS → Download.
3. Reload the browser page.

HACS adds the dashboard resource automatically. Updates come as new releases in HACS.

## Add to a dashboard

Edit dashboard → Add card → search "Deye Flow Card (dev)", or add a Manual card with YAML:

```yaml
type: custom:deye-flow-card-dev
pv: sensor.deye_inverter_pv_power
grid: sensor.deye_inverter_grid_power
battery: sensor.deye_inverter_battery_power
battery_soc: sensor.deye_inverter_battery
load: sensor.deye_inverter_load_power
grid_status: binary_sensor.deye_inverter_grid
```

The entity IDs above are from the [ha-solarman](https://github.com/davidrapan/ha-solarman) integration; use your own.

| Key | Required | Meaning |
|---|---|---|
| `pv` | yes | PV power, W or kW |
| `grid` | yes | Grid power, W or kW; plus = import |
| `battery` | yes | Battery power, W or kW; plus = discharge, minus = charge |
| `battery_soc` | yes | Battery state of charge, % |
| `load` | yes | Load power, W or kW |
| `grid_status` | no | Binary sensor, `on` = grid connected. When `off`, the grid node shows that there is no grid (outage or disconnected) |
| `title` | no | Card title; `''` hides it. Default "Потік енергії" |
| `invert_grid` | no | `true` if your grid sensor is negative while importing. Default `false` |
| `invert_battery` | no | `true` if your battery sensor is negative while discharging. Default `false` |
| `dot_speed` | no | Speed of the moving dots: `2` = twice as fast, `0.5` = twice as slow. Default `1` |

If a required key is missing, the card shows an error that names the key.

## Using the card

- Click a node (or focus it with Tab and press Enter) to open the standard Home Assistant dialog of its sensor with history. The battery node opens the state of charge.
- The dots move for any non-zero power. With "reduce motion" turned on in the operating system, they are hidden.
- Sections view: the card takes the full section width by default and can be made narrower down to half.

## Troubleshooting

- **Card not found after install or update**: reload the browser page (in the companion app, close and reopen it).
- **Which version is loaded**: the browser console shows `deye-flow-card-dev X.Y.Z` when the card loads.
- **Direction is reversed**: set `invert_grid` or `invert_battery`.

## License

MIT
