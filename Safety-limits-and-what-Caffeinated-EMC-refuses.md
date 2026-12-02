# Guardrails

## Safety limits (you set these)

On each device profile:

- Generator **Max drive dBm** — the program refuses commands above it with a safety error.
- Amplifier **Max forward power W** — the sweep validator compares the modulated peak with it (and with the rating of every path element).
- Amplifier **Max reflected power W** — the trip level of the watchdog.

If a physical run does not have these limits, the readiness card gives a clear warning. Set them from datasheets before real RF.

## What the validator refuses (before any RF)

- A template that is still review-required, or that has unbound segments.
- A cal table that does not cover the swept range (**no extrapolation, ever**).
- A named meter-path correction that is not loaded or does not cover the range.
- A modulated peak that is more than the amplifier rating or the rating of a path element.
- A safety margin outside its permitted range (refused, never changed to the nearest bound), or a tolerance wider than the trip or the halt.
- A routed setup with one of these problems: its switch unit is not found, has no relay map, or does not define a named path. Or it must set one relay to two positions. Or, on a physical panel, it would move a relay that no person verified.
- Segments of one template that are routed through different switch units.
- A level, a forward power of a cal point, a dwell or a step that is zero, negative or not a number. A template with no positions. A plan with no points.
- A template that gives IEC 61000-4-3 or ISO 11452 with a dwell or steps that its standard does not permit (IEC 8.3 / 8.4, ISO 11452-1 4.5 / Table 2).
- A pulsed or FM band on a generator that does not declare the modulator (`pulseModulator` / `fmModulator`), and a dwell shorter than one cycle of the signal of the band.
- Carrier-held AM above E\_L / 1,8, or on a table that does not record its level (IEC 61000-4-3 6.3.1). Also a cal table with a saturation check that failed at the frequencies of the band, unless the table was saved with a recorded reason (6.3.2 step 5).
- A cal table after the validity period of its method. Also a replayed test below the range that the saturation check covers, without a linearity record for the setup.

## EMC32 coexistence

Caffeinated EMC refuses to start a physical run or a bus scan while an EMC32 process runs. Close EMC32 first. Two GPIB controllers on one bus are a known cause of failure on this shared PC.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
