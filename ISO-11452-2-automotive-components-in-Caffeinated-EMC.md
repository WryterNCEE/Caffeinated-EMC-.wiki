# ISO 11452-2 — one reference point, and the calibrated level is the peak

ISO 11452-2 (absorber-lined shielded enclosure) uses the same substitution method as 61000-4-3, with three differences. Caffeinated EMC has a setting for each difference.

## 1. Calibrate at one reference point, at the test level

Select the **ISO 11452-2 reference point** method in the Calibrate tab. It is a single probe position. The phase centre is 150 ± 10 mm above the ground plane and 100 ± 10 mm in from its front edge. Up to 1 GHz, it is in line with the centre of the 1 500 mm harness run. Above 1 GHz, it is in line with the DUT. The antenna is 1 000 ± 10 mm away, and the phase centre of the antenna is 100 ± 10 mm high. Calibrate **CW without the DUT or harness**, at the test level (the factor of the method is 1). Calibrate in each polarisation that the test plan gives. Caffeinated EMC records the forward power for each frequency. The picture on the tab shows the one point. There is no uniformity rule and no linearity step.

## 2. The test level is the modulated peak

ISO 11452-1 defines the severity level as the **peak** of the modulated signal (Annex C, "constant peak test level"). Thus the AM of the template is **peak-conserving**. At every point, Caffeinated EMC verifies forward power CW at the calibrated level. Then it decreases the carrier 5,1 dB and switches 80 % 1 kHz AM on for the dwell. There is no 1,8 factor and no AM headroom.

## 3. Pulse modulation, when the test plan asks for it

ISO 11452-1 lets the test plan set the modulation (§5.4: CW, 80 % AM, and pulse). The pulse is 577 µs / 4 600 µs in the 2015 edition. In the 2025 edition, it is a pattern almost the same as radar (3 µs / 3 333 µs) and a 500 µs / 1 000 µs pattern. Plans that use ISO 11452-2 as their base frequently run pulse above 800 MHz. If your plan does, give that band segment its own signal with the Modulation box on its card. The generator must have a pulse modulator (an SML03: option SML-B3; an SMR: option SMR-B14 for the internal source). Set the quirk `pulseModulator=true` on the profile of the generator after `PULM:STAT?` answers on the unit. If you do not, the readiness card refuses the band. It does not run the band CW.

## Doing it

**Test Templates → ＋ New from a standard ▾ → ISO 11452-2** makes a template with four bands: 80–400 MHz vertical only, 400–800 MHz, 800–1 000 MHz and 1–2 GHz. The bands are divided where the horizontal polarisation starts and where pulse plans change the signal. All the bands are AM 80 % 1 kHz peak-conserving, with 1 % steps and a 2 s dwell. The positions `DUT / V` and `DUT / H` are already in the list. Enter the level of the test plan (for each band if it changes) and the dwell. Bind each segment to the hardware setup of the band and to a cal table made with the reference-point method. Put an H cal table on every segment that runs horizontal. The readiness card gives the name of each item that is not there. The session and the report record the signal that each band ran with.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
