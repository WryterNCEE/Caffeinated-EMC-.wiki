# The safety layer

## RF KILL

RF KILL is always in view in the toolbar (and the Test menu). It is also in the RF row of the station bar while RF can be on.

One press of RF KILL does two things. First, it sends **RF OFF** directly to the generator, before the run does. It waits only until the command that is already on the bus is complete (at most one query timeout and a second, 3 s by default). It never waits for a dwell or a retry. Second, it stops the run. The exit path of the run then reads the RF state back and parks the level. After that press, the generator connection refuses to switch RF on again. Thus a run that did not see the stop cannot set RF on for its next point. The Event Log shows `rf.kill.sent`.

> RF KILL is the *software* stop, and software can fail: the PC can stop responding, a driver can lock, Windows can restart. **What protects people is a hardware interlock** that removes RF when the chamber door opens, whatever Caffeinated EMC does. The RF key of the generator, the standby of the amplifier and the chamber interlock are the hard stops. Use them each time that Caffeinated EMC tells you that it could not confirm RF OFF.

## The watchdog

The watchdog is an independent monitor. The runner gives it every reading. It **cannot be disabled by a template**. Its limits come from the amplifier bound into the hardware setup (see [*Hardware Setups*](Hardware-Setups)). Five conditions trip it. Each condition sets RF off **at the moment of the trip**, on the thread that read the value. This occurs before the program writes the trip to the record and before it reads the error queue. The trip latches:

- **Reflected power** above the limit of the amplifier (with a warning band below it).
- **Forward power above the amplifier's rating.** The drive ceiling of the generator cannot see a manual gain control that is set higher than it was on the day of the cal. The forward reading can.
- **Forward power more than 3 dB above what the cal expects** at that point. The field is too high by the same quantity, whatever the ratings permit. The usual causes are these. The amplifier gain is not where it was during calibration. Or the incorrect amplifier or path is connected. Or the cal point was recorded with the amplifier in compression, and the program now plays it back lower.

- **Forward power more than 6 dB below what the cal expects.** There is no danger, and that is the problem. The EUT does not get the field, and a sweep that continues would record EUT ok with no field. First examine the signal path. Hardware Setups shows the path that the switch unit is set to. A rack that stayed on the other band measures exactly as this. Then examine the amplifier (Operate, fault lamp, gain). Then examine the cables and the forward coupler port.
- **A reading that is not a power** (not a number, or a watt or more below zero): the program cannot apply the limits, thus RF goes off. The usual cause is that the unit of the meter does not agree with its device profile. Before every run, with RF off, Caffeinated EMC also compares the unit with the noise floor.

The +3 and -6 dB figures are the **safety margins** of the template: tight by default, adjustable per template inside fixed bounds, never moved by the software (see [*Test Templates*](Test-Templates)). A power that is a small quantity low is only a drift: the point gets the mark Degraded and the run continues.

There is **no automatic resume** after a trip. A person finds the cause before anything continues.

## RF off, always — and the level parked

The program sets RF off at every position/segment boundary where a person touches the equipment. It also sets RF off on every exit path of a run, survey or calibration: normal completion, cancellation, watchdog trip, bus fault, and any error that was not planned (outcome **error**, with the exception and the frequency in the log). Then Caffeinated EMC **reads the RF state back** from the generator (`OUTP?`). If the generator still reports on, the program sends RF OFF one more time and reads again. The log tells you the result: `rf.off.verified`, `rf.off.unverified` (a generator that cannot report its state) or `rf.state.unknown`. `rf.state.unknown` means that the generator did not answer, or still reports on. Then the program sends nothing more: use the front panel.

When RF off is confirmed, or sent to a generator that cannot report it, the program **parks the level at -60 dBm** (`rf.parked` in the log). RF off only would keep the last planned level on the front panel, and a hand on the RF key would then radiate that level.

The switch unit moves relays only with that proof: RF off, sent and read back, at that moment. And if the operator answers Stop run on a prompt ("rotate the antenna"), the run stops there, before RF.

## The generator's signal, checked before RF

A different program (EMC32, a front-panel user, a process that was stopped) can leave the generator with pulse modulation on or on external AM. Before it sets RF on, Caffeinated EMC sets the AM source to internal. It switches pulse modulation off on each generator that has a pulse modulator. It reads the two states back (`AM:STAT?`, `PULM:STAT?`). A state that it did not ask for stops the run before RF. A calibration always starts from CW.

**RF KILL is always live.** During a run, it cancels the run. With no run in progress, it goes to every generator that the bands of the selected template use (every generator in the Device List when no template is selected). It sends RF OFF, reads it back and parks the level. For each generator, the status line shows only what was confirmed: "RF off, level parked", "level NOT parked", or "RF state NOT confirmed". For the last one, use the front panel. RF KILL refuses only while EMC32 runs (never two controllers on one bus). Then use the front panel.

If Caffeinated EMC fails on a background thread, it sends RF OFF before it closes and writes `caffeinated-crash.log`. If you close Caffeinated EMC during a run or calibration, the program asks first. Then it stops the run (RF OFF), and it closes only after the run is complete.

## Bus faults

If an instrument stops its answers, Caffeinated EMC does not stop responding and does not make a guess. It sends a **device clear** (this discards a late reply that is out of sequence) and tries again **once**. If that is successful, the run continues and the event log records `bus.recovered`. If it is not, the run stops with outcome **bus-fault**. The program saves every point that was measured until then. It does not record the point in progress. It sends RF OFF, and a dialog tells you what occurred.

If the generator is the instrument that stopped its answers, Caffeinated EMC cannot confirm RF OFF. The dialog tells you this and tells you to switch RF off at the front panel. Do exactly that.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
