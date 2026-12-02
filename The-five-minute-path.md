# From nothing to a running test

These are the five steps, in sequence. The **Caffeinated EMC Guide** (bottom right) shows you the same sequence and shows the step that you are on.

![The radiated immunity window after a sweep on the simulated bench](images/radiated-test-run.png)

1. **Add your instruments.** Use Devices → Scan for instruments. The scan finds the instruments on the bus. It gets the personality of each instrument from a device pack. Then type the safety limits of each instrument (from the datasheet). See [**Device List**](Device-List).
2. **Bind a hardware setup.** In Hardware Setups, connect the generator, power meter and field probe to your instrument profiles. Set the meter-path corrections (the coupler dB). See [**Hardware Setups**](Hardware-Setups).
3. **Get a calibration table.** Run a uniformity calibration (Calibrate tab). As an alternative, import a table from EMC32 (File → Import EMC32 folder). See [**Calibration**](Calibration).
4. **Make a runnable template.** In Test Templates, bind each band segment to a setup and a cal table. Then clear the review flag. See [**Test Templates**](Test-Templates).
5. **Run.** Select the template on the Test Run tab. Press Run. See [**Test Run**](Test-Run).

A new installation starts **empty**: it has no instruments and no setups. The Guide starts at step 1. If you do not have a rack, use **Help → Load the simulated bench…**. It adds four virtual SIM instruments, a bound setup, a calibration table and a runnable template. Then you can look at every screen and run a sweep without a real instrument. You can delete the SIM-\* objects at any time.

> It is not necessary to do all of these steps each time. After you set up your bench, the daily work is: select a template, read the readiness card, press Run.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
