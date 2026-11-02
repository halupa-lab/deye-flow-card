# Deye Flow Card

Home Assistant card for a Deye hybrid inverter: live power of PV, grid, battery and load.

One JavaScript file, no build step, no dependencies. Read-only: the card only shows states, it does not control anything.

> Work in progress. The card shows the animated power flow diagram; more views come next.

## Install (HACS)

1. HACS → ⋮ → Custom repositories → paste this repository URL, category **Dashboard** → Add.
2. Open **Deye Flow Card** in HACS → Download.
3. Reload the browser page.

HACS adds the dashboard resource automatically.

## Example

```yaml
type: custom:deye-flow-card-dev
pv: sensor.deye_inverter_pv_power
grid: sensor.deye_inverter_grid_power
battery: sensor.deye_inverter_battery_power
battery_soc: sensor.deye_inverter_battery
load: sensor.deye_inverter_load_power
```

| Key | Required | Meaning |
|---|---|---|
| `pv` | yes | PV power, W or kW |
| `grid` | yes | Grid power, W or kW; plus = import |
| `battery` | yes | Battery power, W or kW; plus = discharge, minus = charge |
| `battery_soc` | yes | Battery state of charge, % |
| `load` | yes | Load power, W or kW |
| `grid_status` | no | Binary sensor, `on` = grid connected. When `off`, the grid node shows that there is no grid (outage or disconnected) |
| `title` | no | Card title; `''` hides it |
| `invert_grid` | no | `true` if your grid sensor is negative while importing. Default `false` |
| `invert_battery` | no | `true` if your battery sensor is negative while discharging. Default `false` |
| `dot_speed` | no | Speed of the moving dots: `2` = twice as fast, `0.5` = twice as slow. Default `1` |

Click a node (or focus it with Tab and press Enter) to open the standard Home Assistant dialog of its sensor; the battery node opens the state of charge.

The dots move faster with more power. With "reduce motion" turned on in the operating system, they are hidden.

If a required key is missing, the card shows an error that names the key.
