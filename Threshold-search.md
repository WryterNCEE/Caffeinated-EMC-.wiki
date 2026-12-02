# Finding the susceptibility level

Enable threshold search on a template. Then, when a monitor reports an EUT failure at a point, Caffeinated EMC automatically finds the level at which the EUT stops the failure:

1. It steps the generator level down (your step, default 1 dB) until the EUT recovers. Each step has a full dwell and a monitor sample.
2. It records the **threshold**: the recovery level, the distance below the target (dB), and the estimated field.
3. It sets the test level again and continues the sweep.

These rules keep the record true:

- If the monitors become **Inconclusive** during the search, the search stops without a number.
- If the EUT continues to fail at the **search floor**, the program records the floor as a bound, never an invented threshold.
- A **watchdog trip** during the search stops the search. The EUT "recovered" only because RF was removed, not because the level is below the threshold.

Thresholds show in the session report.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
