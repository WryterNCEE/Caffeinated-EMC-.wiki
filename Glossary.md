# Glossary

- **Band segment** — a frequency range in a template, bound to one hardware setup and cal table. One test can have several (across amp/antenna boundaries).
- **Cal table** — the generator level and the forward power, for each frequency, that make the target field. It is the input to playback.
- **Content hash** — a fingerprint of a hardware setup. A cal table is bound to the hash of the setup that made it. Thus a changed setup gets a flag.
- **Device pack** — the personality of an instrument (dialects, init commands, units) as shipped data. It is applied when you make a profile.
- **Dwell** — the time for which RF stays on at each frequency point.
- **EUT** — equipment under test.
- **Hardware setup** — a signal path with a name (the instruments, the channels, the corrections).
- **Meter-path correction** — the coupler dB (scalar + table) that changes a meter reading into real power.
- **Quirk** — a behaviour of a specific model, stored as data on a device profile.
- **Substitution method** — calibrate the field with a probe, then make the recorded power again during the test without a probe.
- **Transport** — how Caffeinated EMC connects to an instrument (`visa://`, `tcp://`, `virtual://`).
- **Watchdog** — the independent safety monitor. It trips on reflected power and on forward power that is more than the rating of the amplifier or far from the calibration. It also trips on a reading that is not a power. A template cannot disable it.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
