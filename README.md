# Climate Difference Card

A Home Assistant custom card that compares outdoor and indoor temperature and relative humidity. Its background uses a cold-to-hot severity scale: deep purple for large cold differences, neutral teal near equal, then yellow, orange, red, and red-black for increasingly hot differences.

## Install

Add this as a **JavaScript module** dashboard resource:

`https://github.com/joshfitz/climate-difference-card/raw/refs/heads/main/climate-difference-card.js`

Then add **Climate Difference Card** from the card picker. Its visual editor lets you select:

- Outside temperature and humidity entities
- Inside temperature and humidity entities
- Fahrenheit or Celsius display
- A custom title

## YAML example

```yaml
type: custom:climate-difference-card
title: Outdoor − Indoor
temperature_unit: F
outside_temperature: sensor.outdoor_temperature
outside_humidity: sensor.outdoor_humidity
inside_temperature: sensor.living_room_temperature
inside_humidity: sensor.living_room_humidity
```

Temperatures are automatically converted when the selected display unit differs from the entity's `unit_of_measurement`. Severity colors remain calibrated to the same real-world temperature difference regardless of display unit.

## License

MIT.
