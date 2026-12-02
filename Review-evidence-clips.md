# Review — play back evidence clips

The Review tab shows every record (radiated and emissions) in a list, newest first. Each record is one line: a glyph for the kind, the EUT or the template, the date, and a dot for the verdict. Green is completed or PASS. Red is a failed EUT, a failed emission or a fault. Amber is a run that ended early or that could not give a verdict. Faint is no verdict. The verdict word, the operator and the folder name of the record are in the tooltip of the row and in the detail pane. **Open report** (or a double-click) opens the report. **⋯** (or a right-click on the row) gives Report…, Open folder, Verify, Add note… and Archive….

![The Review tab: every record in one list](images/radiated-review.png)

When a monitored run records video evidence, the program puts the clips in the session folder. A record with clips shows them in a list below. The Playback pane plays them with a timeline in which you can move to any frame (play/pause, frame slider). For a record without clips, the pane tells you that there are none.

Use it to see exactly what the EUT did at the moment when a monitor found a failure. Clips are usual MJPG .avi files in `Results/<session>/clips/`. They also open in any player.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
