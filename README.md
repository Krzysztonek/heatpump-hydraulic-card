# Heat Pump Hydraulic Card

[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://www.hacs.xyz/docs/use/repositories/dashboard/#search-repositories)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Validate](https://github.com/Sturmi77/heatpump-hydraulic-card/actions/workflows/validate.yml/badge.svg)](https://github.com/Sturmi77/heatpump-hydraulic-card/actions/workflows/validate.yml)
[![GitHub release](https://img.shields.io/github/v/release/Sturmi77/heatpump-hydraulic-card)](https://github.com/Sturmi77/heatpump-hydraulic-card/releases)

[![Open your Home Assistant instance and open this repository inside HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Sturmi77&repository=heatpump-hydraulic-card&category=plugin)

![Heat Pump Hydraulic Card overview with the animated schematic and feature callouts](docs/social-preview.png)

An **animated hydraulic schematic** for heat pumps in Home Assistant: air, ground (brine) and groundwater sources.

It shows electricity flowing from **PV, battery and grid** into the heat pump, the **diverter valve** switching between hot water and heating, colour-coded **tanks**, the **heating circuits** and your rooms. Animation speed follows the real flow rate. The core is vendor-neutral, and **presets** make it zero-config for popular heat pumps ([supported heat pumps](#supported-heat-pumps)).

**[Try the live demo](https://sturmi77.github.io/heatpump-hydraulic-card/demo/)**: every preset in heating, hot water, defrost and standby, with the matching card configuration. Runs in the browser with simulated data, no Home Assistant needed.

## Getting started

1. **Install** the card through HACS: search for **Heat Pump Hydraulic Card**, download it and reload the browser ([details](#installation)).
2. **Add the card**: edit a dashboard, *Add card*, pick **Heat Pump Hydraulic Card**. It looks for a supported integration and fills in the preset; with two integrations for the same heat pump (myPyllant and ebusd, ViCare and Open3E) it takes the one with more live entities. Without one it shows a short start hint.
3. **Check the preset** in the card editor: the preset field says *Detected* and how many entities it found. If no supported preset is detected, select the heat-pump device in the mapping assistant, review its conservative proposals, or map your entities yourself ([any other heat pump](#any-other-heat-pump)).
4. **Answer the editor's questions**: where the integration cannot tell how the installation is built (a buffer without sensors, the pump of a ViCare installation without a buffer, heating circuits that start at number 2), the editor asks above the fields. The preview shows each answer; it is saved with the card ([FAQ](docs/FAQ.md)).
5. **Fix what the editor reports**: *Check these fields* lists entities that do not fit their field (a temperature as the valve, a counter as the heater, the same sensor in two places), *Missing in the card* lists what the card cannot show without an entity, and entities the preset would use but that are disabled in Home Assistant. The most important fields come first in each group; the rest are under *More fields*.
6. **Something looks wrong?** Look up the symptom under [Troubleshooting](docs/FAQ.md#troubleshooting). Still stuck: copy the diagnostic report (document button on the card), check it for private names and paste it into a [preset feedback issue](https://github.com/Sturmi77/heatpump-hydraulic-card/issues/new?template=preset_feedback.yml).

![Animated Lambda demo: heating, hot water, defrost and standby with timeline, quick controls and statistics](docs/demo.gif)

## Supported heat pumps

Each entry names the brands, the preset with its setup page, the integration it reads, how it was tested and its coverage.

- **Lambda** (EU-L series): preset [`lambda`](docs/presets/lambda.md), integration [lambda_heat_pumps](https://github.com/GuidoJeuken-6512/lambda_heat_pumps) (HACS). Tested on a real installation. Coverage [100 %](docs/COVERAGE.md#lambda).
- **Panasonic** Aquarea (H, J, K, L generation; monoblock, split, all-in-one): preset [`heishamon`](docs/presets/heishamon.md), integration [HeishaMon](https://github.com/heishamon/HeishaMon) with [heishamon-homeassistant](https://github.com/kamaradclimber/heishamon-homeassistant) (HACS). Confirmed on a real installation. Coverage [92 %](docs/COVERAGE.md#heishamon), 1 open.
- **Kronoterm** (ADAPT, ETERA, VERSI, WPLV …): preset [`kronoterm`](docs/presets/kronoterm.md), integration [Kronoterm](https://github.com/Favio25/Kronoterm-homeassistant) (HACS), Cloud API or Modbus. Cloud API confirmed on a real installation; Modbus from the integration source. Coverage [100 %](docs/COVERAGE.md#kronoterm).
- **Viessmann** (Vitocal): preset [`vicare`](docs/presets/vicare.md), integration [ViCare](https://www.home-assistant.io/integrations/vicare/) (core). Tested on real installations (Vitocal 250, Vitocal 200-S). Coverage [76 %](docs/COVERAGE.md#vicare), 3 open.
- **Viessmann** (Vitocal): preset [`open3e`](docs/presets/open3e.md), integration [Open3E](https://github.com/MojoOli/open3e-ha) (HACS, MQTT). Confirmed on a real installation (two heating circuits). Coverage [92 %](docs/COVERAGE.md#open3e), 1 open.
- **Vaillant** (aroTHERM, aroTHERM plus), **Saunier Duval**, **Bulex**, **Glow-worm**, **DemirDöküm**: preset [`vaillant`](docs/presets/vaillant.md), integration [myPyllant](https://github.com/signalkraft/mypyllant-component) (HACS). Confirmed on one aroTHERM plus installation. Coverage [100 %](docs/COVERAGE.md#vaillant).
- **Bosch**, **Buderus**, **Junkers**, **Nefit**, **Worcester**, **Sieger**, **elm.leblanc**, **iVT** (EMS/EMS+ heat pumps such as Buderus Logatherm WLW, Bosch Compress, Nefit EnviLine): preset [`emsesp`](docs/presets/emsesp.md), integration [EMS-ESP](https://github.com/emsesp/EMS-ESP32) gateway (MQTT discovery). Confirmed on a Buderus Logatherm WLW186i installation. Coverage [100 %](docs/COVERAGE.md#emsesp).
- **Bosch**, **Buderus**, **iVT**, **Junkers**, **Nefit**, **Worcester**, **Vulcano** heat pumps in the Bosch/Buderus app cloud (PointT, for example with an MX400 gateway; from integration 0.9.0 also the local access of K40/K40RF gateways), air and ground source: preset [`bosch_buderus_heating`](docs/presets/bosch-buderus-home-comfort.md), integration [Bosch/Buderus Home Comfort](https://github.com/SoftwareSchmied/ha-bosch-buderus-heating) (HACS, `bosch_buderus_heating`). Untested (mapping checked against a manual configuration on one installation). Coverage [100 %](docs/COVERAGE.md#bosch_buderus_heating).
- **Vaillant** aroTHERM / aroTHERM plus (HMU) with a VWZ hydraulic station and sensoCOMFORT / multiMATIC controller: preset [`ebusd`](docs/presets/ebusd.md), integration [ebusd](https://github.com/john30/ebusd) with Home Assistant MQTT discovery. Tested on real installations (aroTHERM plus cascade with two circuits, aroTHERM plus with a buffer). Coverage [100 %](docs/COVERAGE.md#ebusd).
- **Vaillant** aroTHERM / aroTHERM plus and **Saunier Duval** GeniaAir on the eBUS: preset [`arotherm_ebusd`](docs/presets/arotherm-ebusd.md), integration [arotherm-genia-ebusd](https://github.com/R91g/arotherm-genia-ebusd) (HACS). Untested (built from the integration source and the entity list of an aroTHERM plus VWL 55/6, #547). Coverage [100 %](docs/COVERAGE.md#arotherm_ebusd).
- **Vaillant** heat pumps read from ebusd over TCP: preset [`vaillant_ebus`](docs/presets/vaillant-ebus.md), integration [vaillant-ebus](https://github.com/MarkBovee/vaillant-ebus) (HACS). Untested (built from the integration source and checked against the mapping and field data of a flexoTHERM with a VRC 700, #634). Coverage [100 %](docs/COVERAGE.md#vaillant_ebus).
- **Wolf** air/water heat pumps (CHA monoblock) with a WOLF Link gateway: preset [`wolf`](docs/presets/wolf.md), integration [Wolf SmartSet Service](https://www.home-assistant.io/integrations/wolflink/) (core, `wolflink`) or [Wolf SmartSet (read/write)](https://github.com/tibuntu/homeassistant-wolf-smartset) (HACS, `wolf_smartset`). `wolf_smartset` confirmed on a real installation (CHA); `wolflink` from the entity states of the same installation. Coverage [100 %](docs/COVERAGE.md#wolf).
- **Alpha Innotec**, **Novelan**, **Roth**, **Siemens**, **Elco**, **Buderus**, **Nibe**, **Wolf** heat pumps with a Luxtronik controller: preset [`luxtronik`](docs/presets/luxtronik.md), integration [Luxtronik](https://github.com/BenPru/luxtronik) (HACS, `luxtronik2`). Confirmed on one water-to-water installation; air and brine reports welcome. Coverage [93 %](docs/COVERAGE.md#luxtronik), 1 open.
- **NIBE** F series (F370, F470, F730, F750 exhaust air; F1145, F1155, F1245, F1255 brine): preset [`nibe`](docs/presets/nibe.md), integration [NIBE Heat Pump](https://www.home-assistant.io/integrations/nibe_heatpump/) (core, local Modbus or NIBE gateway). F370 and F470 with their own drawing (exhaust air, condenser in the storage). Untested (built from the integration's coil lists and an F470 entity list). Coverage [80 %](docs/COVERAGE.md#nibe), 2 open.
- **Stiebel Eltron** (WPM 3, WPM 3i, WPMsystem, LWZ) and **Tecalor** heat pumps with an ISG: preset [`stiebel_isg`](docs/presets/stiebel-isg.md), integration [Stiebel Eltron ISG](https://github.com/pail23/stiebel_eltron_isg_component) (HACS, `stiebel_eltron_isg`). Confirmed on a WPMsystem; WPM 3, WPM 3i and LWZ from the integration source. Coverage [100 %](docs/COVERAGE.md#stiebel_isg).
- **Stiebel Eltron** LWZ and **Tecalor** THZ integral units without an ISG (LWZ 303/403/404/504, THZ 303/304/403/404/504, LWZ 5/8 CS) on the serial service interface: preset [`thz`](docs/presets/thz.md), integration [THZ](https://github.com/bigbadoooff/thz) (HACS, `thz`). Built from the integration source by its maintainer and checked on one installation (LWZ 5 CS Premium). Coverage [100 %](docs/COVERAGE.md#thz).
- **Samsung** EHS (Mono, Split, TDM) on the NASA bus: preset [`samsung`](docs/presets/samsung.md), integration [esphome-samsung-nasa](https://github.com/Beormund/esphome-samsung-nasa) (ESPHome). Tested on a real installation. Coverage [100 %](docs/COVERAGE.md#samsung).
- **Samsung** EHS on the NASA bus with an RS485 bridge: preset [`ehs_sentinel`](docs/presets/ehs-sentinel.md), integration [EHS Sentinel](https://github.com/echoDaveD/ehs_sentinel_hacs_integration) (HACS). Tested on one installation (reporter of #403). Coverage [100 %](docs/COVERAGE.md#ehs_sentinel).
- **Daikin** Altherma, **ROTEX** (Altherma 3, LT, EPRA, ERGA, EBLA …): preset [`espaltherma`](docs/presets/espaltherma.md), integration [ESPAltherma](https://github.com/raomin/ESPAltherma) (ESP32 on the X10A port, MQTT device discovery of the beta branch). Tested on a real installation (EPRA12EAV3, heating and hot water). Coverage [92 %](docs/COVERAGE.md#espaltherma), 1 open.
- **Daikin** Altherma 4 over Modbus: preset [`daikin_altherma4`](docs/presets/daikin-altherma4.md), integration [Daikin Altherma 4 Modbus](https://github.com/joklee/ha_daikin_altherma4_modbus) (HACS). Untested (built from the integration source and checked against the report of an Altherma 4 with integrated tank, #622). Coverage [100 %](docs/COVERAGE.md#daikin_altherma4).
- **Aira** (6, 8 and 12 kW): preset [`airahome`](docs/presets/airahome.md), integration [ha-airahome](https://github.com/Invy55/ha-airahome) (HACS, Bluetooth). Untested (built from the integration source and the entity list of one installation). Coverage [100 %](docs/COVERAGE.md#airahome).
- **LG** Therma V R290 monobloc: preset [`lg_thermav`](docs/presets/lg-thermav.md), integration [ha-lg-thermav-modbus](https://github.com/cjungde/ha-lg-thermav-modbus) (HACS, Modbus). Untested (built from the integration source and checked against the entity ids of an HM071HF installation, #525). Coverage [84 %](docs/COVERAGE.md#lg_thermav), 2 open.
- **Any other heat pump**: no preset; the editor's mapping assistant or your own `entities` ([any other heat pump](#any-other-heat-pump)).

Which preset should come next? Vote in the [poll](https://github.com/Sturmi77/heatpump-hydraulic-card/discussions/424) or name your heat pump there.

*Coverage* is the share of the core fields (the fields the editor shows first) that the preset fills, out of those its integration offers; details in [docs/COVERAGE.md](docs/COVERAGE.md).

> [!NOTE]
> Presets marked *untested* are built from the source code of their integration and checked with simulated data. Please report whether they work on your installation: [preset feedback form](https://github.com/Sturmi77/heatpump-hydraulic-card/issues/new?template=preset_feedback.yml), with the diagnostic report after reviewing its entity ids for private names. Other heat pumps work with your own entity mapping ([any other heat pump](#any-other-heat-pump)).

## Current status

The current release is **[0.21.1](https://github.com/Sturmi77/heatpump-hydraulic-card/releases/tag/v0.21.1)**, a fix release with Slovenian on [0.21.0](https://github.com/Sturmi77/heatpump-hydraulic-card/releases/tag/v0.21.0), which brought any value or Home Assistant entity as a tile, the last heating run, the NIBE F370 and F470 and Home Comfort on iCom heat pumps. What changed is in the [release notes](https://github.com/Sturmi77/heatpump-hydraulic-card/releases) and the [changelog](CHANGELOG.md), what comes next in the [development plan](docs/ROADMAP.md). Reports from real installations help most, above all for the presets marked *untested*: the [call for testers](https://github.com/Sturmi77/heatpump-hydraulic-card/discussions/453).

## Features

- **Power sources:** PV, battery and grid flowing into the heat pump, taken from the **Energy dashboard** or your own sensors.
- **Heat pump:** mode and status, electrical power, heat output and live COP; the fan and pumps follow the compressor modulation, defrost shows a snowflake (also per unit of a cascade); the system pressure with a gauge at the heat pump. A simplified, logo-free outdoor-unit drawing for 11 brand families (`unit_style`).
- **Heat source:** air, ground (brine loop) or groundwater (`source_type`), with source temperatures, flow rate and pressure thresholds.
- **Diverter valve and tanks:** hot water or heating, colour-coded tanks with up to three sensors, heater rods with their power, an optional second heat generator in series, a series buffer, a combined storage (`storage`) and fresh-water stations or tank in tank (`dhw_type`).
- **Heating circuits:** up to six (`hc_count`) with underfloor, panel or column radiators, flow and target, an optional three-way mixer with its bypass (`hc_mixer`), and the house with the room temperature and target of every circuit.
- **Statistics and timeline:** more than 40 values per period as tiles (today to total, the previous month, 7 and 30 days with their trend, a weather-adjusted COP), the last heating run, any value of the card or Home Assistant entity as a tile, cost with fixed or dynamic prices, and a 24-hour timeline of the operating mode (`timeline_marks`).
- **Details and controls:** a details drawer with operating hours, counters and the refrigerant circuit; quick controls for switches, buttons, selects and numbers on the card.
- **Editor:** detects the integration, fills in the preset, checks every mapping (wrong unit, wrong field, disabled entities) and asks where the integration cannot tell how the installation is built; without a preset it proposes mappings from the heat pump's device. A local **diagnostic report** for support; nothing is uploaded.
- **Layouts and look:** default, compact, wide and wall display, full screen, a phone view with larger key values (`narrow_focus`), card themes and every colour as a CSS variable (`--hfc-*`).
- **Accessible:** keyboard operation with a visible focus frame, screen-reader labels, and `prefers-reduced-motion` is respected.
- **Languages:** English, German, Dutch, Polish, Slovak, Czech, Lithuanian, Turkish, Slovenian and Hungarian built in (a text not yet translated shows in English); your own texts or languages with `texts`.
- **Only what you have:** parts without entities (buffer, tank, power sources, house) are simply not drawn.

| Viessmann preset, radiators | Vaillant preset, DHW run | Lambda zero-config, DHW run |
|---|---|---|
| ![Viessmann preset while heating, with panel radiators](docs/vicare-radiator.png) | ![Vaillant preset during a hot-water run](docs/vaillant-dhw.png) | ![Lambda preset without configuration during a hot-water run](docs/zero-config-dhw.png) |

| Details drawer and quick controls | Ground source, two circuits, heater rod | EMS-ESP preset (Buderus) |
|---|---|---|
| ![Open details drawer with operating data and quick controls](docs/details.png) | ![Ground-source heat pump with brine loop, two heating circuits and a heater rod](docs/ground-source.png) | ![EMS-ESP preset for a Buderus heat pump while heating](docs/emsesp-heating.png) |

![One card from phone to wall tablet: phone light and dark, compact, wide and wall layout](docs/layouts.png)

## Installation

Install through **HACS**: search for **Heat Pump Hydraulic Card** (repository type **Dashboard**), select **Download** and reload the browser; the **Open in HACS** button above opens it directly. A custom repository, a manual installation, [upgrading an installation from before the rename](docs/INSTALLATION.md#upgrading-an-installation-from-before-the-rename) and [other cards with the same name](docs/INSTALLATION.md#other-cards-with-the-same-name) are in [docs/INSTALLATION.md](docs/INSTALLATION.md).

## Any other heat pump

When no supported preset is detected, the editor offers **Find entities on this heat pump device**: pick the device, review the proposals and keep only the ones you want. It matches a short list of exact names and checks unit, device class and domain ([names it matches](docs/CONFIGURATION.md#names-the-mapping-assistant-matches)); a field with several matches stays empty rather than guessed.

Then translate the raw mode states to the card's modes where needed:
```yaml
type: custom:heatpump-flow-card
title: Heat pump
entities:
  mode: sensor.hp_operating_mode
  flow: sensor.hp_flow_temperature
  return: sensor.hp_return_temperature
  power: sensor.hp_power
  dhw_top: sensor.dhw_temperature
  outdoor: sensor.outdoor_temperature
  hc_pump: binary_sensor.heating_circuit_pump
mode_map:
  Heating: heating
  Hot water: dhw
  Defrost: defrost
  Standby: idle
```
The card's modes: `heating`, `dhw`, `cooling`, `defrost`, `idle`, `blocked`, `frost`, `circulate`, `off` (plus `legionella`, `trailing` for the tank). A diverter-valve sensor goes to `valve` (binary, on = DHW) instead of a DHW mode.

## Troubleshooting

The card editor checks the mapped entities and names most problems itself (*Check these fields*). The usual causes, sorted by symptom, are in the [FAQ](docs/FAQ.md#troubleshooting), together with answers to common configuration questions; the [diagnostic report](docs/CONFIGURATION.md#diagnostic-report) lists where each entity comes from.

## Configuration

Everything can be set in the **UI editor**. With a preset, the editor shows whether the integration was detected and fills in every entity the preset found ("Found by the preset"). Only your changes are saved: pick another entity to override one, clear a field to hide it (saved as `null`). In YAML, a preset with two circuits, the wide layout and a timeline:

```yaml
type: custom:heatpump-hydraulic-card
preset: lambda
hc_count: 2
layout: wide
timeline: true
tiles: [cop_heating, cop_heating:month, energy:today, starts]
```

The full reference is in **[docs/CONFIGURATION.md](docs/CONFIGURATION.md)**:

- [Options](docs/CONFIGURATION.md#options), [entity keys](docs/CONFIGURATION.md#entity-keys) and [cascades](docs/CONFIGURATION.md#cascades)
- [Stat tiles](docs/CONFIGURATION.md#stat-tiles): the catalog, periods, cost and your own counters
- [Layout, actions and colours](docs/CONFIGURATION.md#layout-actions-and-colours)
- [Custom texts and languages](docs/CONFIGURATION.md#custom-texts-and-languages), [diagnostic report](docs/CONFIGURATION.md#diagnostic-report), [keyboard and screen readers](docs/CONFIGURATION.md#keyboard-and-screen-readers)
- [Where the numbers come from](docs/CONFIGURATION.md#where-the-numbers-come-from) and the [outdoor-unit drawings](docs/CONFIGURATION.md#outdoor-unit-style-coverage)

Answers to common setup questions are in the [FAQ](docs/FAQ.md).

### Languages

The card follows the Home Assistant language. Built in, and how complete (generated, see [coverage](docs/COVERAGE.md#languages)):

<!-- coverage:languages -->
| Language | Card texts | Editor |
|---|---|---|
| Deutsch (`de`) | 100 % | 100 % |
| Polski (`pl`) | 85 % (35 missing) | 83 % (54 missing) |
| Slovenčina (`sk`) | 99 % (1 missing) | 100 % |
| Čeština (`cs`) | 99 % (1 missing) | 100 % |
| Nederlands (`nl`) | 99 % (1 missing) | 100 % |
| Lietuvių (`lt`) | 99 % (1 missing) | 100 % |
| Türkçe (`tr`) | 99 % (2 missing) | 100 % |
| Slovenščina (`sl`) | 93 % (16 missing) | 92 % (24 missing) |
| Magyar (`hu`) | 98 % (4 missing) | 97 % (9 missing) |
| 日本語 (`ja`) | 98 % (4 missing) | 97 % (9 missing) |
<!-- /coverage:languages -->

Your own wording or another language with `texts` ([custom texts](docs/CONFIGURATION.md#custom-texts-and-languages)); a new built-in language for everybody, editor included: [docs/TRANSLATING.md](docs/TRANSLATING.md).

## Topology
The layout is fixed on purpose: one heat pump (air, brine or groundwater), an optional boiler/second generator in the common flow, a diverter valve, a hot-water tank (or a fresh-water station), an optional buffer in parallel or in series, or instead of tank and buffer one combined storage, and up to six heating circuits (underfloor, panel or column radiators). That covers most single-family installations. A wood stove and rarer second-generator hydraulics remain in the [storage topology plan](docs/TOPOLOGY.md).

## Feedback
Questions about settings and configuration: [Q&A discussions](https://github.com/Sturmi77/heatpump-hydraulic-card/discussions/categories/q-a) and the [FAQ](docs/FAQ.md).

- **Your heat pump works (or not) with a preset?** Please use the [preset feedback form](https://github.com/Sturmi77/heatpump-hydraulic-card/issues/new?template=preset_feedback.yml) – "works" reports help as much as bug reports. Copy the diagnostic report from the document button, review its entity ids for private names, then paste it into the form.
- **Another brand?** Use the same form with "Request a new brand" and paste the reviewed diagnostic report plus any entities the card has not mapped yet.
- **Something broken?** [Bug report](https://github.com/Sturmi77/heatpump-hydraulic-card/issues/new?template=bug_report.yml).
- **Questions, ideas, showing off your setup?** Join the [Home Assistant Community thread](https://community.home-assistant.io/t/card-heatpump-flow-card-animated-hydraulic-schematic-for-heat-pumps-lambda-viessmann-vaillant-bosch-buderus-panasonic/1029598).

## Development
The development plan is in [docs/ROADMAP.md](docs/ROADMAP.md). With Node.js 22 or newer, `npm ci`, `npm run browsers:install` and `npm run dev` serve the [demo](https://sturmi77.github.io/heatpump-hydraulic-card/demo/) at <http://127.0.0.1:4173/demo/>; `npm run check` runs all tests. Setup, tests and how to add a preset: [CONTRIBUTING.md](CONTRIBUTING.md#adding-a-preset).

## Deutsch (Kurzfassung)

Animiertes Hydraulikschema für Wärmepumpen mit Luft, Erdreich (Sole) oder Grundwasser als Quelle: Strom aus PV, Akku und Netz → Wärmepumpe → Umschaltventil → Warmwasser oder Puffer → bis zu sechs Heizkreise. Dazu Kacheln mit über 40 Kennzahlen je Zeitraum, Kosten, Zeitleiste mit Laufdetails, Schnellbedienung, Kombispeicher und Frischwasserstation, Heizkessel als zweiter Wärmeerzeuger, Mischer, Raumübersicht aller Heizkreise und ein Wanddisplay-Layout. Sprachen: Deutsch, Englisch, Niederländisch, Polnisch, Slowakisch, Tschechisch, Litauisch, Türkisch und Slowenisch.

Voreinstellungen gibt es für Lambda, Viessmann (ViCare, Open3E), Vaillant und verwandte Marken (myPyllant, ebusd), Bosch/Buderus und verwandte Marken (EMS-ESP, Home Comfort), Panasonic (HeishaMon), Samsung (ESPHome, EHS Sentinel), Daikin (ESPAltherma), NIBE, Wolf, Kronoterm, Luxtronik-Regler, Stiebel Eltron und Tecalor (ISG, THZ) sowie Aira; welche auf echten Anlagen bestätigt sind, zeigt die Liste [Supported heat pumps](#supported-heat-pumps). Andere Wärmepumpen über den Zuordnungsassistenten im Editor oder `entities` und `mode_map`.

**Erste Schritte:** über HACS **Heat Pump Hydraulic Card** herunterladen und den Browser neu laden; im Dashboard *Karte hinzufügen* → **Heat Pump Hydraulic Card**. Die Karte sucht eine unterstützte Integration und trägt die Voreinstellung ein. Was der Editor meldet (*Diese Felder prüfen*, *Fehlt in der Karte*) beheben; stimmt etwas nicht, das Symptom unter [Troubleshooting](docs/FAQ.md#troubleshooting) suchen oder den Diagnosebericht im [Preset-Formular](https://github.com/Sturmi77/heatpump-hydraulic-card/issues/new?template=preset_feedback.yml) posten. Ausprobieren ohne Installation: [Live-Demo](https://sturmi77.github.io/heatpump-hydraulic-card/demo/).

## License
MIT © 2026 Sturmi77
