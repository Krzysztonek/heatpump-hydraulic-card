# Vaillant flexoTHERM / aroTHERM (vaillant-ebus)

Preset `vaillant_ebus`. Back to the [README](../../README.md#supported-heat-pumps).

**Status: untested.** Built from the integration source and checked against the mapping and field data of a flexoTHERM with a VRC 700 (#634).

## Setup

```yaml
type: custom:heatpump-hydraulic-card
preset: vaillant_ebus
```

For Vaillant heat pumps with the HACS integration [vaillant-ebus](https://github.com/MarkBovee/vaillant-ebus) (domain `vaillant_ebus`), which reads ebusd over TCP and creates its own entities. This is a different integration from the MQTT entities of ebusd (`preset: ebusd`) and from arotherm-genia-ebusd (`preset: arotherm_ebusd`).

The preset finds the entities by their translation keys, so the language of Home Assistant and renamed entity ids do not matter. Circuits and zones share one key (`flow_temperature_hc_n`, `day_temperature_z_n`); the number in the entity name, `(HC1)` or `(Z2)`, tells them apart. Zone n belongs to circuit n.

The preset is built from the integration source (1.18.3) and checked against the mapping and the pitfalls of a flexoTHERM (HMU00) with a VRC 700 in #634. It is not marked as tested until that installation confirms it.

What you get:
- the operating state the integration derives (`Heating`, `DHW`, `Cooling`, `Standby`, `Defrost`) as the mode, the pump state of the HMU as running, defrost
- the compressor power (kW) as power; heat is the yield from the environment (`Thermal Output`) plus the compressor power, as in the ebusd preset (#338)
- flow and return, the building circuit flow, the water pressure as system pressure
- brine in and out and the source pressure on a brine or water unit, drawn as brine-to-water also with only `preset: vaillant_ebus` in YAML (#634); the air inlet on an air unit
- circuits 1 to n: flow temperature, flow target, circuit pump, room target of the zone; room temperature of zone 1
- the hot-water tank (top and bottom), its target and mode, once its sensor reads a temperature
- operating hours, compressor starts, the environmental yield, fans, compressor speed, the refrigerant circuit (evaporation, suction, hot gas, liquid, high and low pressure, valve position, subcooling) where the unit reports them
- stat tiles: electricity for heating, hot water and cooling (today and total), their sum as the electricity tile (the integration has no total counter, #634), starts and hours
- the current error (`none` is no error) and the trouble code sensor as the error chip
- quick controls: the operation mode of the zone and the hot-water mode

## Two readings of one key

The integration can give the same name to two registers. `Return Temperature` is `Status01.temp_1` and `RunDataReturnTemp`; on some firmware the second reads about 1e-41 or stays unknown. The preset takes the one with a plausible reading. If your installation reports both with plausible values and the wrong one is drawn, map `return` in `entities`.

## Not mapped

- **EEV Steps (total):** a step counter, not the valve position; the valve position is `EEV Position`.
- **Compressor Runtime:** does not match the compressor hours on the installation of #634; the hours come from `Compressor Hours (total)`.
- **Mixer Movement (HC n):** read 0 for a month on a mixed circuit (#634).
- **Air inlet temperature on a brine unit:** meaningless there; the brine inlet is used.
- **Alternative point (bivalence) of a circuit:** no translation key; `-21` means off. Map it by hand if you need it.
- **Circulation Pump:** the register does not say whether it is the building circuit or the hot-water circulation.
- **Heat counter:** the controller's `Yield Total` is the yield from the environment only, so no heat total; the electricity per use is in the stat tiles (the heating counter includes the backup heater).
