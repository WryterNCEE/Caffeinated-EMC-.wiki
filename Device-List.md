# Device List — your instruments

A **device profile** is one instrument as data. It contains the class, model, serial number, transport (how Caffeinated EMC connects to the instrument), safety limits and quirks. The classes are generator, power meter, field probe, switch and amplifier.

![The Device List tab with the instruments of the simulated bench](images/radiated-device-list.png)

## Adding instruments

The fast procedure is **Devices → Scan for instruments**. The scan looks at each address on the bus and identifies each instrument. Then you can make a profile with the correct transport and with a **device pack** applied. The device pack supplies the dialects, init commands and units (the personality of the instrument). The scan also finds a unit that answers without EOI (the TS-RSP relay panel). The scan tries `?termchar=lf` on a listener that stays silent, and records the address that answered. A pre-488.2 unit that answers only a legacy `ID?` gets the `noIdn` quirk.

You can also add profiles manually: New, fill in the fields, Save.

## Applying a device pack by hand

The scanner sees only the GPIB/VISA bus. Other instruments are a **field probe on \`tcp://\`** (the HI-6005 through caffeinated-probe, the LUMILOOP), a profile that you made manually, or an EMC32 import. For these, select the pack at the bottom of Device Properties and press **Apply pack**. Caffeinated EMC shows each change that it made: the quirks that it added, and each of your values that it **kept**. A fact that you found at the bench always has priority over a pack default. The program also shows the *verify at the bench* notes of the pack. The program saves nothing until you press **Save device**.

## Safety limits — you must set these

Adjacent to the serial number, **Calibration due** (yyyy-MM-dd) and **Certificate** record the calibration of the instrument for the report. A run that uses the instrument after that date gets a warning.

Packs and the scanner never fill in safety limits. This is intentional: the limits come from datasheets:

- **Max drive** (generator): the maximum level. Caffeinated EMC never commands a higher level.
- **Max forward** and **Max reflected** power (amplifier): the sweep validator and the watchdog use them.

Each limit has three boxes: **dBm | dBW | W**. Type in the unit that the datasheet uses or that you usually use. The other two boxes follow. The program never changes the box that you type in. Some values cannot be a limit: a letter typed in error, zero or less in the W box, or more than 1 MW in the dBm or dBW box (this is watts typed in the incorrect box). Such a value changes nothing, and the program gives the reason beside the row. A blank box means that no limit was entered. It never means zero. Trip messages and the setup screens give powers in two units, for example 51.76 dBm (150 W).

> The program permits a physical run with these boxes blank. But Caffeinated EMC gives a clear warning in the readiness card. Set them before real RF.

## Probe server (LUMILOOP LSProbe)

Caffeinated EMC connects to a field probe on `tcp://` through the LUMILOOP TCP Server. The screen of the probe has a **Probe server** block. **Check** asks the server (query-only) if the server operates, if the laser is enabled and ready, and if the probe is ready to measure. It also asks for the serial and the calibrated range of the probe. **Start server** starts the server on this PC when the server does not run. **Laser on** / **Laser off** switch the supply laser.

Laser on first asks you to confirm that the fibres are fully connected. Then it waits for the laser to report that it is ready (about 6 s). It stops immediately if the safety turn-off operates. **The laser is never switched by a run, a survey or a calibration**: only you switch it, here. Switch the laser off before a person touches the probe. The program writes every laser change to the diagnostic trace. The Test Run tab has a **Check probe** button that asks the same question before you press Run.

## Transports

- `visa://GPIB0::20::INSTR` — GPIB (or LAN/USB) through any VISA installation.
- `tcp://host:port` — SCPI over TCP (LAN instruments, the LUMILOOP LSProbe server).
- `virtual://…` — the simulated bench (the SIM devices). There is one bench for each start of the program: a run, a survey or RF KILL leaves the bench in a state, and the next operation finds that state. Where it is important, the bench behaves as the rack does. The generator refuses a signal that an SML03 cannot make. The meter answers in the unit that was set. `virtual://tsrsp?termchar=lf` is the TS-RSP relay panel. The panel answers without EOI. Thus, without `?termchar=lf`, its reads time out as they do on the bus. `virtual://lsprobe` is the LUMILOOP probe. It answers NAN until it has a frequency and a ready laser.
- A VISA address can end in `?termchar=lf` for an instrument that answers without EOI. A bus scan tries it on a listener that stays silent, and records the address that answered.

## Quirks

The behaviour of a specific model is here as data, not code. The quirks are: settle time, read dialects and units for each channel, init commands at connect time, `noIdn` for pre-488.2 units, and `timeoutMs`. `timeoutMs` is the maximum time for a query (default 2000). Increase it for a meter that averages slowly at low level. Then the program does not read a slow answer as a bus problem. Device packs set these values for you. It is rarely necessary to change them manually.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
