# How a radiated test actually works

61000-4-3 uses the **substitution method**:

1. **Calibrate** (empty chamber): at each frequency, level the field to the target with a field probe. Record the forward power that was necessary. This is the **cal table**.
2. **Test** (EUT in position): play back that forward power for each frequency. A probe is not necessary, because the calibration found the power that gives the target field.

Caffeinated EMC does the two steps. Playback compares forward power with the expected value of the cal and flags drift. The program does not measure the field during the test. For this reason, the calibration must be reliable and current.

## Test level vs the level the cal was performed at

A cal table records the level at which it was done (for example 10 V/m). A template asks for a test level. When they are different, Caffeinated EMC **scales**. A 3 V/m test with a 10 V/m cal runs every generator level 10.46 dB lower, and the expected forward power is 9 % of the recorded forward power. The readiness card tells you.

- **Down is allowed** over the range in which the amplifier is shown to be linear. That is the substitution method. For this reason, the standard tells you to calibrate at or above the test level. The saturation check covers its own step below the cal level. Below that, with the level replayed, the plan asks for a linearity record (see [*Test Run*](Test-Run)).
- **Up is refused.** A cal done at 10 V/m does not tell you if the amplifier is still linear at 18.
- **Unknown cal level** (a table that does not record a level): levels play back exactly as recorded. The card gives a warning, because the target of the template then has no effect on the drive. The program refuses AM with the carrier held (the default signal) on such a table: for IEC 61000-4-3 6.3.1, the level at which the table was set is necessary.

## At each point: verify CW, then modulate

The field is calibrated **CW**, but the test runs modulated: 80 % AM, or pulsed in the upper bands of an ISO 11452-2 test. A power meter reads an AM carrier high (+1.2 dB on an averaging sensor, more on a peak-responding diode). It reads a pulsed carrier low (12,5 % duty is −9 dB). Thus you cannot compare a reading with modulation on with the cal. For this reason, at every point Caffeinated EMC does these steps:

1. It switches modulation **off**, sets the frequency and level, and sets RF on.
2. It reads forward power and compares it with the expected value of the cal. **This** is the recorded measurement and the base of the verdict of the point.
3. With a **peak-conserving** signal (ISO 11452-1), it decreases the carrier by 20·log(1+m) (5,1 dB at 80 %). Thus the modulated peak is equal to the calibrated level.
4. It switches modulation **on** and dwells. Readings during the dwell go only to the limits.

> With the carrier held (IEC 61000-4-3), the modulation peak is \~+5.1 dB above the carrier. Before the run, Caffeinated EMC compares that peak with the rating of the amplifier. Thus clipping does not distort the field. Peak-conserving AM and pulse do not use such headroom: their peak is the carrier.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
