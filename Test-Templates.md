# Test Templates — what to run

A **template** defines a test: target field, dwell, modulation, the operator positions, and one or more **band segments**. Each band segment is a set of frequencies bound to a hardware setup and a cal table. With segments, one test can go across amp/antenna boundaries (for example a 150 W amp below 1 GHz and a 30 W amp above).

![The Test Templates tab](images/radiated-test-templates.png)

## New from a standard

**＋ New from a standard ▾** offers templates that the standards define. Each template was compared with the copy of the text that the lab has:

- ISO 11452-2.
- IEC 60601-1-2 Table 4 (radiated, 3 or 10 V/m) and Table 9 (the fifteen proximity-field spot frequencies, each with its own pulse or FM and level).
- CISPR 35 Table 1 (80–1000 MHz swept, and the 1.8, 2.6, 3.5 and 5 GHz spots).
- IEC 60945 10.4 (10 V/m, AM at 400 Hz, a dwell and steps that agree with its sweep rate).
- IEC 61000-6-1 Table 1.

The **Source** box tells you the edition and clause that each number came from, and the report prints it. Every such template starts **review-required** and unbound. Compare it with the test plan (product standards let the test plan set the dwell and the faces). Bind each band, and clear the flag. The bands are divided where this rack changes amplifier (1 GHz) and where its range ends (3 GHz).

## Frequencies: log steps, linear steps or a spot list

Each band gets its frequencies in one of three ways. **Log steps** are a range and a % (IEC 61000-4-3 permits a maximum of 1 %). **Linear steps** are a range and a step in MHz (ISO 11452-1 Table 2 permits log or linear steps). **Spot frequencies** are a list in MHz, as a product standard gives them. The line below the band tells you what the band will run and the number of frequencies. A spot frequency must have a calibrated point at that frequency: calibrate the list on the Calibrate tab.

## Standard and the rules it brings

If you give the name of a basic standard in **Standard**, the rules of that standard apply to the template. The readiness card refuses a run that does not obey a rule. For **IEC 61000-4-3**: a dwell of at least 0.5 s (8.3) and steps of at most 1 % of the previous frequency (8.4). There is also a warning when every position has the same polarisation (8.3 tests each side in the two polarisations). For **ISO 11452**: a dwell of at least 1 s (4.5) and steps within ISO 11452-1 Table 2 (4.6). A product standard (IEC 60601-1-2, CISPR 35, IEC 60945) sets its own frequencies, steps and dwell. Caffeinated EMC only makes sure that they can run. For a documented deviation, give the name of the lab procedure in Standard. The report prints it.

## Binding an imported template

Imported EMC32 templates are **review-required** when they come in. They cannot run until you do these steps:

1. Bind each segment to a Caffeinated EMC hardware setup and a cal table.
2. Clear the review flag.

The readiness card (on Test Run) tells you each item that is not bound.

## Polarization

Each segment can have a separate **H cal table**. Positions that end in `/ H` use it. Other positions use the main (V) table. The program **refuses** an H position on a band with no H table. The level setting is done in each polarisation (IEC 61000-4-3 6.3.1, ISO 11452-2 8.3.2), and the drive of the V table does not make the H field. A band can also run **one polarisation only** (the box beside its frequencies). The ISO 11452-2 template runs vertical from 80 MHz and adds horizontal from 400 MHz, as 8.1 sets it.

## Modulation — the same 80 % AM, two readings

The **Modulation** row sets the test signal: **CW**, **AM** (depth and rate), **PM** (pulse: on-time and period, or a rate and a duty cycle) or **FM** (deviation and rate). AM has a selection that the standards give only in a definition:

- **Carrier held** (IEC 61000-4-3): the carrier stays at the calibrated level, and the modulation peak goes 5,1 dB above it. This is why a 61000-4-3 calibration is done at 1,8 × the test level. Caffeinated EMC **refuses** a carrier-held AM test above E\_L / 1,8 (6.3.1). The table must record the level at which it was set (E\_L), and the maximum test level is E\_L / 1,8. A uniform area can have positions set at 18 V/m and combined to a 10 V/m table. Such an area keeps E\_L = 18, thus a 10 V/m AM test on it runs. Before a run, Caffeinated EMC also compares the +5,1 dB peak with the amplifier rating.
- **Peak-conserving** (ISO 11452-1 Annex C, "constant peak test level"): the calibrated level *is* the peak. At every point, Caffeinated EMC verifies forward power CW at the calibrated level. Then it decreases the carrier 5,1 dB and switches AM on for the dwell. Calibrate at the test level (the factor of the ISO 11452-2 method is 1). No AM headroom is necessary.

**PM** gates the carrier at the calibrated level. ISO 11452-1:2015 defines it as 577 µs on in a 4 600 µs period (217 Hz, 12,5 %). This is the pattern that the OEM test plans use. The 2025 edition replaces it with a type 2 that is almost the same as radar (3 µs / 3 333 µs). It also has a type 3 that is almost the same as digital mobile (500 µs / 1 000 µs). All three are presets in the Modulation box of the segment. The on-time and period are numbers that you can type.

PM must have a generator with a pulse modulator. The readiness card refuses a pulsed band until the profile of the generator has the quirk `pulseModulator=true`. An R&amp;S SML03 must have option SML-B3. An SMR has the modulator, but it must have option SMR-B14 for the internal pulse source. Make sure that `PULM:STAT?` answers before you set the quirk. Caffeinated EMC controls the modulator as the R&amp;S manuals document it (source and state under `PULM`, timing under `PULSe`). A different make can override the commands with the `pulse…Command` quirks.

**Slow pulse and FM** are the signals of the product standards. IEC 60601-1-2 Table 9 pulses at 18 Hz or 217 Hz with a 50 % square wave, and uses FM (±5 kHz, 1 kHz sine) at 450 MHz. Enter a pulse as a rate and duty, or select the preset. The dwell must cover at least one full period of the signal (56 ms at 18 Hz, a second for a 1 Hz on/off pulse). If not, the plan refuses it. FM keeps the envelope constant, thus headroom is not necessary. FM must have a generator with an FM modulator. This is standard on an R&amp;S SML and is option SMR-B5 on an SMR. Declare it with the quirk `fmModulator=true` after `FM:STAT?` answers. Then, when Caffeinated EMC sets up the signal of a band, it switches FM off and reads it back. It does this at the start and at every band change, whatever state a different program set.

Each **band segment** can have its own signal (the Modulation box on the segment card): Template's, CW, one of the two AM types, PM or FM. Thus one ISO 11452-2 template runs AM to 800 MHz and pulse above it. And thus IEC 60601-1-2 Table 9 gives every row its own signal. The Test Run header shows "per band" when a template does this. The session records the signal that each point ran with, and the report shows it for each band.

## Level setting — substitution on forward power

**Level setting** selects how the program makes the level at each frequency. The default is **Forward power — substitution**. IEC 61000-4-3 8.3 recommends it and ISO 11452-2 8.3.1 makes it mandatory. After the CW check at the calibrated drive, the program levels the generator on the power meter. The target is the forward power that the calibration recorded (scaled to the level of the band), inside a 0.2 dB window. The drive can move from the calibrated drive by the trip margin (+3 dB) at most. It never goes above the ceiling of the generator. If a chain must have more, the chain changed after the calibration. The loop does not follow it, and the point tells you. You see `level.unreached` in the Event Log. You see **Degraded** when the final forward power is farther from the target than the tolerance. Each point records the drive that was used.

**Generator level — replay** keeps the old behaviour (play the calibrated drive, then examine the forward power). It is an intentional selection, and the report records it. Some cal tables have a forward-power column that was calculated and not measured (EMC32 writes such a column when its meter is not in the loop). Such a table gives no power to level to. Thus its bands replay with a warning.

## Safety margins — tight by default, adjustable on purpose

Three dB margins keep a run near the values that the cal table gives for each point:

- **Trip at +3 dB** above the expected value: the field is too high by the same quantity. RF off.
- **Halt at -6 dB** below the expected value: the EUT does not get the field (a rack that is not routed, an amplifier in standby or with a fault, a disconnected cable). The program sets RF off and the run stops. If not, the run would sweep a band with no field and record EUT ok with no field. 6 dB is the uniformity window of the standard.
- **Degraded beyond +/-1 dB**: the point gets a flag, and the run continues.

**Caffeinated EMC never widens a margin by itself**, also when it can see a reason to do so. You can change the margins for each template, inside fixed bounds (trip 1 - 10 dB, halt 3 - 20 dB, tolerance 0.2 - 10 dB). The program refuses a value outside the bounds. It never changes such a value to the nearest bound. A template with wider margins tells you so on the readiness card before RF, and in the log of every session that runs with it. **Reset to tight defaults** sets the margins back to the defaults.

If a serviceable rack trips with an imported EMC32 cal, do not change the margin first: see *Survey chain gain* under Test Run.

## EUT monitor channels

Add channels to monitor the EUT at every dwell: **ping**, **TCP**, **serial**, or **video** (webcam ROIs, see Rehearse). Each channel has a policy: **LogOnly** (an observation) or **FailPoint** (an EUT failure fails the point). See **EUT monitoring**.

## Threshold search

Enable it to let Caffeinated EMC find the susceptibility level. When a monitor reports an EUT failure, the program decreases the level in steps until the EUT recovers. Then it records the threshold. See [**Threshold search**](Threshold-search).

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
