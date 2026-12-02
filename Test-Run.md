# Test Run — running and watching

This is the main screen. Select a template in the toolbar. Read the readiness card. Press **Run**.

![The Test Run tab after a sweep on the simulated bench](images/radiated-test-run.png)

## Where in the sweep

During a run, the **Now panel** replaces the readiness card. It shows the position and the number of positions ("Face 1 / V (1 of 2)"), the band, and the point at this position with its frequency. It also shows the operation that the runner does on the point: *RF off · setting*, *RF on · verifying forward power against the calibration (CW)*, *levelling*, *dwelling · AM 80 % 1 kHz* with the dwell as a bar, *end reading and the EUT monitors*, *recorded*. Below it, the panel shows the next item: the next frequency, or the position or band that the program will ask the operator to set, with RF off. It also shows the time that remains (calculated from the speed of the run until now) and the percentage of the run.

The picture beside the panel draws the bands on a log frequency line. The points done at this position have a tick, and the point in progress has a mark. The picture also shows the positions in run sequence, RF on or off with the stage and the dwell, and the status word of the EUT monitors.

## While it runs

- **Live charts** plot forward power (and the other metrics that you select) vs frequency during the sweep. The points are green/amber/red by verdict.
- **Sweep Points** shows each measured point in a list.
- **Event Log** shows the events as they occur. Right-click to copy a line. Ctrl+C there also copies: it stops a run only outside the lists and text boxes.
- **Operator prompts** show at each position/segment boundary, with a picture. The picture shows the antenna with its polarisation (from the `/ V` or `/ H` of the position) and the band that it will radiate. It also shows the EUT with the name of the position on the face toward the antenna. The procedure of the lab tells you which side of the EUT that is. Caffeinated EMC draws the name and does not make a guess. RF is off while the prompt shows. OK continues. Stop run (or Esc, or the X) first asks "Stop the run?". Yes stops the run and keeps the completed points in the record.

## FIELD readout — the probe as a witness

When the hardware setup has a field probe bound, playback reads it at every point (CW, before modulation). There is one witness for each run: the probe of the setup of the first band. The program shows the reading beside forward power, with the difference from the target in dB. The probe is a **witness**: it never controls the level and never changes a verdict. Playback stays the substitution method. The program stores the reading with the point (CSV column field\_vm, a column in the report). You can show it on a chart as V/m or as dB relative to the target.

- The unit selector (V/m, dBuV/m, dBV/m, W/m2, mW/cm2) changes only the values on the screen. Records are always V/m. The program keeps your selection.
- When there is no reading, the program shows **no reading**, never 0. A probe that is off or out of its calibrated range must not look the same as no field.
- A uniform-field calibration guarantees 0 to +6 dB over 75 % of its grid. Thus ONE probe position that reads 3 to 6 V/m for a 3 V/m target is correct, not an error.
- A witness that is not ready stops the run before RF. A run, a survey or a calibration never switches the laser of a laser-powered probe. You switch it, on its Device List screen (Probe server → Laser on). Switch the laser off before a person touches the probe.

## Survey chain gain — a measured expectation

An imported EMC32 cal usually contains **nominal** forward power: it was calculated from one gain figure, not measured. A real chain changes by several dB around the nominal value (for this lab: 51.5 to 59.9 dB, with a nominal 56). Thus a serviceable rack can trip the tight +3 dB margin. The solution is a better expected value, not a wider margin.

**Survey gain** (toolbar, or Test menu) sweeps the frequencies of the selected template one time, CW, at -30 dBm at the generator (less than half a watt). It records the real gain of each setup. After that, the readiness card tells you that the program compares forward power with the MEASURED reference. The expected value is the planned drive plus the measured gain.

- **It never changes a drive level.** Levels come from the calibration and only from it.
- The antenna radiates during a survey. Make sure that the chamber is closed and that no person is in it. Make sure that the amplifier is in Operate with its gain at the test position. The limits of the amplifier apply during the full survey.
- The forward reading must increase by at least 10 dB when RF comes on. A path with no signal does not read zero: the coupler correction adds 60 dB to its noise floor, and the result looks the same as gain. Thus a path that does not respond to RF stops the survey, and the survey writes **no** reference.
- A reference belongs to the setup exactly as it was during the survey. If you edit the setup, the program does not use the reference (the card tells you). Do the survey again. The reference also gets a flag after 30 days, because the gain control and the warm-up of an amplifier change the gain.
- For frequencies that were not in the survey, the program uses the figure of the cal, and the card gives their count. Do the survey with the template that you will run.

## Linearity check (Annex D) — testing below the level setting

IEC 61000-4-3 6.3.1 permits a test at a level that is not the level setting on one condition only. The amplifier must be shown to be linear over the range that the test uses. The saturation check of the calibration covers the 5.1 dB below E\_L. Below that, the readiness card refuses a test with a **replayed** generator level until one of these two conditions is true:

- the test **levels on forward power** (the default for a table with measured forward power, the solution of Annex D.4.2.4), or
- a **linearity record** that passed for this setup covers the output range of the band.

**Test → Linearity check (Annex D)…** makes that record for the selected template. It operates at the lowest, middle and highest frequency of each setup. It steps the generator in 1 dB steps, CW. The steps start at the lowest carrier of the template minus the modulation trough and go up to its modulation peak. It records the forward power. The maximum deviation of the gain is ±1 dB (D.4.2.3). The antenna radiates up to test power during the check. The check never goes above the peak of the test by more than one step. The limits of the amplifier apply during the full check. The record is bound to the setup as it was measured, and it is in the list below Tables. The program also keeps a failed record as evidence. A table with no saturation check (every EMC32 import) covers nothing below its level. Thus a replayed test at any level below it must have this record. And the program can only replay an EMC32 table with calculated forward power.

## Pre-test check — is the system working before you test?

IEC 61000-4-3 8.3 tells you to verify before the test that the test system operates correctly. One example is to measure the field at a point of the uniform field area. **Test → Pre-test check…** does that for the selected template. Put the field probe at a point of the area, with no EUT in position. At the first frequency of each band, CW at the test level, the program sets the generator exactly as the test will set it. The probe then reads the field.

A reading from 3 dB below to 6 dB above the target passes (the area has a range of 0 to +6 dB). A forward power that the test would accept also passes. The check is a short run with its own record in Results, with a mark that it is a pre-test check. The program saves its verdict beside the cal tables.

- **No check today** on a setup: an IEC 61000-4-3 test gets a readiness warning. Other tests get a note.
- **Today's latest check failed:** the program refuses tests on that setup until a check passes.
- **A passing check:** the readiness card and the record of the test give its name, with the time, the person who ran it and its readings.

The field probe must be bound to the setup for this check.

## Marking EUT events

Did you see something on the EUT? Type a note and press **Mark EUT event** (or **F8**). The program writes the note into the record with the frequency and position at that time. Marks are observations. They never change a verdict.

Did you see the EUT **fail**? **EUT failed** (or **Shift+F8**) gives the point in progress the verdict Fail at test level, as a FailPoint monitor would. No threshold search follows. The search uses the monitors to find recovery, and the monitors saw no failure. If you press it after the point got its verdict (during a search, or while a position prompt shows), the program records a note with the frequency. The record of that point does not change.

## Environmental conditions

Enter ambient °C and RH % in the toolbar. The program writes them into the session record.

## Stopping

- **Stop** (or **Ctrl+C**, anywhere but a text box) stops the run correctly (RF off, session saved).
- **RF KILL** is the software emergency stop. It is always in view and it always responds. The exit path of the run sends RF OFF (see [*RF KILL and the watchdog*](RF-KILL-and-the-watchdog) for timing and the hard stops).

## After a run

The program writes the session to `Results/<id>/` with the report, CSV, event log and (if a monitor found a failure) evidence clips. Double-click the session in the Explorer to open the report.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
