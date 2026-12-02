# Getting a field probe talking

A field probe that operates makes calibration and closed-loop leveling possible on real hardware. There are two paths and two small bench tools. The two tools are zero-install. Each tool is in its own folder beside the source and is built with its `build.cmd` (see `docs/bench-tools.md`).

## LUMILOOP LSProbe — lsprobe (the clean path)

The LUMILOOP is SCPI over TCP (the LSProbe TCP Server), thus there is no driver DLL. With the server in operation, use this command:

`lsprobe <host> <port>`

It connects, reads the identity, and tries possible field queries (it flags each query that gives a number). Then it gives you a live SCPI prompt to try commands from the LSProbe manual. Caffeinated EMC does not use any of that. The *LUMILOOP LSProbe* device pack (`tcp://` transport, `:MEAS:MAG?`) and the **Probe server** block of the Device List are sufficient for the probe. Use lsprobe to look at the answers of the server.

## HI-6005 — caffeinated-probe (the bridge)

Caffeinated EMC connects to the HI-6005 through the ETS-Lindgren vendor SDK (`ETSProbe.dll`). The SDK is 32-bit and cannot load into Caffeinated EMC. `caffeinated-probe` is a small bridge. It loads the SDK, opens the probe on its COM port and serves it as SCPI over TCP:

`caffeinated-probe COM2 10001`

Then, in Device List, make a Field Probe profile. Use **Apply pack** → *ETS-Lindgren HI-6005*. Set the transport to `tcp://localhost:10001`, and Save. Let caffeinated-probe run for the full session. `caffeinated-probe --sim 10001` serves a constant demo field with no hardware. Thus you can bind and test the profile first. If caffeinated-probe closes during a session, the next read connects again one time (the bus recovery sequence). If the bridge does not come back, you get a clear bus fault.

`probecheck` (also in its own folder) is the low-level tool that confirmed the SDK binding. It is not usually necessary.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
