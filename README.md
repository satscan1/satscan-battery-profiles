# SatScan battery profiles

**Why this exists.** We are building a shared database of brands and models together, so that other users can measure their battery straight away with the right data. Sharing is voluntary. You see beforehand what is shared: only brand, model, the kinds of sensors and the numbers you filled in yourself. Nothing personal goes with it, and you send it yourself. How to take part, and the rules about frozen values and conflicting reports, are in [CONTRIBUTING.md](CONTRIBUTING.md).

Plain JSON that describes battery models for the SatScan apps: how to recognise a battery in Home Assistant, which sensor is which, the factory capacity and reserve, and the warranty. Nothing in here steers a battery.

## Layout

- `schema/profile.schema.json`, `schema/brand.schema.json`: the schemas (`schema_version` 1).
- `brands/<brand>.json`: the name of the brand and its warranty text in English, Dutch and German.
- `profiles/<brand>/<model>.json`: one file per model, with its variants inside.
- `index.json`: the list of the files and the version of the whole set (`set_version`).
- `changelog.json`: what changed in each `set_version`.

## A profile

- `connections`: the ways a model shows up in Home Assistant. Each has the integrations it belongs to (`[]` = any), `dc_measurement` (`true`, `false` or `null` for unknown) and the roles.
- Roles: `soc`, `power_dc`, `voltage_dc`, `current_dc`, `energy_charged`, `energy_discharged`, `power_ac`, `temperature`. A role names the entity by a fixed `key` (the end of the object id, or of the unique id when `match` is `unique_id_end`) or by a `pattern` (a regular expression). Never an entity id of a real home.
- `power_dc` is the battery side (DC). Some batteries have two separate sensors, one for charging and one for discharging (both positive): those are `power_dc_charge` and `power_dc_discharge`, and the monitor calculates the net power from them. When a model gives no DC power, `dc_measurement` is `false` and only the AC side can be measured. `dc_power_source: voltage_times_current` means DC power is voltage times current.
- `device_match` (of a connection, optional): only the devices whose text fits are looked at. A `key` can be a list of alternative names.
- `variants`: the versions of the model, in the order they are tried. `match` is a regular expression on the text of the device. A role can name its key by the end of the object id, the end of the unique id, or either (`match` can be a list). A variant has `capacity` (`nominal_kwh`, `reserve_kwh`, `per_pack` for batteries that are bought in packs), `warranty` (`years`, `cycles`, `eol_pct`, and an optional `text` that replaces the text of the brand) and where the numbers come from (`source`).
- Unknown numbers are `null`, never a guess: when a profile does not know a number, whoever adds the battery fills it in.

## Adding or changing a profile

1. Copy a file of a similar model and change it. Keep to the schema.
2. Add the file to `index.json`, raise `set_version`, and add a line to `changelog.json`.
3. A number that a source of the manufacturer confirms is frozen: see [CONTRIBUTING.md](CONTRIBUTING.md).
4. Do not put anything personal in a profile: no entity ids of your own home, names, addresses, IP or MAC addresses.
