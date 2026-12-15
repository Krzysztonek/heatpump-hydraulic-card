# Contributing

Heat Pump Hydraulic Card deliberately keeps its toolchain small. The browser-based self-test is the main regression suite; Playwright only starts the local server and runs that same suite in Chromium and Firefox.

## Setup

Use Node.js 22 or newer, then install the locked dependencies and browsers:

```bash
npm ci
npm run browsers:install
```

Start the live demo at <http://127.0.0.1:4173/demo/>:

```bash
npm run dev
```

## Checks

Run the complete local gate before opening a pull request:

```bash
npm run check
```

For a faster loop, use `npm run test:chromium`, `npm run test:firefox`, or the interactive `npm run test:ui`. A failed browser test keeps a trace, screenshot, video and text log in `test-results/`; open the HTML summary with `npx playwright show-report`.

New setups and scenarios belong in `demo/setups.js`; assertions belong in `test/selftest.html`. Keep tests deterministic and independent of Home Assistant, the internet and real installations.

### Topology test and drawing snapshot

`test/topology.html` runs next to the self-test and guards the drawing and the flow logic:

- **Snapshot.** Every demo setup in every layout and scenario, and every generated combination in every operating state, is reduced to two fingerprints – the geometry of the schematic and its state (which pipe flows, classes, colours, texts) – and compared with `test/topology-snapshot.js`. A refactor must leave both unchanged.
- **Combinations.** The storage strategies the card draws (direct, parallel buffer, series buffer with and without bypass valve) × hot-water tank (none, tank, tank with solar thermal) × primary pump × 1–6 heating circuits, with source type, emitters, heaters, power sources and layout rotating through the cases. Each combination must render; every pipe must end at another pipe or a component; a flowing pipe must not end at a closed one; components must not overlap; the drawing must stay inside its view box; and the schematic must stay one tab stop with labelled parts.
- **Visible geometry.** Every demo scenario and generated operating state also checks rendered SVG label bounds against other labels, appliance bodies and the view box. A separate matrix exercises all 16 heater subsets on each storage wall with solar and fresh-water ports, including narrow layouts and cooling readouts. Failures identify the configuration and the two elements. Extend the interacting options and their geometry checks when adding a part. The storage and circuit layout rules are in [the topology plan](docs/TOPOLOGY.md#collision-checks).

The browser test runs the page in three parts, side by side and each with its own time limit: `?part=installations` (demos and combinations with the snapshot and their long-text pass), `?part=zones` (zone matrices and field cases) and `?part=languages` (the card's own words in every language). `npx playwright test -g "topology test"` runs all three; the page without `part` runs everything.

A change that alters the drawing on purpose (a new part, a moved label, a changed text) updates the baseline in the same pull request:

```bash
npm run topology:update
```

To see what moved, write the full descriptions before and after the change and compare them:

```bash
node scripts/topology-snapshot.mjs --out before.json
node scripts/topology-snapshot.mjs --diff before.json after.json
```

A label whose text depends on the language, a configured name or a value gets a width budget (`data-fit`, schematic units) up to the next obstacle. The topology test draws everything once more with the longest translation of every text, wide values and long names, and the card's own words must fit their budget unshortened in every language. Zone matrices try every combination of the options that put labels into a circuit row or the heat source; the test font is Roboto (`test/fonts/`), and labels need a gap of 2 units. To look at single cases, open `test/topology.html?only=<regular expression>` in the dev server. A nightly workflow repeats the long-text passes in every language at 360, 600 and 1200 px; one language and width locally: `HFC_SWEEP_WIDTH=360 HFC_SWEEP_LANGS=de npx playwright test --project=chromium --grep "layout sweep"`.

`KNOWN` in `test/topology.html` lists conflicts that are known and not yet solved. Only a new check may add entries there, for conflicts it finds in the drawing as it already was, each narrowed to the cases it hits and naming the issue that will fix it. A change never adds an entry for a conflict it causes itself; it fixes the conflict instead.

**A layout bug comes with its field case.** Turn the diagnostic report of the issue into a test case and commit it with the fix:

```bash
node scripts/report-fixture.mjs report.txt --issue 123 --name "short description" --write
```

The script replaces entity ids by neutral ones and names by placeholders of the same length; options the report does not list can be added with `--set key=value` (for example `--set hc_type=radiator`). Review `test/field-cases.js` before committing.

A pull request that changes the drawing baseline gets the artifact `drawing-changes` with pictures of the changed cases before and after; locally `node scripts/topology-sheet.mjs --base origin/main` writes them to `topology-sheet/`.

If `test/topology-snapshot.js` conflicts after `main` was merged into a branch, do not merge it by hand: take either side and run `npm run topology:update` again.

The update command runs the geometric and flow checks before replacing the baseline. The full description export remains available to diagnose a failing drawing.

The flow logic lives in one method, `_flowModel()`: it decides the operating state, the open side of the diverter valve, the series-buffer bypass and which pipe, circuit and loop flows; `_update()` only draws it. A new hydraulic part adds its pipes there instead of new flags in the drawing code. Without a parallel buffer the circuits and the heat pump are one water loop: the flow model moves them together, and each circuit has a `pump` (its impeller turns) apart from `on` (water flows through it).

## Pull requests without merge conflicts

Several pull requests are usually open at once. Files that every change edits make them collide, so a pull request keeps to these rules:

- **Do not edit `README.md` or `CHANGELOG.md`.** The maintainer updates the table of supported heat pumps, the feature list, the German summary and the preset list of the bug report template (`.github/ISSUE_TEMPLATE/bug_report.yml`) when merging. A new or changed option, entity key or tile is documented in [docs/CONFIGURATION.md](docs/CONFIGURATION.md) in the same pull request.
- **Changelog:** add one file `changelog.d/<pull request number or topic>.md` with the entry as a bullet list (see `changelog.d/README.md`). At release time `npm run changelog:compile` moves the fragments into `CHANGELOG.md`.
- **Preset documentation** goes into `docs/presets/<preset>.md`: what is mapped, what is deliberately not, the evidence (integration source, real installation) and the known limits. Describe the same in the pull request text.
- **Do not list presets in the header comment of `dist/heatpump-hydraulic-card.js`;** it is generic on purpose.
- Add tests as one block with their own section heading in `test/selftest.html`, and refer to demo setups by name, not by position in the list.
- If a pull request still conflicts after another one was merged, merge `main` into the branch and keep both sides of each conflict; the maintainer can do this for you when "Allow edits by maintainers" is on.

## Adding a preset
Presets live in `HFC_PRESETS` in `dist/heatpump-hydraulic-card.js`. A preset consists of:
- `detect(ctx)`, which returns a prefix, or `undefined` when the integration is missing
- `entities(prefix, index, ctx)`, which returns the entity map; values may be candidate lists, and the first existing entity wins
- optional `errors` and `error_ok` for text error sensors
- the mode maps
- `running_states`, `status_labels` and `stat_labels`
- optional `tiles(prefix, index, ctx)`, which returns `{ tile: { period: entity } }` for the stat tile catalog; a `total` counter with long-term statistics also covers today, yesterday, week, month and year

Optional parts of a preset:
- `controls(prefix, index, ctx)` and `details(prefix, index, ctx)`: quick controls and extra rows of the details drawer
- `program_map`, `valve_map` and `sg_ready_map`: raw state → heating program, diverter-valve side or normalized SG-Ready instruction
- `unit_style`, `primary_pump: true` (the heat pump's primary pump is drawn on the flow pipe), `shared_pump: true` (in a single circuit without a buffer the preset's circuit pump is that primary pump), `auto_circuits: false` (the editor must not count further circuits) and `source_type(entities, hass)` (proposes `brine` or `water`)
- `ready(ctx)`: when the integration is present but the mapping needs more (for example data that has not arrived yet); the card then retries every 30 seconds
- `dynamic: true`: the preset maps optional parts by their readings (`ctx.state`); the card resolves it again every minute and rebuilds when a mapping has appeared, so parts that report late are not lost. Nothing is removed when a sensor drops out for a moment.

`ctx.key(platform, domain, translation_key)` looks entities up in the entity registry, independent of language and entity ids. `ctx.match(regex, platform)` matches entity ids by pattern.

Pull requests for other brands are very welcome: documentation of a new preset goes into `docs/presets/`, the changelog entry into `changelog.d/`, and the README stays untouched.

## Translations

Languages are built into the card and may be partial. [docs/TRANSLATING.md](docs/TRANSLATING.md) explains where the texts live and how to add a language. `npm run i18n:check` (part of `npm run syntax`) verifies the language blocks and lists missing texts. Add a changelog fragment, do not edit `README.md`.

## Release contract

`npm run release:check` verifies that `package.json`, `HFC_VERSION`, the HACS distribution filename and the changelog agree and that the changelog fragments are well-formed. On a tag build, the tag must be `v<version>` and no fragment may be left in `changelog.d/`. Before tagging, run `npm run changelog:compile` in the release pull request and rename the `## Unreleased` heading to the version. The same command brings `docs/COVERAGE.md` and the coverage cells of the README up to date (`npm run coverage`); on a release branch (`release-<version>`) `npm run syntax` fails while they are stale, so the release pull request cannot be merged with old numbers.

The recommended required checks for the default branch are `HACS validation`, `Quality`, `Browser / chromium` and `Browser / firefox`.

## Scope of the drawing

The schematic is drawn from fixed slots: every part (heat pump, boiler, valve, tanks, circuits) has one place, the same on every installation, and the layout is tested for all of them in every language and width ([topology plan](docs/TOPOLOGY.md)). It shows what role a part plays in the water circuit, not where it stands in the boiler room. Requests about the drawing fall into three groups:

| Request | Example | What happens |
|---|---|---|
| Layout bug | a text covered or cut off, a pipe that flows the wrong way, a wrong state | Fixed within the slot, with the field case of the report ([topology test](#topology-test-and-drawing-snapshot)). |
| New hydraulic variant | a fresh-water station on a dedicated hot-water buffer | Added to the catalog of variants and weighed by how common it is, not built for one installation. A sketch and the diagnostic report help. |
| Look for one installation | move the boiler, swap two parts, change the spacing | Declined and labelled `by design`. The card offers colours (`--hfc-*`), layouts, names and which values are shown instead. |

Questions about settings and configuration belong in the [Q&A discussions](https://github.com/Sturmi77/heatpump-hydraulic-card/discussions/categories/q-a); the [FAQ](docs/FAQ.md) answers the common ones.

## Issue and release lifecycle

- Bugs take priority over enhancements. Reproduce them first and add a regression test with the fix.
- Do not guess preset entity mappings. Add them only from integration source evidence or reviewed diagnostic data from a real installation.
- A merged change that has not shipped stays open with the `ready for release` label. The merge comment should link the pull request and summarize its checks.
- When the containing version is published, assign its version milestone, remove `ready for release`, add a release comment and close the issue.
- Contributor-owned pull requests stay with their contributor unless they explicitly hand over the work. Follow-up work should not silently absorb or replace them.
- Umbrella issues remain open while only one sub-part is delivered; record the shipped part in a comment and keep the remaining scope explicit.

## Tracking upstream integrations

Presets depend on other projects' entity ids and state texts. `upstream/<preset>.json` lists the repositories and files a preset is built on, and the workflow `Upstream watch` opens one issue per preset when those files change (see `upstream/README.md`). A pull request for a new preset adds its own `upstream/<preset>.json`. After reviewing an upstream change, run `npm run upstream:ack -- <preset>` and close the issue.

## Preset and language coverage

[docs/COVERAGE.md](docs/COVERAGE.md) shows how much of the card each preset can fill and how complete each language is; the coverage of each preset in the README's table of supported heat pumps comes from it. `scripts/coverage.mjs` measures it from the card: every lookup of a preset is answered as if the entity existed, so the numbers do not depend on one installation. A field the integration does not offer, or offers in a form that does not fit, goes into `unmapped` of `upstream/<preset>.json` with a short reason, and leaves the percentage; `npm run coverage -- --open` lists the fields that are neither mapped nor explained. `npm run syntax` checks that every `unmapped` entry names a counted field that the preset does not map. Contributions do not regenerate the page or the README; the release pull request does (see [Release contract](#release-contract)).
