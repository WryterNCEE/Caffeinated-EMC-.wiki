# Before you test

## caffeinated-selftest

This is a read-only confidence check that is shipped adjacent to `caffeinated.exe`. Run it before a session. It parses your data and makes sure that every setup binds. It makes a plan from each cleared template without a run. It queries each instrument (identity, and it empties old errors from the error queue). Exit code 0 = all good. It never sets RF on. While Caffeinated EMC has the data folder open, or while EMC32 runs, it connects to no instrument and gives the reason. `--offline` does the same intentionally (for a copy of the data of a lab that you examine in a different place).

## Scan for instruments (Devices menu)

This is a read-only bus discovery. It finds the VISA resources and identifies each one (it tries `*IDN?`, then the legacy `ID?`/`OI` for pre-488.2 units). It compares them with your profiles. Then you can make profiles with a **device pack** applied. It refuses to scan a live bus while EMC32 runs. **Probe deeper** tries selected read-only dialect queries to suggest a class.

Device packs supply the personality of an instrument (dialects, init commands, units) as shipped data. This is the same knowledge that EMC32 keeps in its driver files. Safety limits are never in a pack. You always set them.

## Records: verify and validate

- `caffeinated-selftest --verify <folder>` calculates the hashes of one session folder again and compares them with its `manifest.sha256`. With no folder, it does every record under `CaffeinatedData\Results`. It gives the name of each file that was changed, is not found or was added later. Exit code 0 = every record with a manifest verified.
- `caffeinated-selftest --validate` runs the **validation record**. This is a fixed set of checks with expected values that a person can calculate manually. The checks are the RF arithmetic, the calibration and playback of the virtual bench, the ISO 11452-1 constant-peak sequence, the watchdog trips and the refusals. They are also an IEC 61000-4-3 uniformity example, the shipped presets and the session manifest. It writes `CaffeinatedData\Validation\validation-<version>-<stamp>.txt`. Run it for every release and file the output with the SHA-256 of the release. That is the software validation evidence that ISO/IEC 17025 7.11.2 asks for. It also tells you if the build is a release (tagged, clean tree).

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
