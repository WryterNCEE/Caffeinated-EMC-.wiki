# When an instrument misbehaves

**First step: open the diagnostic trace** (File → Open diagnostic trace). It shows the exact command that was sent, the exact reply, and the timing. Usually the answer is there.

- **An instrument won't identify / the scan shows it silent** — it is possible that it answers without EOI. The TS-RSP does: the scan tries again with `?termchar=lf`, and its pack examines the reply with `expectIdn`. It is also possible that it is pre-488.2 and answers only a legacy `ID?` (the scan then sets `noIdn`). If not, make its profile manually with the correct address.
- **A power-meter channel returns a wrong or stale value** — examine its read-dialect and unit quirks. Some meters keep an old value after they refuse a query. The guard layer of Caffeinated EMC compares every read with the error queue. Thus an incorrect dialect shows as a clear error in the trace.
- **The generator logs 'Output unleveled'** — the program shows it for each point from the error queue of the generator. Examine the path/level. It can mean that the amp does not supply power.
- **The run ended 'halted-generator-refused'** (`gen.rejected` in the log) — the generator refused a FREQ, POW or modulation setting (a negative SCPI code such as -222 Data out of range). The program recorded the point as Inconclusive, and RF was never on for it. The range or options of the generator do not cover what the template asks for. Compare the band and ceiling of the profile in Device List with the unit. Also examine the levels of the template.
- **The plan says the calibration FAILED between two points** — the cal table records the frequencies at which it could not get the level. Interpolation never goes across a span that contains such a frequency. A level calculated from the adjacent points would tell that the chain could make a field that it could not make. Calibrate those frequencies again, or keep the test away from them.
- **A run refuses to start: 'EMC32 is running'** — close EMC32. The bus lockout protects you.
- **\`bus.retry\` / \`bus.recovered\` in the event log** — an instrument did not send a reply, and a device clear made it answer again. One such event is not important. A pattern of events means an unreliable cable, a GPIB address that is almost unserviceable, or a query for which a longer `timeoutMs` quirk is necessary.
- **The run stopped with outcome 'bus-fault'** — the instrument that the dialog names did not answer, also after a device clear and a retry. Examine its power, cable and address. The trace shows the last exchange. The points before the fault are saved. To set the power off and on again usually corrects an instrument that fully stopped.
- **A caffeinated-probe/LUMILOOP probe faults** — make sure that the bridge/server still runs on that port.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
