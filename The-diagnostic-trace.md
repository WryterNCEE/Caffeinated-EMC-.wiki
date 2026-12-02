# The bench flight recorder

Together with the event log of selected events, every start of the program writes a **raw trace** to `CaffeinatedData\diagnostics\session-<timestamp>.txt`. The trace contains every SCPI command and reply with timing, and every transport open/close. It also contains all run/cal/scan/watchdog events on one timeline.

Open it from **File → Open diagnostic trace**.

Sometimes an instrument does something that you did not expect: it refuses a command or gives an unusual value. Then this file shows exactly what was sent and received, and how long it took. Get this file first (and send it back) when you find the cause of a bench problem. The program writes it to disk line by line, thus it is complete after a crash.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
