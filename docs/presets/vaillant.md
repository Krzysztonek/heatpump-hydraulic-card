# Vaillant, Saunier Duval, Bulex, Glow-worm, DemirDöküm (myPyllant)

Preset `vaillant`. Back to the [README](../../README.md#supported-heat-pumps).

**Status: confirmed.** On an aroTHERM plus (#1, #211).

Confirmed on a real Vaillant aroTHERM plus installation with the myPyllant integration (#1, #211). Installation-specific PV, battery, grid and external electricity-meter entities remain optional manual overrides.

With several heating circuits, myPyllant zones are matched through the circuit number in their entity id (`zone_1_circuit_0_…`, `zone_2_circuit_1_…`) ([#223](https://github.com/Sturmi77/heatpump-hydraulic-card/issues/223)). Set `hc_count` to the number of circuits; each zone's actual and target room temperature then appears in its own row of the house overview.

## Setup

```yaml
type: custom:heatpump-flow-card
preset: vaillant
```
The home name prefix is detected from `sensor.<home>_energy_manager_state`. An entity id that ends in a number (`…_energy_manager_state_2`, which Home Assistant adds to an id that was already taken) is found as well; where both exist, the plain id wins. If the detection picks the wrong home or fails, set `prefix: <home>` (the part of the entity ids before the name of the entity).

What you get:
- the energy manager state (standby, heating, DHW, cooling) as the mode
- system flow temperature
- DHW tank and buffer
- circuit 0 flow, setpoint and state
- zone room temperature and target; without zone sensors the zone thermostat (`climate.<home>_zone_…`) serves as room temperature and target
- device power and heating efficiency: the value of the system (`<home>_heating_energy_efficiency`), else that of the heat pump; the hydraulic station (1.0) and a gas boiler of a hybrid are not taken (#502)
- an installation with two prefixes in one home (home-level entities under the account, circuits, zones and devices under the home name, seen after re-adding the integration, #502): with a single home the card also finds the entities under the other prefix; with several homes it keeps to the selected one
- system water pressure as heating pressure
- daily energy of the heat pump (consumed electrical energy and generated heat, heating and hot water) for the energy tiles, chosen by the sensor name (`<home> Device <n> <product> Heat Generated Domestic Hot Water` …), not by the entity id: myPyllant gives these sensors a unique id by their position in the API data (`mypyllant_<system>_<device uuid>_<da_index>_<de_index>` in `DataSensor.unique_id`, sensor.py) and takes the name from the current data. When the order changes, an entity id keeps the old name; on the installation in #502 `…_heat_generated_domestic_hot_water` is named "Earned Environment Energy Heating" (30.3 kWh) and the hot-water heat is `…_heat_generated_domestic_hot_water_2`. Without a name the entity id is the fallback; a sensor named otherwise is never taken
- operating hours and on/off cycles of the heat pump (`<home> Device <n> <product> Operation Time`, `… On/Off Cycles`; the device that reports its power, else the device with the highest heating efficiency) for the details and the hours and starts tiles
- the hydraulic station's operating hours and on/off cycles as the backup heater (aux hours and starts); on the installation that reported them they matched the heater (1.5 h against 4,165 h of the compressor)
- trouble codes

The Vaillant cloud API has no return temperature and no compressor state, and values update every few minutes.

**Daily energy refresh.** myPyllant fetches the daily energy once at start. Since its v0.9.24 the refresh once per night is an option again, off by default (it was always on in v0.9.23). Without it, and without the refresh automation from the myPyllant documentation or "seconds between energy data updates", the energy tiles keep the values from the start of Home Assistant. Turn on "Refresh energy data once per night at 00:30" in the integration's options, or keep your refresh automation. Use `index: {hc: 1, dhw: 1}` for a second circuit or DHW system.
