# Welcome to Caffeinated EMC

Caffeinated EMC opens on its **front door**. The front door is one small window with a tile for each tool and for the items that the tools share. **Radiated immunity** opens the radiated window. **Radiated emissions** and **Conducted emissions** open their own windows. The windows can be open at the same time, on different monitors. **Records &amp; review** opens the radiated window on its Review tab. **Settings**, the **User guide** and the **Data folder** are the same from each tool.

![The front door: a tile for each tool window and for the items that the tools share](images/front-door.png)

![The user guide in the program](images/user-guide.png)

If you close a tool window, the program shows the front door again. If you close the front door while a tool window is open, the program hides the front door and the tool windows stay open. The **⌂** button in the station bar of a tool window shows the front door again. Caffeinated EMC closes when the last tool window closes, or when you close the front door with no tool window open. Caffeinated EMC never closes during a run: it points at the window where the run is. A bench PC can start directly into a tool with `caffeinated.exe --radiated`, `caffeinated.exe --emissions` or `caffeinated.exe --conducted` (the front door stays behind the tool window).

Caffeinated EMC runs **radiated RF immunity tests** (IEC 61000-4-3, 80 MHz–3 GHz) on the bench of this lab. It sets the signal generator from a stored calibration and monitors forward and reflected power. It tells you when to move the antenna to each position, monitors the EUT, and records all the data.

The design of the program is **safe first**. The program sets RF to off on every exit path. An independent watchdog trips on reflected power and on forward power that is more than the rating of the amplifier. The watchdog also trips on forward power that is far from the calibration, and on a reading that is not a power. The software refuses to run a test that it cannot validate. A test template cannot disable any of these functions.

> Are you new here? Read [**The five-minute path**](The-five-minute-path) next. Then keep the **Caffeinated EMC Guide** (the panel at the bottom right) open. It always shows your next step for the data that you have.

## What it is not

Caffeinated EMC does not replace EMC32 for accredited runs at this time. You use the two programs side by side. Today, Caffeinated EMC is for R&amp;D and pre-compliance. It becomes accredited only after a formal validation package. If you are not sure about an accredited test, use EMC32.

## The golden rules

- **Never run a real test with EMC32 open.** Two controllers on one GPIB bus are a known cause of failure. Caffeinated EMC refuses to start a physical run or a bus scan while EMC32 runs.
- **Enter safety limits before real RF.** The max drive of the generator and the power ratings of the amplifier come from datasheets. If they are absent, Caffeinated EMC gives you a warning. But you must set them.
- **Watch the readiness card.** Before you press Run, it tells you each thing that is incorrect.
- **An edit counts once it is saved.** The Device List, Hardware Setups and Test Templates forms change nothing until you press Save. Until then, the form shows *Unsaved changes* and the readiness card shows the same message. A run uses the saved version. **Discard changes** sets the form back to the saved version. If you select a different item or close Caffeinated EMC with unsaved changes, the program asks if it must save them.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
