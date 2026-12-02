# Hardware Setups — the signal path

A **hardware setup** is a signal path with a name. It tells the program which generator, power meter and field probe have each role. It also tells the program which meter channel is forward and which is reflected. And it contains the corrections that change a meter reading into real power.

![The Hardware Setups tab](images/radiated-hardware-setups.png)

![The signal-path picture of a hardware setup](images/signal-path.png)

## The picture

The top of the pane draws the setup as the Hardware Setup dialog of EMC32 does. It shows the generator, switch, amplifier, switch and antenna. It shows the forward and reflected taps down to the power meter, and the field probe across the chamber. It also shows the switch unit with the exact bytes that the program will send to it. The program draws the picture again as you edit, for saved and unsaved changes.

- A box is **physical**, **virtual**, **passive** (the antenna: a name, not a device), **not bound**, **not used** (for example, no reflected sensor) or a **problem**. The state is also a word on the box. The program writes every problem in full below the picture.
- Each box shows the data that is important for safety: the drive ceiling of the generator, the forward limit of the amplifier, the unit that the forward channel reads, the correction.
- The switch-unit strip shows the bytes that the program sends at run start, with RF off. **No bytes are shown beside a refusal**. The program refuses if a path is not defined, or if two paths set one relay to different positions. It also refuses if a physical panel would have to move a relay that no person verified. Then the strip becomes red and gives the reason.
- If you imported one rack as a setup for each band, there is a button for each band above the picture.

## Click the picture to change it

You can click every box and every switch symbol. The pointer becomes a hand and the part gets an outline. A click opens the selections for that part:

- **Generator, amplifier, field probe, power meter, switch unit** — the profiles of that class, with a tick on the bound profile. Where it is a valid answer, the list has "no amplifier" / "no probe" / "not routed". **Add a … in Device List…** makes a new profile of that class and takes you to it.
- **Forward / reflected meter box** — the meter, and the **channel** (1–4, or "not measured" on the reflected side).
- **Antenna** — a name for the report. Caffeinated EMC controls nothing there.
- **A switch symbol on a link** (or a link without a symbol on a routed rack) — the named paths of the unit, with a tick on the path of that link. The list also has **No switch on this link** and **Define a new path…**.

When you select an item, the program edits the same fields that the form below edits. The picture and the form change immediately. **Save setup** keeps the change, as it did before. A path that you put on a link manually stays on that link, whatever its name is. If no person put a path on a link, the program uses the SOURCE-DESTINATION name convention of EMC32 to show it. If the rules cannot find a link for a path, the path is in the list below the switch unit. The program never removes it. The route that a run sends never depends on the position of a path in the picture.

## The path editor — how the channels of the switch box are assigned

**Edit its paths and relays…** (on the switch-unit box, or from any link) opens the profile of the unit. A **path** is a set of relay positions with a name. EMC32 calls it a PathCmd. Select a path. Each relay of the map then has a position: **NC** or **1** (rest, bit clear), **NO** or **2** (set), or **—** (this path does not change the relay). The line below the table shows the EMC32 form (`K1_NC K2_NO`). It also shows the bytes that the program would send to the panel from its init state. If Caffeinated EMC would refuse, the line gives the reason: the program cannot find the relay in the map, or no person verified the relay on a physical unit. The **Relay map** tab shows which register bit each relay is. The device pack fills in the map from a capture of the vendor software. **Verified** means that a capture showed that the relay moved. If you remove the tick, a physical unit refuses each path that moves the relay. **Save to profile** writes the map to the device. The link that you came from gets the path that you selected.

## Signal path — the switch unit routes the rack, not the last software

A rack with a switch unit stays on the path that the last software set. A full EMC32 80 MHz - 3 GHz run ends on the 1 - 3 GHz path. Thus the next low-band run sets RF on into an amplifier that has no input, and the band measures no signal. (This lab lost a morning because of that.)

Bind the **switch unit**. Make a list of the **paths** that this band uses, one on each line, in the sequence in which the program sets them. Use the names of EMC32, for example SMLnew-150W1000M3. An EMC32 import fills in the paths from the Device List. Then Caffeinated EMC sets the route before the first point and at every band change. It always does this with RF **proven** off first: it asks the generator, it does not assume. It logs every byte. The relay map comes from the device pack of the switch unit. If the picture tells you that there is no relay map, apply the device pack in Device List.

Keep the switch unit empty only for a rack that you connect manually with cables.

## Binding roles

Select the generator, the power meter and (for calibration) the field probe from your device profiles. Set the forward and reflected channel numbers. The status line tells you when the setup is fully bound and ready.

## Uncertainty budget — the figures behind ± dB on the record

Beside the field probe, bind the **uncertainty budget** for this signal path. A budget is a JSON file. It is a list of the contributions to the uncertainty of the test level: probe calibration, isotropy and linearity, power-sensor calibration and linearity, coupler, mismatch, the forward power that the run holds, and repeatability. Each contribution has its figure in dB, its source and its distribution. Caffeinated EMC combines them by root-sum-square and expands the result with k = 2. Every report prints the table and the result.

`uncertainty\radiated-field-example.uncertainty.json` beside the app is the template. Select it in the box and press **Copy example to CaffeinatedData**. The copy keeps its id, thus this setup continues to use it. The name of the copy ends in "— lab copy". Put the figures from your certificates in the copy (**Open budgets folder**). Then press **Reload**. Until then, the copy contains the figures of the example. If the program cannot read a budget file, or if the file does not obey the rules, the program gives its name below the box and in the Event Log. The plan gives a warning before a run, and the report gives no uncertainty from that file. The program fills the "forward power held" line from the margin of the template at run time. A physical setup without a budget gets a readiness warning. The report then gives only the inputs that the software controls.

The example has the two stages of IEC 61000-4-3 Annex J. Some lines have the mark `"Stage": "LevelSetting"`: the field probe, the power meter, the amplifier and the levelling window at calibration. The program combines these lines into **U\_CAL**. The test stage then uses CAL as one line. The other lines of the test stage are the antenna and absorber placement, the amplifier, the forward power held and the generator. A line can count only when the test levels on forward power (`"AppliesWhen": "LevelledOnForwardPower"`, the line of the power meter). Or a line can count only when the run replays the level (`"LevelReplayed"`, the drift after the calibration). Caffeinated EMC selects the lines that agree with how the run set its level. The report prints the two stages and gives the names of the lines that did not count. A budget without level-setting lines is one stage, as it was before.

## Bind the amplifier — this is where the limits come from

Select the **Amplifier** profile that is physically in this path. Its **Max forward** and **Max reflected** limits become the limits of the watchdog for every run and calibration on this setup. The plan compares the modulated peak with the rating of the amplifier. The line below the box shows the limits that apply.

Limits belong to the amplifier *in the path*. A template can go from the 150 W amp to the 30 W amp. Such a template loads the numbers of each amp when it goes into that band. With no amplifier bound, there is no forward limit. The reflected trip then uses a 25 W default, and the readiness card gives a warning about it. An EMC32 import brings in only the name of the amplifier. Bind the amplifier here.

## Harmonics — the lab's check, recorded

Below the amplifier, **Harmonics verified** records the check that the lab did of the harmonics of this path. It records the date, passed or failed, the result, the method of measurement and the location of the evidence. ISO 11452-1 5.4 limits the harmonics to −12 dBc up to the 5th harmonic (−6 dBc above 1 GHz), verified at calibration. IEC 61000-4-3 Annex D.3 is informative. It asks for 6 dB below the fundamental. Caffeinated EMC has no receiver to measure harmonics. Thus it records the check and shows it. An ISO test on a path with no recorded check gets a readiness warning. An IEC test gets a note. A failed check is a warning for the two standards. Every report shows the verification of each setup.

## No reflected-power sensor? Set the reflected channel to 0

If this path has no sensor on a reverse coupler port, set **reflected channel to 0**. Then Caffeinated EMC never queries the channel and records reflected power as 0. It tells you clearly that the watchdog cannot see a mismatch on this path. Forward-power limits continue to apply. The VSWR protection of the amplifier is then the protection against reflected power. Do not keep a channel in the configuration if the channel has no cable: the run would stop on the first failed read.

If the forward channel has a coupler correction and the reflected channel has none, the readiness card gives a warning. A reflected reading from a coupler port would be \~60 dB too low, and the reflected trip could never occur.

## Meter-path corrections — important

**A power-meter reading is not forward power.** The directional coupler is \~60 dB below the line. Thus the meter reads the coupler *port*, not the line. The correction changes the reading back to the power on the line:

- **Fwd correction** / **Refl correction**, dB (scalar): the nominal factor of the coupler, from its datasheet (for example 60).
- A **correction table** beside each (optional): the ripple that changes with frequency. It comes from an EMC32 import or from a JSON file that you write (`CaffeinatedData\Tables\*.corr.json`). Caffeinated EMC does not measure a correction table.

Set these values for each channel (forward and reflected). If they are incorrect, every power in watts is incorrect by orders of magnitude. Thus the sweep validator refuses to run if a named correction table is not found or does not cover the frequency range.

> An EMC32 import connects the correction of the forward channel where it finds one. The correction of the reflected channel stays empty, and the plan gives a warning about it. Compare the two corrections with the coupler datasheet and make sure that they agree.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
