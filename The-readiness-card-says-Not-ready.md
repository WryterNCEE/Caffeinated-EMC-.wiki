# Reading a 'Not ready' card

The card shows every problem in a list. These are the usual problems and their solutions:

- **Template is review-required** — clear the review flag in Test Templates (after you bind its segments).
- **Segment: hardware setup / cal table not found** — bind the segment to a setup and a cal that exist, in Test Templates.
- **Setup: no generator/power meter bound** — bind the roles in Hardware Setups.
- **Correction table '…' is not loaded / doesn't cover the range** — the setup gives the name of a meter-path correction that is not imported, or that does not cover the segment. Import the correction or correct the setup.
- **Cal table doesn't cover … MHz** — the swept range goes farther than the calibration. Make the segment narrower or calibrate again. Caffeinated EMC never extrapolates a cal.
- **Modulated peak exceeds amplifier / path rating** — the target power at the 80 % AM peak is more than the amp or a coupler/cable can accept. Decrease the level or examine the ratings.

Warnings (⚠) do not prevent a run, but read each one. Examples are a cal that is older than a year and has a method that sets no validity, a setup-hash mismatch, or a safety limit that is absent. A cal after the validity of its method is not a warning: the program refuses it.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
