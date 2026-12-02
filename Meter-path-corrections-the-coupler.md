# Why a meter reading isn't power

The forward power meter reads a **directional coupler port**, \~60 dB below the main line. To get real forward power, add the coupling factor of the coupler back:

`power at the line = meter reading × 10^((scalar dB + table dB at f) / 10)`

- The **scalar** is the nominal factor of the coupler (its datasheet number, for example 60 dB).
- The **table** is the small ripple that changes with frequency (a correction table).

Set the two values on the hardware setup, for each channel. This is mandatory for a real bench. Without a coupler correction, every power in watts is incorrect by \~60 dB (a million times). Thus the sweep validator refuses to run unless the named tables are there and cover the range.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
