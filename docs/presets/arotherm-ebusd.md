# Vaillant aroTHERM / Saunier Duval GeniaAir (arotherm-genia-ebusd)

Preset `arotherm_ebusd`. Back to the [README](../../README.md#supported-heat-pumps).

**Status: partly confirmed.** Checked by the integration's maintainer on a Saunier Duval GeniaAir Max ES 15; the aroTHERM plus VWL 55/6 of #547 has not confirmed it yet.

## Setup

```yaml
type: custom:heatpump-hydraulic-card
preset: arotherm_ebusd
```

For Vaillant aroTHERM / aroTHERM plus and Saunier Duval GeniaAir with the HACS integration [arotherm-genia-ebusd](https://github.com/R91g/arotherm-genia-ebusd) (domain `arotherm_genia_ebusd`). The integration talks to ebusd itself and creates its own devices: outdoor unit, hydraulic station (VWZ MEH), climate controller (sensoCOMFORT / MiPro) and VR 70. Every entity carries a translation key, so the preset finds the entities through the entity registry: device names, entity ids and the Home Assistant language do not matter.

This is a different integration from ebusd's own MQTT discovery. For that one, use [`preset: ebusd`](ebusd.md).

The preset is built from the integration source (after v1.4.1) and the entity list of an aroTHERM plus VWL 55/6 with a sensoCOMFORT (#547). That installation has not confirmed it yet. The integration's maintainer checked it on a Saunier Duval GeniaAir Max ES 15 with a HPIM 7 and a MiPro Sense and added the mappings of the one-time charge, the away mode, the cooling and aux counters, hours and starts per use and the controls (#547).

What you get:
- the outdoor unit's status code (`hmu_status_code`) as the mode, with the same texts as ebusd's `RunDataStatuscode`: compressor and immersion heater phases for heating, hot water and cooling, defrost (`deicing_active`), frost protection, air purging, blocked states. The controller's operating state (`standby`, `heating`, `cooling`, `dhw`) is the fallback. Fault codes such as `fan1_blocked` show as text.
- compressor modulation (%) as running, the compressor speed (rps), defrost, the outdoor fan (`fan1_speed`) and the second fan of the 10.5 / 12.5 kW units (`fan2_speed`, `fan_speed_2`). The integration leaves the second fan's sensor disabled: enable it and set `unit_size: large`, and the second fan of the drawing turns at its own speed; without it both fans follow the first.
- the precise flow and return of the primary circuit, the primary flow rate, the primary pump
- the air inlet temperature as the source, the outdoor temperature the controller displays
- the power of the outdoor unit plus the hydraulic station, so the backup heater counts in; the heat output the integration calculates from flow rate and spread
- the backup heater from its own power sensor `backup_heater_power` (W). The integration creates it as a diagnostic entity that is disabled by default: enable it in Home Assistant to see the heater. The power of the hydraulic station is not used for this, because it reads the heater's standby of about 40 W all the time (#547).
- the hot-water tank, its target (number, else the water heater), the hot-water mode and the circulation schedule (calendar)
- the one-time hot-water charge (`dhw_boost_switch`, `dhw_once`) and the away mode (`holiday_mode_switch`, `program`: on is holiday)
- heating circuit 1: flow, target flow, pump and mixer movement; zone 1: room temperature, target and humidity
- system pressure, solar collector and solar pump
- SG Ready from the hydraulic station (`sg_ready_status`, integration 1.4.1 or newer): `pv_boost` is boost, `evu_lock` and `evu_lock_pv_boost` are blocked
- compressor hours and starts, hot-water hours and starts of the backup heater
- lifetime total of the electricity of outdoor unit and hydraulic station (`energy_total`)
- tiles: electricity in total, per use and for cooling, heat per use, the integration's lifetime COP for heating and hot water and EER for cooling, the energy of the backup heater, compressor starts and hours in total and per use (heating, hot water, cooling starts), the solar thermal yield (disabled by default in the integration)
- quick controls: the operating mode of zone 1, the hot-water mode and target, the one-time charge and the away mode
- refrigerant circuit: evaporation and condensation, suction gas and hot gas, the liquid at the condenser outlet (`condensate_temp`), high pressure, expansion valve position, superheat and subcooling
- the current error of the outdoor unit, the hydraulic station, the controller, the VR 70 and the VR 71 (integration 1.5.0 or newer; each reads `OK` without one) and the integration's fault sensor as the error chip

## Not mapped

- **Diverter valve:** no entity. `setmode_hc_mode` is the mode the controller requests (`auto`, `off`, `heat`, `water`), not the valve position; hot water comes from the status code.
- **Buffer and lower tank sensor:** the VR 70 sensors S1 to S6 sit where the installer wired them. Map the one in your buffer as `buffer_top` and the one at the tank bottom as `dhw_bottom`.
- **Circuit return:** the controller reports no measured return per circuit.
- **Today's energy and starts:** the integration has lifetime counters only. The tiles take today, month and year from the long-term statistics of the totals; a utility meter of your own can be mapped as `energy_today` or `starts_today`.
- **Heat total and total COP:** the integration counts heat per use only (`energy_thermal_hc`, `energy_thermal_hwc`), and `heat_total` and the heat tile read one counter each. They show as the tiles heat heating and heat hot water, with the integration's COP per use. A template sensor of your own that adds both counters (state class `total_increasing`) can be mapped as `heat_total`.
- **Environmental yield:** exists per use (`energy_env_yield_hc`, `energy_env_yield_hwc`) and as the controller's total (`bass3_yield_total`); not mapped, since its relation to the electricity counter of both units is not documented.
- **Mode fallback:** while the outdoor unit's status code is unavailable, the controller's coarse operating state is the mode; the card resolves again when the status code drops out or comes back.
- **Further circuits:** the integration reports heating circuit 1 and zone 1 only; circuits 2 and 3 come with its v1.5.0.
- **Backup heater hours and starts for heating:** `aux_hours` and `aux_starts` read one entity each, the hot-water counters; the heating counters (`stats_vwzio_heater_hc_hours`, `stats_vwzio_heater_hc_starts`) can be put on tiles as entities.
