I am not really an electronics guy, but I will put down here what I have been able to find about adapting the Printrbot inductive probe to a new Controller board (Motherboard) The main Adaptrboard Wiki does not seem to be getting updated so I am trying to fill that need here.

There are a number of ways to adapt the Induction Probe to operate on a new board. First we need to understand why you cannot just plug it in and hope it will work. The Induction Probe operates at a wide range of voltages. The one in the Printrbot is 6V to 36V range. But the Z switch you would normally connect it to is 5V at best and could be 3.3V. When tested these probes will not normally operate at all, or reliably at 5V. If you power them at 6V, 9V, 12V, 18V, 24V or 36V the sensor output is at that same voltage. Connecting directly to the board at these voltages WILL damage your board. Conversely the probes are more accurate at the higher voltages. Voltage does NOT increase their detection distance. So we have to get higher voltage to the probe but not let that voltage be seen by the board.

These are the methods I have seen listed;
Use an optocoupler
Use a voltage divider
Use a diode
Use a transistor

Optocoupler:
This is the method I chose on my upgrade. It was well documented and the parts were easily available. It is not the cheapest method due to the cost of the optocouplers but they respond very quickly and are reliable. They also can be done without soldering. I recommend you not use one of the relay boards as they may not repond quickly enough to reliably set your Z Height.
[How to setup auto bed leveling, induction probe](https://letsprint3d.net/guide-how-to-setup-auto-bed-leveling-ender-3/)
[wiring an optocoupler](https://www.bing.com/images/search?view=detailV2&ccid=gEHHXGn3&id=7151CC8CE56F1D8100D0CAD619C949D21A1C15BB&thid=OIP.gEHHXGn3GeOlcnMbPIAr9gHaFk&mediaurl=https%3a%2f%2fcdn.thingiverse.com%2frenders%2f09%2fc5%2f31%2f37%2fea%2f7691a57212ee1b5232e3d121ff8b5293_preview_featured.jpg&exph=472&expw=628&q=induction+probe+with+an+optocoupler&simid=608033043745408632&selectedIndex=0&ajaxhist=0)

Voltage Divider:

