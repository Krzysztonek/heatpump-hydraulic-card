# LG Therma V R290 (ha-lg-thermav-modbus)

Preset `lg_thermav`. Back to the [README](../../README.md#supported-heat-pumps).

**Status: partly confirmed.** On an HM071HF that heats water with a separate heat pump (#525); hot water and the heaters come from the integration source.

## Setup

```yaml
type: custom:heatpump-hydraulic-card
preset: lg_thermav
```

For LG Therma V R290 monobloc units over Modbus with the HACS integration [LG ThermaV R290](https://github.com/cjungde/ha-lg-thermav-modbus) (domain `lg_thermav_r290`). The integration names its entities in English and gives them no translation keys, so the entity ids are the device slug plus the entity name: `sensor.lg_thermav_r290_outlet_temperature`. The preset finds the device slug from the water pressure sensor of the integration, so a renamed device works as long as the entity names follow it. An entity id you changed by hand is not found; map it in the card configuration.

The preset is built from the integration source (v1.1.1 and the 1.3.0 betas) and its README, and checked against the entity ids in the report of an HM071HF installation (#525). The reporter checked it on that installation with 0.22.0-beta.1 and closed the issue; the unit heats water with a separate heat pump and has the unused entities disabled, so hot water and the heaters are not confirmed.

What you get:
- the compressor bit as running, the compressor speed (rpm), defrost
- the DHW heating bit as the diverter valve: hot water while it is on, heating while the compressor runs otherwise. The integration has no operating-mode entity, so cooling is not shown as a mode of its own.
- outlet and inlet as the heat pump flow and return, the flow rate (l/min), the water pump as the primary pump, the water pressure as system pressure
- the heat output the integration calculates from flow rate and spread (W). The integration reports no electrical power: map an energy meter as `power` for the COP.
- backup heater step 1 as the heater, the DHW boost heater as the tank heater
- the hot-water tank, its target and the DHW switch (off stops the hot-water rule)
- circuit 1 (radiators): target water temperature, setpoint shift, room temperature; circuit 2 (underfloor, `hc_count: 2`): flow temperature, target, setpoint shift, room temperature
- solar collector and solar pump
- the energy state (SG Ready / utility input): `Forced Off` is blocked, `On Recommendation` boost, `On Command` forced, `Normal Operation` normal
- refrigerant circuit: suction, hot gas and liquid gas temperatures, high and low pressure
- the error code (0 is none) and the fault bit as the error chip
- quick controls: operation mode, DHW and silent mode

An installation without a hot-water tank still has the DHW entities; set `dhw_top: null` in `entities` to hide the tank.

## Not mapped

- **Operating mode:** no entity. `select.…_operation_mode` is the setting (Cooling, Heating, Auto), not the current state; the cooling bit is documented as inverted on the R290 in the integration's README.
- **Electrical power and energy counters:** the integration reads none.
- **Air inlet:** the temperatures before and after the evaporator are refrigerant temperatures, not the air.
- **Mixing pump, external water pump:** which circuit they serve depends on the installation.
- **Operating hours and starts:** no registers.
