# Contracts: INSTRUMENT.Router

Every entry, one by one: [Command tables](COMMAND-TABLES.md).

← [Repo README](../../README.md)

Paths that start with `_komand/` or name another stack are in the parent repository or in the APK.audio tree. Line numbers are as of this page.

## `thing.json` (authored)

| Field | Value here |
|---|---|
| `family` | `Router` |
| `folder` | `INSTRUMENT.Router` |
| `roles` | inputs |
| `about` | Switch and routing mainframes: inputs routed to outputs. |

Read by `_komand/family_sdk_docs.py` (`_komand/family_sdk_docs.py:391`) and by WEB.OsApi at `/api/instrument/families`.

## Family entry in the parent `manifest.json`

- `tab` = `1_Router`. The leading digit fixes the port lane (`_komand/generate_device_apis.py:159`).
- `bim.models`: 2 keys that map a model name to a BIM part.

## `<Model>.gui` (model record)

Schema: `_komand/schemas/gui.schema.json`. Required: `model`, `manufacturer`, `type`, `notes`. Keys used in this family: `model`, `manufacturer`, `type`, `notes`, `declared`, `channel_format`, `slots`, `connections`, `vocabulary`.
`manufacturer`, `type` and `notes` must agree with `_komand/knownDevices.json` (`_komand/generate_device_apis.py:75`).

## `<Model>.komand` (command table)

Schema: `_komand/schemas/komand.schema.json` and `command.schema.json`. Top level: `model`, `family`, `set`, `do`, `rig`, `nab`.
Each command: `scpi`, `description`; optional `scpiFast`, `arg`, `args`, `returns`, `group`, `subsystem`, `notes`, `unverified`, `alias_of`, `retired`, `retired_because`, `model_only`, `utopia`.
The AUDIO.komand agent loads the file (`AUDIO.komand/src/repository.rs:121`).

| Table | set | do | rig | nab | unverified | retired |
|---|---:|---:|---:|---:|---:|---:|
| 3235 | 2 | 34 | 0 | 2 | 2 | 0 |

## `<Model>.api.json` (generated)

Top level: `api_version`, `model`, `family`, `manufacturer`, `notes`, `inherited_from`, `service`, `transport`, `verb_mapping`, `summary`, `endpoints`. Do not edit it.

| Model | Port | Commands from | get | set | nab | rig | do |
|---|---:|---|---:|---:|---:|---:|---:|
| 3235 | 15100 | own table | 2 | 2 | 2 | 0 | 34 |
| 3235A | 15101 | `3235` | 2 | 2 | 2 | 0 | 34 |

The port is `15000 + 1 * 100 + model index` (`_komand/generate_device_apis.py:115`). It is an address in the specification. No per-model process listens on it.

### HTTP (served by WEB.OsApi)

- `GET /api/instrument/api?model=<Model>&family=Router`: the whole command surface.
- `GET /api/instrument/Router/<Model>`, `…/<verb>/<command>`, `…/health`: descriptions only.
- `GET /api/instrument/status?protocol=visa&resource=…`: one discovered box and its write topic.
- `POST /api/instrument/send`: one SCPI command; the reply returns in the response.
- Each `api.json` also names `/ws/instrument/Router/<Model>` and `/run/apk/instruments/Router.<Model>.sock` (`_komand/generate_device_apis.py:195`).

### Instrument transport (outbound)

VISA resource templates for LAN, raw socket, HiSLIP, GPIB, USB and serial. Socket ports: raw SCPI 5025, HiSLIP 4880, VXI-11 111, telnet 5024 (`_komand/generate_device_apis.py:138`).

## Bus (MQTT)

| Topic | Direction | Retained | Payload |
|---|---|---|---|
| `APK.audio/Gui/Komands/Router/<Command>` | in | no | `{"command": …}` or a control value |
| `<control>/config` | in | as the panel sends it | `komand_handler`: `enable`, `komand_type`, `command`, `model`, `input_name`, `target` |
| `APK.audio/System/Protocols/visa/Device/Router/<Model>/<Dev>/Write` | out to the box | no | SCPI text |
| `…/<Dev>/Reading/<command>` | out | yes | the split reply |
| `APK.audio/System/Gui/Panels/<device>` | out | yes | the stamped panel |

KOMAND never acts on a retained publish (`AUDIO.komand/src/mqtt.rs:10`). The device root is defined at `PLUGIN.VISA/SRC/src/bus_topics.rs:28`. Panels are published at `ORCHESTRATOR.hunter.VISA/src/instruments/present.rs:183`.

## Panel files (`gui/`)

Files: `Cards.json`, `Router.cad.json`, `Router.dxf`, `Router.json`, `Router.probe.json`.

- `Router.json`: an OCA-style tree (`OcaBin`, `OcaBlock`, fields). The orchestrator stamps it once per device.
- `.cad.json`, `.probe.json`, `.dxf`: the drawing, its probe points and the DXF export.
- `Cards.json`: card, bank and relay map, its `_generated_by` field names `.apk.scripts/build_router_cards.py`, which is no longer in the APK.audio tree.
- Commands that the panel files name: `Close_Card_0`, `Close_Card_1`, `Close_Card_6`, `Close_Card_7`, `Close_Card_8`, `Close_Card_9`, `Close_Channels`, `Connect_Card_6_AB0`, `Connect_Card_6_AB1`, `Connect_Card_6_AB2`, `Connect_Card_6_AB3`, `Connect_Card_7_AB0`, `Connect_Card_7_AB1`, `Connect_Card_7_AB2`, `Connect_Card_7_AB3`, `Connect_Card_8_AB0`, `Connect_Card_8_AB1`, `Connect_Card_8_AB2`, `Connect_Card_8_AB3`, `Connect_Card_9_AB0`, `Connect_Card_9_AB1`, `Connect_Card_9_AB2`, `Connect_Card_9_AB3`, `Open_All`, `Open_Card_0`, `Open_Card_1`, `Open_Card_6`, `Open_Card_7`, `Open_Card_8`, `Open_Card_9`, `Open_Channels`, `Reset_Device`.

The panels and tables come from the BIM part (ROAD-3565). `generate_panels.py --check` in DATABASE.server.BIM compares them.
At the time of this page it reports these files as different from BIM: `3235/3235.komand`, `gui/Router.json`. A regeneration would replace them.

## Declared behaviour (`3235.gui`)

- `declared.listen_only`, `always_on`, `on_connect`, `on_the_hour`, `on_the_hour_gap_ms` (`3235/3235.gui:8`).
- `channel_format`: `SCC`, one slot digit and two channel digits.
- `slots` and `connections`: the channel labels of the frame.
- Which address holds the box is in `_komand/declared.json` (schema version 1).

## Checks

- `python3 _komand/generate_device_apis.py --check`
- `python3 _komand/family_sdk_docs.py --check Router`
- `_komand/check.sh` runs all checks of the library.

## External standards

- SCPI-99: header paths, short forms and the `;` path rule (`_komand/scpi_paths.py`).
- IEEE 488.2: common commands such as `*IDN?`; `*IDN?` goes last in a stacked message.
- VISA resource strings for LAN, GPIB, USB and serial.

## Model folders

A model is a folder that holds `<Model>.gui`. This family has 2. Every folder has `<Model>.gui` and `<Model>.api.json`; the table lists the other files.

| Model | Other files |
|---|---|
| `3235` | `3235.komand`, `3235.scpi.json`, `commands_tree.md` |

`<Model>.scpi.json` is the SCPI tree of the model (`_komand/schemas/scpi.schema.json`, checked by `_komand/scpi_paths.py`). Keys used here: `manual`, `model`, `native`, `optional`, `roots`, `unresolved`.

Other files at the root of the family: `HP 3235 - Programming and routing plan.xlsx`.

## Argument and reply vocabulary of the command tables

- `arg` / `args` keys: `kind`.
- argument `kind` values: `string`.
- `returns` keys: `count`; `returns.type` values: none.
- `utopia` marks (the `UTOPIA` stacked read, `_komand/generate_device_apis.py:450`): none.

## Panel field contract

Keys and values that the files in `gui/` carry, with the line of the first use in that file. The reader column names one place in the code that uses the key.

### `gui/Cards.json` (4315 lines)

- A drawing or probe data file: no widgets, commands or topics.

### `gui/Router.cad.json` (3442 lines)

- Widget `type`: `OcaBin` :3, `OcaTable` :12.
- Bus topics: `APK.audio/Gui/CaptureDrawing/Router/groups` :1962 (and 4 more under `APK.audio/Gui/CaptureDrawing/Router/`); `APK.audio/System/CapturePoints/Router/<serial>/<terminal>` :1136 (and 136 more under `APK.audio/System/CapturePoints/Router/`).

### `gui/Router.json` (6690 lines)

- Widget `type`: `OcaBin` :4, `OcaBlock` :23, `OcaSeparator` :6682, `_GuiActuator` :235, `_GuiButtonToggler` :746, `_GuiMatrix` :37, `_GuiValue` :178, `_SmartLight` :6458, `_TextInput` :6472.
- `komand_type`: `do` :285, `set` :190.
- `sub_path`: `Router` :286, `Routing` :191.
- `command`: `Close_Card_0` :345, `Close_Card_1` :702, `Close_Card_6` :2066, `Close_Card_7` :3428, `Close_Card_8` :4790, `Close_Card_9` :6420, `Close_Channels` :212, `Connect_Card_6_AB0` :1759, `Connect_Card_6_AB1` :1817, `Connect_Card_6_AB2` :1875, `Connect_Card_6_AB3` :1933, `Connect_Card_7_AB0` :3121, `Connect_Card_7_AB1` :3179, `Connect_Card_7_AB2` :3237, `Connect_Card_7_AB3` :3295, `Connect_Card_8_AB0` :4483, `Connect_Card_8_AB1` :4541, `Connect_Card_8_AB2` :4599, `Connect_Card_8_AB3` :4657, `Connect_Card_9_AB0` :6113, `Connect_Card_9_AB1` :6171, `Connect_Card_9_AB2` :6229, `Connect_Card_9_AB3` :6287, `Open_All` :234, `Open_Card_0` :287, `Open_Card_1` :644, `Open_Card_6` :2008, `Open_Card_7` :3370, `Open_Card_8` :4732, `Open_Card_9` :6362, `Open_Channels` :192, `Reset_Device` :6639.
- `input_name`: `channel_list` :193.

### `gui/Router.probe.json` (225 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :12, `OcaTable` :36, `_GuiSweepStatus` :22.
- HTTP endpoints: `/api/discovery/sweep` :27, `/api/poke` :62.
- Bus topics: `APK.audio/Gui/CapturePoints/Router` :40; `APK.audio/System/CapturePoints/Poke` :63; `APK.audio/System/CapturePoints/Router/<serial>/<terminal>` :179 (and 7 more under `APK.audio/System/CapturePoints/Router/`); `APK.audio/System/CapturePoints/Sweep` :26.

| Key | First use | A reader |
|---|---|---|
| `command` | `gui/Router.json:192` | `AUDIO.komand/src/models.rs:31` |
| `converter` | `gui/Router.json:194` | `AUDIO.komand/src/models.rs:35` |
| `enable` | `gui/Router.json:189` | `AUDIO.komand/src/models.rs:25` |
| `endpoint` | `gui/Router.probe.json:27` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/special/SweepStatus/SweepStatus.jsx:44` |
| `input_name` | `gui/Router.json:193` | `AUDIO.komand/src/models.rs:33` |
| `komand_handler` | `gui/Router.json:188` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/MqttProvider.jsx:82` |
| `komand_seed` | `gui/Router.json:175` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:146` |
| `komand_type` | `gui/Router.json:190` | `AUDIO.komand/src/models.rs:27` |
| `poke` | `gui/Router.probe.json:61` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:168` |
| `refresh` | `gui/Router.cad.json:1952` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:196` |
| `source` | `gui/Router.cad.json:1953` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaSchematicRail.jsx:36` |
| `stream` | `gui/Router.probe.json:63` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:409` |
| `sub_path` | `gui/Router.json:191` | `AUDIO.komand/src/models.rs:29` |

## Port map and declared behaviour readers

- `gui/Cards.json` is read by the NMOS bridge (`PROTOCOL.discovery.NMOS/SRC/bridge/src/routermain.rs:52`, `--cards PATH` to override; `router.rs:178`): `_source`, `router{model,description}`, `cards[{id,label,kind,module,sheet,slot,card,banks[],relays[],rows[]}]`. The file also carries `_generated_by`, `_contract`, `backplane`, `edac_channel_map`, `quad_routing`, `conflicts`, `notes`, `unplaced_cards`. `kind` values here: `crosspoint`, `relay_mux`, `gp_relay`.
- The `declared` block of `3235/3235.gui` is read by PLUGIN.VISA (`PLUGIN.VISA/SRC/src/bin/apk-visa/visa/declared_registry.rs:34`).

## Audit coverage

Read (2026-12-24): `thing.json`, this page, and the parent library's Python tools, Rust crate and schemas. The 1 command table(s), the files in `gui/` and the `.scpi.json` files were analysed by script (keys, counts, values, line numbers), not read line by line; samples were read by eye. `<Model>.gui` and `api.json` files: counts and keys by script, a sample read. Not read: `README.md` (generated), `commands_tree.md`, most `SOURCES.md`, `.dxf` drawings and any spreadsheet.
