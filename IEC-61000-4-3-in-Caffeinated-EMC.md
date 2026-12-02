# IEC 61000-4-3 — the uniform field area, replayed with the carrier held

1. **Calibrate** with the *IEC 61000-4-3 uniform field area, 16 points* method (or the five-point minimum area). Calibrate at **1,8 × the test level** (18 V/m for a 10 V/m test). The combiner applies the 75 % / 6 dB rule (every point, for the five-point area) with the +10 dB allowance up to 1 GHz. The program records the linearity check (−5,1 dB step, 3,1–7,1 dB window) at every frequency.
2. **Template**: use standard *IEC 61000-4-3*, modulation **AM 80 % 1 kHz, carrier held** and 1 % steps. Use the dwell that your product standard gives. Use one position for each face and polarisation (`Front / V`, `Front / H`, …). Bind each segment to the setup and the area table of the band.
3. **Run**: the plan compares the +5,1 dB modulation peak with the amplifier rating and with the measured headroom of the cal. Every point verifies forward power CW, then modulates for the dwell.

Some product standards use 61000-4-3 as their base (IEC 60601-1-2 Tables 4 and 9, CISPR 35, IEC 60945, IEC 61000-6-1). They change the levels, spot frequencies and signals. **＋ New from a standard** on the Test Templates tab makes each one with its own bands, levels and modulation, and with the clause that they came from.

If the Standard of a template gives IEC 61000-4-3, the rules of that standard for dwell (at least 0.5 s, 8.3) and step (at most 1 %, 8.4) apply to the template. The template gets a warning when it tests one polarisation only (8.3).

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
