# Calibrate — make your own cal table

Calibration is the most important part of 61000-4-3. Caffeinated EMC levels the field at each frequency and records the drive and the power that were necessary. A later test can then play the levels back.

![The Calibrate tab](images/radiated-calibrate.png)

## Running a calibration

Before RF, **Run Cal asks with a picture**. The picture shows the grid as the operator sees it, with a ring around the position that you do now. It also shows the setup, the frequencies, the level and the table name. OK sets RF on at the first frequency. Cancel runs nothing. An incorrect probe position makes a calibration and every run made from it unserviceable. Thus this is the one item that a calibration confirms with a drawing.

1. Select a hardware setup that has a **field probe bound**. Calibration is a closed loop, and a probe is necessary.
2. Select the **frequencies**: log steps (a range and a %), linear steps (a range and a step in MHz), or a **spot list**. A template band can list spot frequencies (IEC 60601-1-2 Table 9, the 1.8–5 GHz spots of CISPR 35). Such a band plays back only frequencies at which the table has a point. Thus calibrate exactly those frequencies. Select the template below the list. **Use its frequencies** then fills in every frequency of its bands bound to this setup.
3. Set the target field (V/m) and a name. Then press Run Cal.

At each frequency, Caffeinated EMC adjusts the generator until the probe reads the target field. Then it records the generator level and the forward power. The IEC 61000-4-3 methods have a saturation check. The ISO 11452-2, ISO 11451-2 and DO-160 presets do not. When the method has one, the program then does the **saturation check** of IEC 61000-4-3 6.3.2 step 5. It steps the drive **down** 5.1 dB and records how much the forward power decreased. Between 3.1 and 7.1 dB, the amplifier is sufficiently linear. Outside that window, the standard says that the system is not suitable for tests at that frequency. The check never makes more power than the level setting made. For an 80 % AM test with the carrier held, calibrate at **1.8 × the test level** (18 V/m for a 10 V/m test). The check then proves that the amplifier is linear from the carrier of the test up to its modulation peak.

If the check failed at one or more frequencies, the program saves the calibration only with a **reason**. You give the reason when the calibration ends. The program records the reason in the table with your name and the time, and quotes it in every run that uses the table. Without a reason, the program saves nothing. The program refuses a template on such a table at those frequencies.

## Uniform field area (IEC 61000-4-3)

Select a **method** in the METHOD box:

- A single point (one table, as before).
- Your own grid: rows × columns at a spacing, in the boxes below the METHOD box. The boxes start at the defaults of File → Settings. The program combines the grid by the IEC 61000-4-3 rule. It labels the grid an IEC 61000-4-3 area only on a 0.5 m grid of at least 2 × 3 points. If not, the label is a **lab rule**. The label goes with the table into every report.
- One of the procedures of the standards that are shipped with Caffeinated EMC. These are the IEC 61000-4-3 16-point area and its five-point minimum area, the single reference point of ISO 11452-2, the four probes on a line of ISO 11451-2, and the probe at the EUT position of RTCA DO-160 §20.5.

A method is a small JSON file (`calmethods\` beside caffeinated.exe). It contains the probe positions in centimetres and the uniformity rule. The uniformity rule gives the number of positions that must be in a given window, and the +10 dB allowance and its share of frequencies. It also tells if the weakest kept point, the mean of the probes or the one point sets the power. The file also contains the level factor (1,8 for 80 % AM, 1 for peak-conserving or unmodulated) and the amplifier check (the 5,1 dB step and the 3,1–7,1 dB window). And it contains the time for which the result stays valid. The table records that time. After its date, the readiness card refuses the table until you calibrate the area again.

To make a preset into a method of the lab, select it and press **Copy preset to CaffeinatedData**. The copy replaces the preset in the box, its name ends in "— lab copy", and the report gives its name. **Open folder** opens `CaffeinatedData\CalMethods`, where you can edit the copy. **Reload** reads the files again. If the program cannot read a method file, or if the file does not obey the rules, the program gives its name below the box and in the Event Log. Run Cal refuses such a method until you correct its file.

With an area method, the cal table name becomes the name of the AREA. The program draws the positions as the lab draws them. The antenna is at the upper left, with an arrowhead that shows its direction. There are sight lines to the corners of the plane. There is one marker for each position, with the number that the method gives it. A custom grid uses the **numbering** setting (by default, P01 is at the top right and the numbers go to the left). A shipped method uses its own numbering (the 16-point preset puts P01 at the bottom left). Hold the pointer on a marker to see its row, column and distances.

**Click the position the probe is at**, then press **Run Cal**. The program calibrates that position. The position becomes green with a tick, and the selection moves to the next position that is not done. You can do the positions in any sequence, and you can do a position again. Run Cal on a green cell asks first. **Discard selected** removes one position and keeps its file in `CaffeinatedData\Tables\Deleted`.

When all N positions exist, **Combine &amp; save** makes the table of the area. It uses the rule of the standard as EMC32 applies it (the result was compared with the March 2026 chamber calibration of the lab). At each frequency, the program puts the positions in sequence by the forward power that is necessary for the target. It finds the weakest position that still keeps at least 75 % of the positions within 0..+6 dB (in a five-point minimum area, all the positions). The program brings that position to the target. The drive and the forward power of that position become the values of the table. If no such set exists at a frequency, the report **flags the frequency as non-uniform** and the table uses the weakest position. Thus the table is complete, and the report tells you where the area is weak.

Beside the table, Caffeinated EMC writes `<area>.uniformity.csv` / `.json`. For each frequency, these files contain the selected position, the number of positions that were inside, and the field of every position in dB re target. The position tables stay in the store (`<area> · P07`). Thus you can combine the area again or do a position again.

**Constant field or constant power.** The level setting of a method tells how the program calibrates the positions (IEC 61000-4-3 6.3.2 and 6.3.3; the standard treats them as equivalent).

- **Constant field** levels the probe to the target at every position and records the power that was necessary.
- **Constant power** levels the first position that you calibrate to the target. Then every other position gets that same forward power at each frequency, levelled on the power meter. The program measures and records the field that this power makes there. The combination is the same for the two procedures: the program scales the power of each position by the field that it made. Every position of a constant-power area must have the same frequencies as the first position.

**Step size.** The largest step of a method (1 % of the preceding frequency for IEC 61000-4-3 8.4) is a limit for the log or linear sweep of the calibration. The program refuses a larger step before RF. The program examines a linear step at its lowest frequency, where the step is largest. A spot list is not a sweep: the program calibrates exactly the spots that a spot-list test plays.

## What it refuses to do

- No field probe bound → it does not run (there is nothing to level against).
- The generator has no Max drive dBm → it does not set RF on without a ceiling.
- A point that it cannot get to becomes a logged **issue**, never an invented number.

## How it protects the amplifier

Calibration is the one mode where the software increases power by its own decision. Thus there is a protection at every step:

- The program first sets modulation **off**: a calibration is CW, whatever the state of the generator was.
- The program sets the level **before** it sets RF on. Thus it never radiates a level that stayed from a different program or from the front panel.
- After every level change, the **watchdog reads forward and reflected power**. The loop monitors the field. The watchdog monitors the power. A probe can read low (incorrect position, incorrect axis, empty battery). Without the watchdog, the loop would then increase the drive without a limit. A trip stops the calibration, sets RF off, and keeps the points that were measured.
- The saturation check steps the drive down, never up. The level setting is the highest power that a calibration makes.

The saved table records the level at which the calibration was done. The table is hash-bound to the setup that made it. A template can use it immediately. RF is off on every exit path.

> Do you have no field probe that operates? You can import a cal table from EMC32 (File → Import EMC32 folder) and run playback. But you cannot make or verify a table until a probe operates.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
