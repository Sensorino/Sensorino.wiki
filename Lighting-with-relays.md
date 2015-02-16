One of the basic Sensorino usages is controlling lights at home.  It's relatively simple and cheap in components, but requires some work rewiring your home's electrical installation.  It involves [[building a Sensorino node|Node setup (hardware)]] with relays, finding a place to mount it, wiring the light bulb(s) to the Sensorino and also wiring the corresponding switches to it.

Here are some reasons to do that:
* Remote control of the lights with possible automation.
* Activity logging - easy acccess to statistics and state at a given point in time.
* Quick reassignment of switches to light bulbs.
* Macros, for example "flip any switch three times to switch _all_ lights off when leaving."
* Potentially simpler electrical wiring, junction boxes less cluttered (depends on your point of view.)

From the node's point of view the relays are actuators and the switches are sensors.  Many lights and many switches can be controlled from one Sensorino node at the cost of possibly longer cables to wire all lights to one point.

Note this page is just hints collected by and for tinkerers, makers, anyone who likes to do things by themselves.  There is always danger in dealing with electrical circuits, especially at mains voltages, which includes danger of electrocution, starting fire, electrically damaging equipment, etc.  This page is also not reviewed against any country-specific _wiring safety codes_.

### Wiring

In a standard home wiring there's a simple circuit for each separately controllable light fitting.  That circuit is very simple, it's just the current source, light bulb(s) and the light switch, or a series of switches in [multiway switching](http://en.wikipedia.org/wiki/Multiway_switching) setups, all connected in series.  When we want to put some digital logic between the light bulb and the switches we need to split this into two separate circuits.  One connects the switch to our brains, the microcontroller in the Sensorino node, and the other circuit connects the current source, the relay and the light bulb in series.

![Sensorino-based light wiring diagram](https://rawgit.com/Sensorino/Sensorino/master/doc/diagram-lighting.svg)

Depending on how you place your components you may end up needing more cable length in this new setup, but part of it is now just signal wire at a very low voltage and near-zero current.  This means that you can use a two-wire cable that is still thinner than a single mains wire.  The conduits and the junction boxes will effectively feel less crowded.

### Connecting relays

You can use a mechanical relay, for example the $1 max. 10A relay boards from E-bay or aliexpress.com ([example seller](http://www.aliexpress.com/item/C18-Newest-2014-Level-Triger-Optocoupler-Relay-1-Channel-H-LModule-for-Arduino-5V-Free-Shipping/32224788335.html)) popular with Arduino projects.  They use a small but constant amount of current when circuit is closed.  These board usually have 3 pins, with the VCC and trigger signal (IN) separated.  To avoid sinking current from your microcontroller's GPIO pin make sure to connect the ground and VCC lines to the Arduino's ground and VCC and only the IN to a digital pin of your choice.  The digital pin will act as an output pin, a low level will open the circuit (light switched off), high level will close it (light on).

You can also use a solid-state relay (SSR) such as the 2A max. OMRON G3MA/G3MB/G3MC series.  Pros:
* No switching noise.
* No wear from switching.
* Tend to be smaller.

Cons:
* Slightly more expensive although they can be found recycled on aliexpress.com or taobao at less than $1.
* Lower max. current -- shouldn't matter for normal size light bulbs though.
* Voltage drop.  Power consumption proportional to the current going through the relay (may also be an advantage at low currents).

There are also boards that integrate those SSRs prepared for use with Arduino, such as [this offer on aliexpress](http://www.aliexpress.com/item/SSR-Relay-Module-5V-DC-DC-One-1-Channel-Solid-State-Relay-Module-Board-For-Arduino/32282056524.html).

When connecting multiple relays, switches, servos and other peripherals each of which uses a Ground, VCC and a signal line it often makes sense to use a row of pin headers on neighbouring digital pins of an Arduino board, and then attach a parallel row of pin headers all connected to VCC and another parallel row of ground pins.  This way each peripheral can use a three-pin connector that plugs in to the pin headers perpendicularly to the side of the Arduino board.

The parallel pin header rows can be attached with cyanoacrylate glue for example.

TODO: pictures.

### Connecting the lights

The connection between the AC current source, the relay and the light bulb is in series.  Basically one wire of the AC line goes directly to the light bulb while the other goes through our relay and then to the light bulb (refer to the diagram above).  Since this is AC, polarity doesn't matter.

For relays with two terminals, just wire one to the current source cable and the other to the light-bulb cable.  If your relay has three terminals (like in the aliexpress.com links earlier), connect one of the cables to the middle terminal (COM) and the other to the "normally open" (NO) terminal.  The remaining terminal (NC) is not used.

Since those are pretty thick cables that you may have to pull them with some force through the conduits, they may put much stress on our Sensorino node's delicate electronics.  When building the Sensorino node think of a way of mechanically clamping the insulated cables before they go to the relay's terminals.  This may be a pair of holes of about the same diameter as the cable in the board to which your electronics are attached, or if the node has a case the holes may be in the case.

[<img alt="Inkscape screenshot of a base board for laser-cutting" src="http://wiki.makespacemadrid.org/images/5/59/Lights.png" width="63%" />](http://wiki.makespacemadrid.org/images/5/59/Lights.png)
[<img alt="Laser-cut acrylic base board for mounting electrical components" src="http://wiki.makespacemadrid.org/images/9/96/Sensorino-acrilico.jpg" width="36%" />](http://wiki.makespacemadrid.org/images/9/96/Sensorino-acrilico.jpg)

### Connecting the switches

You may use any type of wall switch (single-pole or double-pole, one way or two-way) because we'll only be connecting two wires.  One will go to the Sensorino's ground line and one to the microcontroller's digital pin of your choice.  The pin will act as a input.  There's no need to connect VCC.  A switch has no polarity to worry about.

Connecting the switch between a GPIO and ground, and enabling a pull-up on that GPIO in the Sensorino library ensures that the input is not floating when the switch is open.

A two-wire telephone cable (0.5mm² per wire) should be more than enough for the switch connection.  Note that the switch's terminals may not be adapted to wires that thin and you may need to remove the insulation on the wire on a stretch of a centimetre or two and twist the wire together with another thicker wire before inserting it into a switch terminal.

Also see the note above mechanically clamping the cable on the Sensorino node's end.

### Dimming considerations

Some halogen light bulbs currently used at homes (and earlier the incadescent bulbs) support dimming by varying the pulse width.  This is quite easy to achieve on Arduino and similar boards but needs specific relay type, and support in the Sensorino sketch.  There's currently no support built into the Sensorino library but a sketch is free to implement a dimming light service.

Mechanical relays won't work for dimming and many solid-state relays have built-in AC "zero-cross" detection which will prevent varying the pulse width.  For example the OMRON G3MB series mentioned earlier comes in two flavours.  The models ending in "P" do include the zero-crossing detection while the "PL" models (such as G3MB 202PL) do not and allow switching on and off at any time within the cycle.

Dimming may require the Arduino to perform the zero-crossing detection in order for the pulse timing to be synchronised with the mains cycles.  Atmel has an [AVR application note (PDF)](http://www.atmel.com/Images/doc2508.pdf) that explains a simple way to implement zero-crossing detection with just two resistors.