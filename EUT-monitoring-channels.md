# Watching the EUT

A monitor channel samples the EUT one time for each dwell and gives a verdict. The types are:

- **Ping** — the EUT answers ICMP until it stops: no reply in time is Fail. If a ping cannot be sent (a network or adapter problem), the channel reports Inconclusive, not Fail. A fault of the monitor is not proof of an EUT failure.
- **TCP** — a service port accepts connections until it stops.
- **Serial** — passive monitor (error-pattern regex, heartbeat pattern, silence timeout) or active poll (send a command, expect a reply).
- **Video** — webcam ROIs from the Rehearse tab. A camera fault is Inconclusive, never Fail.

## Policy

- **LogOnly** — the program records the verdict, but the verdict never changes the pass/fail of the point.
- **FailPoint** — an EUT failure fails that point.

The program logs a change of verdict one time (not for each point). Thus "EUT dropped off at 213 MHz, back at 220" is two lines, not a hundred. With **FailPoint**, each point that the EUT fails also has its own line (`point.fail`), because that line changed the verdict of the point.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
