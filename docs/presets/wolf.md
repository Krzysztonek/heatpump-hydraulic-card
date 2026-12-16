# Wolf preset (CHA and other Wolf heat pumps with a compressor status)

**Status: partly confirmed.** `wolf_smartset` on a CHA; `wolflink` from the entity states of the same installation. Back to the [README](../../README.md#supported-heat-pumps).

One preset, `wolf`, serves two integrations:

- the core [Wolf SmartSet Service](https://www.home-assistant.io/integrations/wolflink/) integration (`wolflink`), read-only, built on [wolf-comm](https://github.com/janrothkegel/wolf-comm);
- the custom [Wolf SmartSet (read/write)](https://github.com/tibuntu/homeassistant-wolf-smartset) integration (`wolf_smartset`, HACS).

Both talk to the Wolf SmartSet cloud through the WOLF Link home gateway and both also serve gas and oil boilers, so the preset only detects a system that reports a compressor status (Verdichterstatus). `wolf_smartset` is checked first; when both integrations are installed, its entities are used. The integration README recommends disabling `wolflink` for the same account anyway, because two logins from one address make Wolf block the address.

The mapping comes from the integration sources, the wolf-comm heat pump example and the live states of the reference installation (see Evidence). Detection and drawing are confirmed on the reference installation with `wolf_smartset` (card 0.13.1, 2026-10-28), so the preset is marked `tested`. The `wolflink` branch comes from the same installation's entity registry and states and has not been run live.

## Setup

```yaml
type: custom:heatpump-flow-card
preset: wolf
```
For Wolf air/water heat pumps such as the CHA monoblock with a WOLF Link home gateway and the core [Wolf SmartSet Service](https://www.home-assistant.io/integrations/wolflink/) integration. Entity ids are `sensor.<device>_<parameter name>`; the device slug is detected from `sensor.<device>_compressor_status`. Wolf gas and oil boilers use the same integration but have no compressor status, so they are not taken for a heat pump. With several Wolf devices, set `prefix:` (the device slug, e.g. `zuhause`) or pick one with `device:`. The parameter names follow the language of the Wolf portal; the preset expects English names. With another language the entity ids differ, so map them manually.

The same preset also serves the custom [Wolf SmartSet (read/write)](https://github.com/tibuntu/homeassistant-wolf-smartset) integration (HACS, `wolf_smartset`, version 0.3.0 or newer). Its entities are found through the entity registry by translation key, so entity ids and the language do not matter, and `prefix:` is not needed. When both integrations are installed, `wolf_smartset` is used. Leave `device:` unset for it: its entities are spread over several Home Assistant devices (heater, operating module, mixer module, the system). Differences: one mixer circuit only, no party or holiday program, the fault binary sensor of version 0.8.1 or newer as the error instead of a fault code (before 0.8.1 set `errors` by hand), and the DHW target comes from the adjustable number.

What you get:
- operating mode (heating, hot water, run-on, defrost, standby; cooling and frost protection where the unit reports them) and compressor status
- compressor frequency as "running", compressor capacity (%) for the animation speed
- electrical power (heat pump and electric heater) and heat output in kW, giving a live COP
- heat pump flow and return, flow rate (L/min, converted)
- diverter valve heating / hot water and the electric booster heater
- outdoor temperature, DHW temperature and effective DHW target
- mixer circuit flow, pump and status; room temperature and day target; holiday mode as the program chip
- system pressure, sub fault code as error
- tiles: heat for heating, hot water and cooling (totals, so today, week, month and year come from the long-term statistics), heat yesterday / this month / this year, compressor and heater hours

Not mapped on purpose:
- **Buffer:** the header sensor (`header_temperature`, "Sammler") sits in the buffer on some installations and in a hydraulic separator without a buffer on others. If yours is in the buffer, add it:
  ```yaml
  entities:
    buffer_top: sensor.<device>_header_temperature
  ```
- **Electricity counters and DPF/MPF/SPF:** Wolf reports 0 for them without an energy meter at the heat pump, which would give 0 kWh tiles and no COP. With a meter, add them as free entity tiles (see [Stat tiles](../CONFIGURATION.md#stat-tiles)).
- **Repeated parameter names** (`…_2`, `…_3`, e.g. `day_temperature_2`, `prog_select_2`): their order is not fixed, so the preset never uses them.

On/off parameters report `ein` / `aus`; the card understands `ein` as on for pumps, heaters and badges. The integration polls the Wolf cloud once a minute, and all its entities can be `unavailable` for a minute or two at a time; the card then shows dashes until the next update.

## wolflink (core)

Entity ids are `sensor.<device slug>_<parameter name>` with the names in the language of the SmartSet account (English expected). The preset finds the device slug from `sensor.<slug>_compressor_status` and returns it as the prefix; the `device:` option limits the search to one device. List states are the slugs or texts the integration reports (`heizbetrieb`, `at_abschaltung`, `Abtaubetrieb`). Parameter names that repeat get `_2`, `_3` in no fixed order and are never used.

## wolf_smartset (custom)

Since release 0.3.0 (2026-10-26) the integration sets a fixed `translation_key` on curated entities ([ADR-Model-016](https://github.com/tibuntu/homeassistant-wolf-smartset/blob/main/docs/adr/ADR-Model-016-stable-translation-keys.md)). The preset finds entities through the entity registry (`platform: wolf_smartset`), so entity ids, device names and the Home Assistant language do not matter; the prefix is `''`. Leave the `device:` option unset: the entities sit on several Home Assistant devices (Heizgerät, Bedienmodul BM-2, Mischermodul MM1 and the system itself), and the option limits every lookup to one device, so it either loses the circuit keys or finds no compressor status at all. The keys follow the `wolflink` entity-id suffixes where the same value exists there. The source of truth is the [translation keys table in the integration README](https://github.com/tibuntu/homeassistant-wolf-smartset#translation-keys); the table below lists the keys the card uses.

| Card key | Platform | Translation key | Wolf parameter (German label) |
|---|---|---|---|
| `mode` | sensor | `operating_mode_heater` | Betriebsart Heizgerät |
| `status` | sensor | `compressor_status` | Verdichterstatus |
| `compressor` | sensor | `compressor_frequency` | Verdichterfrequenz |
| `compressor_speed` | sensor | `current_capacity_specification_compressor` | Aktuelle Leistungsvorgabe Verdichter |
| `power` | sensor | `power_consumption_wp_ehz` | Leistungsaufnahme (WP + EHZ) |
| `heat` | sensor | `current_secondary_power` | Aktuelle Sekundärleistung |
| `flow` | sensor | `boiler_water_temperature` | Kesseltemperatur |
| `return` | sensor | `return_temperature` | Rücklauftemperatur |
| `volume` | sensor | `hc_flow_rate` | Heizkreisdurchfluss |
| `outdoor` | sensor | `outside_temperature` | Außentemperatur (Heizung) |
| `valve` | sensor | `3_way_diverter_valve_htg_dhw` | 3-Wege-Umschaltventil HZ/WW |
| `heater` | sensor | `electric_booster_heater` | E-Heizung |
| `dhw_top` | sensor | `dhw_temperature` | Warmwassertemperatur |
| `dhw_target` | sensor, else number | `set_dhw_temperature_adjusted`, else `set_dhw_temperature` | Warmwassersolltemperatur (effective target), else Warmwassersolltemperatur eingestellt |
| `hc_flow` | sensor | `flow_temperature` | Vorlauftemperatur (Bedienmodul BM-2) |
| `hc_pump` | sensor | `mixer_circuit_pump`, else `mkp_mixer_circuit_pump` | Mischerkreispumpe, else Ausgang MKP |
| `hc_mode` | sensor | `mixer_circuit_status` | Mischerkreis Status |
| `system_pressure` | sensor | `system_pressure` | Anlagendruck |
| `room` | sensor | `room_temperature` | Raumtemperatur |
| `room_target` | number | `day_temperature_mixer_circuit_1` | Tagtemperatur (Heizung) (Mischerkreis 1) |
| `program` | sensor | `mixer_circuit_demand` | Anforderung Mischerkreis |
| `hours` | sensor | `compressor_operating_hours` | Betriebsstunden Verdichter |
| `aux_hours` | sensor | `e_heating_operating_hours` | Betriebsstunden E-Heizung |

Tiles, the same as with `wolflink`: `heat` yesterday, month and year from `heat_generated_previous_day`, `heat_generated_current_month` and `heat_generated_current_year`; the `heat_heating`, `heat_dhw` and `heat_cooling` totals from `energy_amount_htg`, `energy_amount_dhw` and `clg_energy_amount`; the `hours` and `aux_hours` totals from the two hours counters.

Differences from the `wolflink` branch, following the integration source:

- `hc_pump`: `wolflink` uses `mkp_mixer_circuit_pump` (Ausgang MKP). In `wolf_smartset` that entity duplicates `mixer_circuit_pump` (Mischerkreispumpe) and starts disabled, so `mixer_circuit_pump` comes first and the MKP output is the fallback.
- `dhw_target`: the sensor `set_dhw_temperature_adjusted` ("Warmwassersolltemperatur", 27000800001) is the effective target: it follows the DHW status and drops to 10 °C (frost protection) while hot water is off. The number `set_dhw_temperature` ("Warmwassersolltemperatur eingestellt", 35000900000, 25 to 65 °C) holds the configured value around the clock and is the fallback when the sensor is missing. The integration binds these two keys the other way round from the `wolflink` suffixes; the `wolflink` branch is unchanged and keeps `set_dhw_temperature_adjusted` (48 °C in the reference export of PR 57).
- `room_target`: the number `day_temperature_mixer_circuit_1` instead of the `wolflink` sensor `day_temperature`.
- `program`: the sensor `mixer_circuit_demand` ("Anforderung Mischerkreis", 36000400001). `Automatik aus`, outside the heating time program, is night; `Automatik ein` shows nothing; `Partymodus`, `Urlaubsmodus` and `Sparbetrieb` match the card's default patterns (party, holiday, eco). The other options of the entity (Standby, Permanentbetrieb, Deaktiviert, Estrichtrocknung, Schornsteinfeger, the cooling variants) show nothing. `wolflink` keeps the holiday mode (`holiday_mode`: aktiviert, deaktiviert).
- `errors`: from version 0.8.1 the binary sensor `fault` ("Fault", device class problem). The integration reads the portal's fault messages every ten minutes and turns it on while the list of current faults is not empty ([06ba279](https://github.com/tibuntu/homeassistant-wolf-smartset/commit/06ba27978341c61f4c39c19e1b1a42d40a2189a4): `WolfFaultSensor` in `binary_sensor.py`, translation key `fault`, `CurrentMessages` of `ReadFaultMessages`). The fault code sensor of the same release is not used: a binary problem sensor needs no list of no-error texts. Before 0.8.1 there is no fault entity: the translation key table has no fault code, and the wolf-comm heat pump example description has no fault code parameter either (`Störung` is a state of the compressor status, not a parameter); configure `errors:` by hand there. `wolflink` keeps `sub_fault_code`.
- `room_temperature` starts disabled in `wolf_smartset` (no value without a room sensor at the control unit). Enable it there if you have one; the card then picks it up.

### State texts

`wolf_smartset` reports list states as Wolf delivers them, capitalised German texts (`Heizbetrieb`, `Warmwasser`, `Betrieb`, `Ein`, `Aus`); `wolflink` reports slugs for some of them (`heizbetrieb`, `ein`). The card's maps are case-insensitive, so one entry covers both for most states. Four mixer-circuit states contain a space that `wolflink` turns into an underscore (`AT Abschaltung` becomes `at_abschaltung`); the `hc_mode_map` lists both spellings. The compressor status labels for `Vorspülen` and `Nachspülen` exist for both spellings as well.

## Deliberately not mapped

The same gaps as with `wolflink`:

- Buffer: `header_temperature` (Sammlertemperatur) is the header of the heat pump, not a buffer tank sensor. If your system has a buffer on the header, add `entities: { buffer_top: <the header sensor> }` yourself (the demo does this).
- Electricity counters (`consumption_*`, `jaz_*`, `maz_*`, `taz_*`): they stay 0 without an S0 electricity meter (WP110) and start disabled in `wolf_smartset`, which would give empty COP tiles. `power_consumption_wp_ehz` is used as the live power only.
- `heating_circuit_pump` and `feed_heating_circuit_pump`: the heat generator's own pumps; the card draws the mixer circuit pump.
- `dhw_status`, `set_boiler_temperature`, `average_outside_temperature`, `3_way_diverter_valve_htg_clg`, `mixer_motor`, `mixer_flow_sensor_vf`: no matching card key.
- `set_dhw_temperature`, `day_temperature_heating`, `setpoint_correction`, `program_heating`, `program_dhw`, `time_program_heating`, `time_program_dhw`, `one_time_dhw_charge`: settings; add them to `controls` if you want them on the card.

## Evidence

- `wolf_smartset`: `custom_components/wolf_smartset/translation_keys.py` (the ParameterId to key table), `model.py` (`Parameter.translation_key`, the platform a parameter maps to), `entity.py` (keyed entities drop the name attribute), `sensor.py` (enum sensors return the Wolf display text), `translations/en.json` and `strings.json`, the README sections "Translation keys" and "Entities disabled by default", ADR-Model-016. Checked at release 0.3.0 and on `main` at commit e0b859a (2026-10-26, PR 10, which adds the two time program keys; none of the keys the card uses changed). The fault binary sensor checked at release 0.8.1 (commit 06ba279, upstream review of 2026-11-22).
- `wolflink`: `homeassistant/components/wolflink/const.py` (the `STATES` slug table), see `upstream/wolf.json`.
- State texts: `parameters-examples/heatpumpparameter.json` of wolf-comm, the list items of Betriebsart Heizgerät (27005000001), Verdichterstatus (27005100001), Mischerkreis Status (36000500001), the diverter valve (27001300001) and the Ein/Aus outputs.
- Reference installation (Wolf CHA with BM-2, one mixer circuit and a buffer, `wolf_smartset` 0.5.0, Home Assistant 2026.10.4, card 0.13.0, heating time program 05:00 to 22:00, recorder history 2026-10-25 to 2026-10-27): the live states `Heizbetrieb`, `Standby`, `Heizen`, `Ein` and `Aus`, the units and the German entity ids (`sensor.heizgerat_*`, `sensor.bedienmodul_bm_2_0_*`, `sensor.zuhause_*` on the system device). The sensor `set_dhw_temperature_adjusted` followed the DHW status: 48 °C with `Ein`, `1x Warmwasser` and `Bereit, keine Ladung`, 10 °C with `Aus` outside the DHW window (frost protection), while the number `set_dhw_temperature` stayed at the configured 48 °C (47 °C after a manual change). The earlier reading of "10 °C against a 42 °C tank" was the same effect: the tank was still warm from its last charge. `mixer_circuit_demand` switched to `Automatik aus` at 22:02 and back to `Automatik ein` at 05:01, matching the time program, with `mixer_circuit_status` at `Eco` in between, while the select `program_heating` stayed at `Auto`; `Partymodus`, `Urlaubsmodus` and `Sparbetrieb` were not observed and come from the entity's option list. Every translation key the preset uses resolves to exactly one entity there; `room_temperature` reads `unknown` without a room sensor at the BM-2.
- Confirmation (2026-10-28): the same installation with card 0.13.1, `preset: wolf`, diagnostic report taken during a hot-water charge. `wolf_smartset` 0.5.0 is detected and every preset key resolves to its entity: mode and valve `Warmwasser`, compressor status `Betrieb` at 38 Hz, DHW target 48 °C from the effective target sensor, mixer circuit `Warmwasservorrang` with the pump `Aus`, program `Automatik ein` without a chip. Manual entities on top of the preset: the header sensor as `buffer_top` (as documented), an external electricity meter for `power`, `grid` and `energy_total`, a room sensor for `room` and a template sensor for `starts_today`.

## Known limits

- Confirmed on hardware with `wolf_smartset` only. The `wolflink` branch is built from the same installation's entity registry and seven days of states (PR 57), not from a live run with that integration.
- One mixer circuit. Neither the `wolflink` names nor the `wolf_smartset` keys carry a circuit number, so with `hc_count: 2` the second circuit stays empty instead of repeating circuit 1. The integration will add `_mixer_circuit_2` keys once an installation provides the IDs; the preset then needs a mapping for them.
- `device:` must stay unset for `wolf_smartset` (see above). With `wolflink`, whose entities share one device, it works as usual.
- `wolf_smartset` 0.3.0 or newer is required. With 0.2.1 or older the entities have no translation key and the preset does not detect the integration.
- The SmartSet cloud is polled every 120 s by default with `wolf_smartset` (`wolflink`: 60 s).
