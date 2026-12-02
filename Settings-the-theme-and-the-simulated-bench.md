# Settings

**File → Settings…** contains the preferences of the operator (`CaffeinatedData\ui.settings.json`). Every PC that uses the same data folder shares them:

![Settings, the General tab](images/settings.png)

![The report layout editor: the blocks of a report template](images/report-layout.png)

- **Appearance** — dark (the default) or light. The program applies it when you click, thus you can compare. Cancel, Esc or the X of the window set it back.
- **Uniform field grid** — the rows × columns and the spacing that a new calibration area starts with. The default is 4 × 4 at **0.5 m**: IEC 61000-4-3 6.3.1 makes a uniform field area from 0.5 m squares. The **numbering** is also here: the corner where P01 is and the direction of the numbers. The program combines a grid with a different spacing by the same rule. But the table and the report call it a **lab rule**, never an IEC 61000-4-3 area. Use the numbering of the lab. Then the positions of a new calibration agree with the old files. A new custom grid on the Calibrate tab starts with these values. The boxes on that tab change the values for one area. A shipped method keeps its own numbering.
- **Operators** — the names that records contain (the Operator box of the station bar offers them).
- **Station** — the name that a record contains when no radiated hardware setup gives a name (a PC that runs only the emissions windows).
- **Records — anchor folder** — see **Records, audit trail and verification**.

## Reports

On the **Reports** tab of Settings, you set the form of the reports of the lab, for all three windows at the same time. At the top are the name of the lab, a line below it (an address, the accreditation certificate), a footer and the logo file. Every report that the program writes from a report template contains them. Below them are the **report templates** of the lab, for each kind of test: radiated immunity, radiated emissions and conducted emissions. Each report template has a name, the person or group that it is for, and its **layout**. The layout is the blocks of the report in the sequence in which you read them. The buttons are ＋ Add, Duplicate, Remove. Every lab starts with *Full report* and *Results*.

**Edit layout…** opens the layout editor. The outline on the left is the report, from top to bottom. Drag a block to move it (or use Alt+↑ / Alt+↓). The eye hides a block but keeps it. ✕ (or Delete) removes a block. **＋ Add** offers the blocks of that kind of report, in groups: who, when, how · test setup and equipment · charts · results · trail and extras · text and layout. You can add a section one time only, and it is grey after you add it. You can add a heading, a paragraph, the lab logo, a page break and signature lines as many times as necessary.

The settings of the selected block are on the right. They are: the text of a heading or paragraph, if a chart goes in as the PNG of the window, the roles on the signature lines, and the width of the logo. The text can contain placeholders that the program fills from the record: {EUT} {Serial} {Job} {Date} {Operator} {Station} {Template} {Standard} {Outcome} {Record} {Criterion} {Mode} {Supply}. *Everything* and *Results* are presets that you can start from.

The right half of the editor is the **preview**. It is the page that the program draws from a real record. This is the newest record of that kind. If you come from Report… on a record, it is that record. The program draws the page again a moment after each change. The selected block has an outline. A click on a section in the page selects its block. **Open in browser** opens the same page in the browser, to see the final result and to print it. The Print button of the page (top right) prints the page and does not show on the paper. The preview pane must have the WebView2 runtime from Microsoft (Windows 11 has it). Without the runtime, the pane tells you, and Open in browser gives you the preview. A template that is older than the layouts has ticks. The program reads it as its ticked sections in the issued sequence. It becomes a layout the next time that you save Settings.

The program issues a report when a run closes (report.html in the record). This report always contains all the blocks: it is the page of the record. A report template is a variation that goes with it. A test template ticks the report templates that the program must write at close. The tick boxes are **Reports at close** in the radiated template form and the emissions template editors. The run writes each report to `CaffeinatedData\Reports\<record>\<report template>\`. The run never writes them into the record, and the manifest of the record stays as it was at close. The events or the log of the run tell you which reports the run wrote and which reports it did not write. A name that Settings does not have now writes nothing, and the editor shows it as *not in Settings*.

**Report…** is available on each record: on the Review tab, and in the run strip and Records of the Emissions window. It lets you select a report template and shows its layout. You can change the layout for that one report (**Change the layout for this report…** opens the same editor). You can also keep the changed layout as the layout of the template. The page tells you the record that it came from and the time. Charts can go in as PNG images that the window draws. *Charts as PNG only* writes only those images, for the test report of the lab.

## The simulated bench

**Help → Load the simulated bench…** adds SIM-GEN-1, SIM-METER-1, SIM-AMP-500W and SIM-PROBE-1 (all virtual). It also adds the SIM-80M-230M setup, bound and ready, and an 18 V/m calibration table (1.8 × the test level, as IEC 61000-4-3 sets it for 80 % AM). It also adds a runnable 10 V/m 80–230 MHz template. No item of the simulated bench sends commands to a real instrument. A run on the simulated bench shows the function of every screen. If you load it again, the program writes the same files again. When you do not use the SIM-\* objects any more, delete them from their tabs.

## Where things live

**Ctrl+S** saves the Device List, Hardware Setups or Test Templates editor that is on the screen. Green text below the form tells you what the program saved. The next edit clears this text. You can set the field probe, amplifier and switch unit of a setup back to **(none)**. Caffeinated EMC opens at the position where you last closed it. If that monitor is not there, the program moves the window onto a screen.

The list pane of every tab has a **＋ New** and a **Delete**. The Explorer on the left shows every object, with a count for each group and a filter box. File → Open data folder shows the files. There is one JSON file for each object. It is safe to make a backup of these files or to copy them to a different PC.

The tables are calibration tables, correction tables and measured gain references. They are in the list below **Tables** in the Explorer. To read a table, double-click it, or right-click → **View…**. The view shows when and how the table was made, the objects that use it, and every point, with **Copy as CSV**. The view is read-only. A table changes only when you calibrate or import it again. Right-click → **Delete…** first tells you the templates or setups that use the table. The program destroys nothing: the file moves to `CaffeinatedData\Tables\Deleted`. The audit log records the deletion with the hash of the file. If you move the file back into Tables, the table is available again. If a calibration has the name of a table that exists, the program asks before it replaces that table.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
