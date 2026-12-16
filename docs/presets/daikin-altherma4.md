# Daikin Altherma 4 (ha_daikin_altherma4_modbus)

Preset `daikin_altherma4`. Back to the [README](../../README.md#supported-heat-pumps).

**Status: untested.** Built from the integration source and checked against the report of an Altherma 4 with integrated tank (#622).

## Setup

```yaml
type: custom:heatpump-hydraulic-card
preset: daikin_altherma4
```

For Daikin Altherma 4 units over Modbus with the HACS integration [Daikin Altherma 4 Modbus](https://github.com/joklee/ha_daikin_altherma4_modbus) (domain `ha_daikin_altherma4_modbus`). This is not ESPAltherma (`preset: espaltherma`), which reads older Altherma units over their serial port.

The integration gives every entity the register number as translation key (`input_83`, `discrete_11`, `holding_10`), so the preset finds the entities in every language and with renamed devices or areas.

The preset is built from the integration source (v0.7.4) and checked against the report and the answers of an Altherma 4 with integrated tank in #622. It is not marked as tested until that installation confirms it.

What you get:
- **Unit operation mode** as the mode: `stop` idle, `tank_heat_up` hot water, `space_heating`, `space_cooling`. The unit stays on `space_heating` during a defrost; the defrost bit shows it.
- compressor running, defrost, **DHW running** as the diverter valve
- heat pump power consumption as power, the integration's thermal heat output as heat (the card works out the COP from both)
- the water leaving the outdoor unit as flow (else after the backup heater or the plate heat exchanger), return, flow rate, the circulation pump as the primary pump, water pressure, outdoor temperature
- backup heater relay 1 as the heater, the booster heater as the tank heater
- the tank (upper, middle and lower temperature), the reheat target, the DHW mode and single heat-up, once a tank sensor reads
- the main zone as circuit 1 and the additional zone as circuit 2 (`hc_count: 2`): the leaving water target of the zone, the weather-dependent offset, the remote controller's room temperature; with a mixing kit its leaving water and valve position for the main zone
- the liquid refrigerant temperature
- the demand response mode as SG Ready: `free` normal, `forced_off` blocked, `recommended_on` boost, `forced_on` forced
- holiday mode as the program
- unit abnormality (`no_error` is none) and emergency active as the error chip
- quick controls: operation mode, DHW mode, single heat-up, quiet mode

## Not mapped

- **3-way valve (input 37):** reports an external valve; on a unit with an integrated tank it does not move (#622). The DHW running bit is used.
- **Operation mode (input 38):** knows only none, heating and cooling, never hot water.
- **Coefficient of Performance:** the value of this moment, not of a day; the card calculates the live COP itself.
- **Leaving water setpoint (holding 1):** unavailable in weather-dependent mode; the zone target the unit works to is used.
- **Room thermostat setpoint:** two registers carry the same name; map `room_target` by hand.
- **Energy counters, operating hours, starts, refrigerant pressures and the other refrigerant temperatures:** the integration has no such registers.
