# Frequently asked

**Can I cause damage if I press Run?** The validator refuses unsafe plans before any RF. The watchdog trips on faults. RF KILL is always available. Set the safety limits. Then these protections do their function.

**Where is my session?** It is in `Results/<session-id>/` in your data folder (File → Open data folder). Double-click the session in the Explorer to open its report.

**I imported EMC32 and there are hundreds of templates.** Use the Explorer filter box to find a template by name. Imported templates are review-required until you bind and clear them.

**I imported the same EMC32 folder again. Did it undo my edits?** No. An import never overwrites a file that is already in Caffeinated EMC. A template that you bound, a cal table that you corrected or a setup that you edited stays exactly as it is. The import log gives the name of each file that it kept. The one exception is the named paths of a switch unit: the import gets them again from the Device List of EMC32. It does not change the other parts of that device profile. To get a new copy of an item, rename or remove the item that exists and import again. The import also refuses a cal table with no measured row and tells you in the log. It counts the rows that it did not import.

**Is the field probe necessary for a playback test?** No. Playback uses a stored cal table. A probe is necessary to *create* or *verify* a calibration, and for closed-loop leveling.

**What is the difference between the event log and the diagnostic trace?** The event log (one for each session) contains selected events: prompts, verdicts, watchdog events. The diagnostic trace (one for each start of the program) is the full raw data: every command and reply on the bus, with timing.

**Can the changes of two persons conflict?** The data is one file for each object, with atomic writes. For an experiment, duplicate a template/setup/device (Explorer right-click). Do not edit a shared one.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
