# Rehearse — set up webcam EUT monitoring

On the Rehearse tab, you point the camera and draw the regions that Caffeinated EMC monitors during a test.

1. Select a camera by its name. As an alternative, select **demo**: a built-in synthetic scene for practice without hardware. The program reads the list when the tab first opens. **↻** reads the list again after you connect a camera. A name stays with the camera when you move the camera to a different USB port. A layout that was saved with a number still operates, and the tab tells you which camera has that number now.
2. Press **Start**. The live preview comes into view.
3. **Drag on the preview** to draw a region of interest (ROI). Each ROI becomes a card.

## ROI types

- **LED state** — monitors the on/off state of an indicator (learned brightness thresholds).
- **Motion** — monitors movement. **Still** mode fails on new motion. **Active** mode fails when expected motion (a fan, an animation) stops.
- **Display change** — compares a screen with a learned reference.

Each ROI learns "normal" for a few seconds, then gives verdicts. The cards show a live verdict. The demo source has a **Simulate failure** button. Use it to see the verdicts change.

The program saves your ROI layout. A Video monitor channel uses this layout during a run. The program writes evidence clips (video around each event) into the session folder for **Review**.

> The program never reads a camera fault as an EUT failure. It reports a dwell with no frames as Inconclusive, not Fail. It does the same for a camera that does not open when a run starts.

A run takes the camera from the preview. The preview stops. After the preview releases the camera, the run opens the camera on its own thread.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
