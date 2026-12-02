# What every run leaves behind

Each radiated run writes `Results/<session-id>/`. The folder contains:

- **report.html** — a summary that a person can read: metadata, verdicts, a chart, points, events, thresholds. Double-click a session in the Explorer to open it.
- **points.csv** — the measured data, with a fixed column contract (the Toolbox envelope uses it as its base).
- **events.log** — the timeline of the selected events.
- **session.json** — the full event-sourced record. It contains the software version and hash, the content hash of the hardware setup, and the manifest of instrument serials. It also contains the readiness warnings that the operator accepted at start (for 17025).
- **snapshot/** — the template, hardware setups, cal tables, device profiles (with limits), correction tables, gain references and uncertainty budgets, exactly as the run used them. Each is one JSON file. The snapshot also has the calibration method with which each cal table was made and, for a uniform-field table, its uniformity report. You can repeat the record without the live CaffeinatedData. When the program builds a run again after a crash, it also builds its snapshot.
- **manifest.sha256** — the SHA-256 of every file, written last. `caffeinated-selftest --verify <folder>` calculates the hashes of the folder again (with no folder: every record under Results). It gives the name of each file that was changed, is not found or was added later. This is evidence, not protection. Keep the hash of the manifest in the lab records.
- **notes.log** — notes added after the run (right-click the session in the Explorer → *Add note to record…*). The program appends each note with your name and the time, and never edits a note. Each note adds a new numbered report, **report-amendment-01.html**, 02 and so on, that tells what it amends. The report that was issued at close stays exactly as it was (17025 7.5.2: the program keeps the original file and the amended file). The Explorer opens the newest report. The audit log records each one.
- **clips/** — evidence video, if a video monitor found a failure.

## What was tested, and how the EUT did

- **Test details…** (on the toolbar of each window) contains the data that IEC 61000-4-3 clause 10 and ISO 11452-1 6.1 / 6.5 ask for in the report. These are the job or test plan and the EUT (name, model, serial). They are also the operating mode and supply, the performance criterion and the level that the requestor defined, and the chamber. Then there are the associated equipment, how the EUT was monitored, and its position in the field area and its grounding. Last are the special conditions (cabling, shielding) and all deviations. The program copies **Setup photos** into the record when the record closes, and shows them in the report. The details go into every record until you change them, because one EUT usually runs several templates. If no EUT has a name, the readiness card tells you, and the record tells that the EUT was not recorded.
- The **Deviations** section of the report gives your statement first. Then it gives the items that Caffeinated EMC can see: wider margins, a replayed level, a cal table used although it has saturation-check failures, a cal table recorded on a different setup, the relaxed uniformity window.
- **When a run ends**, with RF already off, Caffeinated EMC asks how the EUT did at each position. It asks before the record closes. You give the class on the scale of the test, if that class agrees with the criterion, and the reason. IEC 61000-4-3 and product-standard tests use a to d of clause 9. ISO 11452 tests use the five classes A to E of ISO 11452-1 Annex A. **Later** closes the record without this data. Add the data later as a note.
- The report shows each **position** with its band, polarisation, antenna and distance. The antenna is the antenna element of the setup. The distance is the **Antenna distance** of the setup.
- **Review record…** on the right-click menu of a session records that a person examined the data. It records the name in the Operator box, the date and an optional comment. As a note does, it adds a numbered report amendment and an audit line. Until then, the report shows *not yet reviewed*.
- Each instrument in Device List can have its **calibration due** date and certificate. A run that uses an instrument after its due date gets a readiness warning, and the record prints the date.

## On the scope of accreditation, or not

Every report has an **Accreditation** line. Put the scope of the lab in `CaffeinatedData\scope.json`. To do this, copy `scope\example.scope.json` from beside caffeinated.exe and fill it in from the certificate: the body, the certificate number, the expiry date, and each method with its frequency range and maximum level. Then the line tells that the test is **within the scope** (with the method, range and level), or that it is **NOT covered**, with the reason. The reasons are: a method that the scope does not name (ISO 11452-2 on a scope that lists ISO 11452-1), a frequency outside its range, a level above its maximum, or a scope after its expiry. The readiness card shows the same words before the run. Without the file, the line tells that the record makes no statement about accreditation. Caffeinated EMC never decides if a customer report can have an accreditation mark. That is the rule of the lab. The program records the facts that are necessary for the rule.

The operator on the record is the operator that is selected in the **station bar** (top right of each window). The list comes from File → Settings, and the program also accepts a name that you type. The program records the Windows account beside the operator. **Test → Verify records…** calculates the hashes of every session folder in Results again and compares them with the manifest and the audit log. *Verify record* on a session does one folder. To verify archived records, use `caffeinated-selftest --verify CaffeinatedData\Archive`.

## Changes to the lab's data

The program appends a line to `CaffeinatedData\audit.log` for every save or delete of a device profile, hardware setup, template (also "Mark reviewed"), cal table or gain reference. It also appends a line for every file that these operations write: an EMC32 import (of the app or of `caffeinated-import`), Help → Load the simulated bench, and a save of a calibration method or an uncertainty budget. It does the same for the uniformity report of a uniform field area, the regions of the Rehearse tab and the Records settings.

The line contains the time (UTC), the person (Windows user@machine), the operation, the item, the hash of the file before and after, and a note. The note of a template save tells if the margins of the template are tight or wider. The note of a cal-table save gives the number of points, the level and the probe. Caffeinated EMC only appends to this file. When you close a session (or add a note to a session), the program also logs the hash of its manifest. Thus a folder that was edited together with its manifest still shows when you verify it. Together with the manifest of each session, this is the traceability of amendments that 17025 7.5.2 asks for.

## Records are archived, never deleted

Right-click a session → **Archive session…** moves its folder, complete and unchanged, to `CaffeinatedData\Archive\<id>`. It logs the move with the hash of the record. The record goes out of the Results list. The program deletes nothing, and you can still verify the record (`caffeinated-selftest --verify CaffeinatedData\Archive`). If you move the folder back into Results, the record is in the list again. If a run ends in a crash, the program builds it again from its journal at the next start and logs it as `session.recovered`. The program never writes again a record that was already written.

## The anchor folder — the copy that is not on this PC

File → Settings → *Records* gives a folder outside the bench PC. This is a network share that the lab controls. The best configuration is append-only for the bench account. When a session closes or when you add a note, Caffeinated EMC appends the manifest hash of the record to `<session>.anchor` in that folder. Verification (in the app and with `caffeinated-selftest --verify`) compares the record with the anchor. It also compares the chain of hashes of the anchor with the chain of the audit log. To change a record or its audit history, a person would then also have to change the share, from a different account, in a different place. Verification also shows the anchored records that are not in Results and not in Archive. A share that is not available does not stop a run. The failure goes in the event log and the audit log, and verification reports it.

What the anchor does **not** do: it prevents nothing. It proves nothing about a run that was falsified before it closed. And it protects nothing if the bench account can write the share again. Make the share write-once or append-only for that account. The full statement is in `docs/records-and-auditability.md`.

## Which build made it

The first line of the report gives the build. A version such as `0.2.0-dev+hash` (a pre-release) or a version that ends in `.dirty` (uncommitted changes at build time) has an **unreleased build** banner. The readiness card tells you the same before you run. Such a build is satisfactory for bench work. But for an accredited record, a tagged release built from a clean tree is necessary (`build\publish.ps1 -Zip` from the tag; the SHA-256 of the zip goes in the equipment record).

## Crash safety

During a run, the program writes every event and point to a journal as it occurs. If Caffeinated EMC or the PC stops during a sweep, the next start builds the session again from that journal. At most, you lose the point that was in progress.

## Where the data folder is

The status bar shows it. Caffeinated EMC looks in this sequence:

1. The folder in the `CAFFEINATED_DATA` environment variable, used as it is given. If Caffeinated EMC cannot write there, it tells you and stops. It never selects a different folder without a message.
2. `CaffeinatedData` beside `caffeinated.exe`, when this Windows account can write to it.
3. `%LOCALAPPDATA%\CaffeinatedEMC\CaffeinatedData`, when the account cannot write there: an installation under Program Files, a read-only share. The status bar shows **(fallback)** and its tooltip gives the reason. Caffeinated EMC tells you one time. It is possible that the folder beside `caffeinated.exe` contains the data of a lab and the program cannot write to it. Then the program tells you at every start and `caffeinated-selftest` fails: the program does not show those records and adds nothing new to them.

The per-user folder belongs to one Windows account. For a lab, set `CAFFEINATED_DATA` to a folder that every account and every version shares.

## One Caffeinated EMC per data folder

Only one Caffeinated EMC, or one `caffeinated-import`, can write to a data folder at one time. A second window on the same folder tells you who has the folder open, and then closes. Two programs would overwrite the saves of each other. And the second program would build the run in progress of the first program again as a crashed run. The lock is `CaffeinatedData\caffeinated.lock`, which the program keeps open while Caffeinated EMC runs. Windows releases it when Caffeinated EMC stops, also in a crash. Thus a file that stays there never prevents your access. `caffeinated-selftest` only reads and can run beside Caffeinated EMC. But then it connects to no instrument (the bus has one owner), and it tells you so. An update that starts the new version waits until the old window closes.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
