# Manual: Router instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 2 switch and routing mainframes for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The switch matrix must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: 3235.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.Router/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

## Operate

1. Read `_komand/declared.json` in the parent to see which address the file declares as a 3235.
2. Open the Router panel in the OS.

> **CAUTION:** Disconnect sensitive equipment before you close relays.

3. Close a crosspoint to connect one input to one output.
4. Push ALL OPEN to open every relay.
5. Listen for the relays. The unit does not answer commands.

## Screen description

The screenshot is the panel template from the BIM part. It shows the status fields and two buttons. The family file `gui/Router.json` also holds the Coax, EDAC and Aux cards.

![The 3235 panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-3235.png)

*The 3235 panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The unit is not found by a scan | The 3235 answers no query, not even `*IDN?` | Declare it in `_komand/declared.json` |
| A lamp shows a closed relay that is open | A lamp shows what was commanded, not a readback | Push ALL OPEN to return to a known state |
| Relays click at the top of the hour | `declared.on_the_hour` closes all and then opens all | This is normal |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- The unit sends no reply, so you cannot read back its state.
- `Close_All` connects every input to every output. Let only the hour cycle or a person send it.
- Card commands from 2026-11-12 are not in the BIM part yet.
