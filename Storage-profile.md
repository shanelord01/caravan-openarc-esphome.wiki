Settings, **Storage profile**, for when the van is parked. It needs the admin sign-in.

- **On:** the AC current limit drops to **Storage AC limit** (5 A unless you change it), and every output not ticked under **Stay on in storage** turns off. The unit remembers which outputs were on.
- **Off:** your normal AC current limit comes back, and the outputs that were on turn back on.

Tick the outputs to keep on, such as the fridge or GPS, then **Apply**. A change to the ticked outputs takes effect the next time the profile goes on.

The storage profile doesn't change the system mode. It can't turn off the circuits RedVision keeps on by itself, such as fans or the radio: only Storage mode does that (see [[Advanced settings]]).

The unit needs the AC current limit set once under Advanced settings, so turning the profile off has a limit to put back. While the display isn't connected the profile can't be changed.

In Home Assistant it is **Storage Profile**, with **Storage AC Limit** and **Storage Keep On** under Configuration.
