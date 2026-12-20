# SatScan battery profiles

**Why this exists.** We are building a shared database of brands and models together, so that other users can measure their battery straight away with the right data. Sharing is voluntary. You see beforehand what is shared: only brand, model, the kinds of sensors and the numbers you filled in yourself. Nothing personal goes with it, and you send it yourself. How to take part, and the rules about frozen values and conflicting reports, are in [CONTRIBUTING.md](CONTRIBUTING.md).

Plain JSON that describes battery models for the SatScan apps: how to recognise a battery in Home Assistant, which sensor is which, the factory capacity and reserve, and the warranty. Nothing in here steers a battery.

## Layout

- `schema/profile.schema.json`, `schema/brand.schema.json`: the schemas (`schema_version` 2).
- `brands/<brand>.json`: the name of the brand and its warranty text in English, Dutch and German.
- `profiles/<brand>/<model>.json`: one file per model, with its variants inside.
- `index.json`: the list of the files and the version of the whole set (`set_version`).
- `changelog.json`: what changed in each `set_version`.

## A profile

- `connections`: the ways a model shows up in Home Assistant. Each has the integrations it belongs to (`[]` = any), `meetbaar` (what can be measured: `dc` = the battery side, `alleen_ac` = only the AC side, `geen` = it is certain that nothing can be measured, `onbekend` = not known) and the roles. A variant can have its own `meetbaar`, which then goes before the one of the connection. Not known is not the same as nothing: when in doubt it is `onbekend`, never `geen`. Battery Capacity Pro measures on the battery side only: it offers a battery with `dc`, asks with `onbekend` whether the power sensor is the battery side, and does not show a battery with `alleen_ac` or `geen`. Those are in the list for the other SatScan apps.
- Roles: `soc`, `power_dc`, `voltage_dc`, `current_dc`, `energy_charged`, `energy_discharged`, `power_ac`, `cell_temperature_max`, `cell_temperature_min`. A role names the entity by a fixed `key` (the end of the object id, or of the unique id when `match` is `unique_id_end`) or by a `pattern` (a regular expression). Never an entity id of a real home.
- `power_dc` is the battery side (DC). Some batteries have two separate sensors, one for charging and one for discharging (both positive): those are `power_dc_charge` and `power_dc_discharge`, and the monitor calculates the net power from them. When a model gives no DC power, `meetbaar` is `alleen_ac`. `charge_sign` says whether `plus` or `minus` means charging, or `unknown`. `dc_power_source: voltage_times_current` means DC power is voltage times current.
- `cell_temperature_max` and `cell_temperature_min` are the highest and the lowest temperature. `soort_temperatuur` of the connection says what they measure: `cel` (the cells) or `batterij` (one temperature of the whole battery, always in `cell_temperature_max`). Never the temperature of a MOSFET, circuit board, inverter, solar cooler or transformer.
- `convert` (of a role, optional) says how a raw value becomes °C: `decikelvin` = (value − 2731) / 10, `tenth` = value / 10. It is only for a sensor without a temperature unit: a sensor that already reports °C (or °F) has been converted by its integration and is not converted again.
- `device_match` (of a connection, optional): only the devices whose text fits are looked at. A `key` can be a list of alternative names.
- `variants`: the versions of the model, in the order they are tried. `match` is a regular expression on the text of the device. A role can name its key by the end of the object id, the end of the unique id, or either (`match` can be a list). A variant has `capacity` (`nominal_kwh`, `reserve_kwh`, `per_pack` for batteries that are bought in packs), `warranty` (`years`, `cycles`, `eol_pct`, and an optional `text` that replaces the text of the brand) and where the numbers come from (`source`).
- Unknown numbers are `null`, never a guess: when a profile does not know a number, whoever adds the battery fills it in.

## Adding or changing a profile

1. Copy a file of a similar model and change it. Keep to the schema.
2. Add the file to `index.json`, raise `set_version`, and add a line to `changelog.json`.
3. A number that a source of the manufacturer confirms is frozen: see [CONTRIBUTING.md](CONTRIBUTING.md).
4. Do not put anything personal in a profile: no entity ids of your own home, names, addresses, IP or MAC addresses.
