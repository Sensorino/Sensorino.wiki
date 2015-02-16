This is a HOWTO-type page for setting up a basic Sensorino remote node.  Sensorino nodes can have many forms, but the most basic and supported type is a small Arduino or Arduino-compatible board with peripherals.  A remote node's task is connecting electrically to sensors and actuators and exposing their functions to the rest of the Sensorino wireless network.

![Sensorino remote node handwaving](https://rawgit.com/Sensorino/Sensorino/master/doc/diagram-node.svg)

This page covers to the hardware side of things, see [[Node services setup]] for instructions on flashing a sketch onto a new node and setting up its services.

## Components

TODO: pictures

Electrically the central part of the node is an Arduino-compatible board, specifically an Atmega328p-based one since this is what the Sensorino libraries are tested on.  We'll later connect the radio module, a power supply and the sensors and actuators to it.  You can use any of the following for the node's brains:

* An Arduino Uno, Duemilanove or Pro Mini that you have sitting at home collecting dust or any compatible model or clone thereof.
* A $1.60 Pro Mini clone from e-bay or aliexpress such as [this offer](http://www.aliexpress.com/item/Free-Shipping-10PCS-LOT-Pro-Mini-Atmega328-5v-16MHz-For-Arduino-Compatible-nano-uno/1735348583.html) -- note the prices are still slowly dropping and direct links to sellers become outdated, but a new search for "pro mini 5v" will bring up the latest offers.  They usually ship in boxes of 10 or more, and it seems to be a good idea to get at least 10 as they're useful for all kinds of projects.  They come in various flavours, there are 8MHz and 16MHz versions.  Use the 16MHz version as that is what Sensorino sketches mainly target and higher frequency may also be slightly more power-efficient.  There are also 5V and 3.3V versions of these boards.  The best choice will depend on various factors.  Finding 5V power supplies is much easier and there are many peripherals that use 5V, but there are also many 3.3V peripherals available.  Importantly the [[nRF24L01]]+ module that we use requires a 3.3 voltage suppplied so if you use a 5V Arduino that doesn't have a 3.3V output (as is the case with the cheap Pro Mini clones), you'll need to use diodes or resistors to produce 3.3V.  3.3V boards almost certainly win for battery powered nodes because you can then drive the entire node at the same voltage.
* A custom-made PCB.  You can use the schematics from the [SensorinoHardware repository](https://github.com/Sensorino/SensorinoHardware) which are designed specifically for Sensorino nodes.  The current version uses a DIP package Atmega328p chip.  You can also use one of the many other boards created for Arduino projects where nRF24L01+ modules are used, such as [this one on hackaday.io](http://hackaday.io/project/2541-practical-home-automation) (This specific one uses a Pro Mini board like the one mentioned, that plugs into the custom PCB) or [this one on imgur](http://imgur.com/gallery/Pk8TR).  In both cases having the nRF24L01+ pins broken out as a ready-to-use connector is a big advantage of these designs.  Note: we also plan to add schematics in the SensorinoHardware repository for boards that integrate DC-DC voltage regulator for batteries or an AC-to-DC power line supply, and other possible variations.

Finally unless you use a custom PCB that has connectors for all of the node's elements, you'll want to mount the Arduino-compatible board as well as all the other peripherals below on a piece of something stiff for easier handling.  This can be a piece of wood with holes for screws or zip-ties drilled in it, a laser-cut piece of plywood or acrylic, or a PCB breadboard which is a nice choice because you can also use it for your connections.

![Inkscape screenshot of a base board for laser-cutting](http://wiki.makespacemadrid.org/images/5/59/Lights.png)
![Laser-cut acrylic base board for mounting electrical components](http://wiki.makespacemadrid.org/images/9/96/Sensorino-acrilico.jpg)

### Connect power supply / battery

**Power-line nodes.**  It is easiest to use a USB charger as a 5V DC power supply.  They can cost on the order of $1 on aliexpress.com, [such as this one](http://www.aliexpress.com/item/High-Quality-5V-1A-EU-AC-USB-Wall-phone-charger-for-apple-iphone-5-5s-iphone/1829199667.html) and contain a compact PCB that can be mounted to whatever your Arduino and radio module are mounted.

You probably don't want to waste a wall socket for the Sensorino node and especially if it's mounted inside a junction box you probably want to connect the node directly to the AC lines.  For that it probably makes sense to desolder the standard power pins from the charger's PCB and just use a terminal block where you can connect a pair of AC cables without putting stress on anything on the PCB.  On the other end you can desolder the USB socket and connect the Ground and 5V lines directly to the GND and 5V lines of the Arduino.  If you're lazy and your arduino has a USB connector you can use a USB cable instead, and if you're lazy and the Arduino only has pin headers, you could use a USB-to-Serial adapter as just a power cable.

**Battery-powered.**  _Documentation and power optimizations in the code are Work-in-Progress._  There are many options for battery types and combinations and your choice needs to match the voltage requirement of the Arduino and that of other modules you use if there's no voltage transformation between.  An Atmega328 alone is very flexible as to the input voltage and can accept voltages in the 1.8V - 5.5V range.  The [[nRF24L01]]+ radio module is very sensible to its input voltage and values outside of the range of about 3V to 3.6V seem to affect the transmission failure rate significantly.

Battery-powered nodes probably make sense with low-power sensors and not so much with actuators or the more power-hungry sensors.  The power-consumption of an Arduino board can be reduced in some ways in addition to software tuning, for example by ripping out non-software-controllable onboard LEDs using pliers.  SMD leds may consume on the order of 2mA.  If your Arduino board also includes a 6-20V to 5V step-down adapter (most models do), which you're not using because you supply 5V or 3.3V from a battery or a USB charger, you can also surgically remove that.  It's usually a 3-pin black SMD block that consumes a few milli-Amperes.

With properly optimized low-power nodes non-rechargable batteries are probably more convenient.  Rechargable batteries make sense where non-rechargable ones would need to be changed too often.  Battery types such as Li-Ion, Li-Po and friends, in addition to cycle limit also have limited age so at 2-3 years per cycle they become non-rechargable because they only have 1 useful cycle.  Also take measures to prevent discharging them below their minimum voltage.

You can use [this list on wikipedia](http://en.wikipedia.org/wiki/Comparison_of_battery_types) to decide what type and how many cells to use.  Be careful with the voltage specification as a fully charged battery has a voltage higher than the nominal and may be out of the allowed input range of a device, even if at nominal it would be Ok.

### Connect the radio module

First decide on how to power the [[radio module|nRF24L01]] if your Sensorino is running at 5V.  You can use three diodes in series, a resistor-based voltage-divider or a slightly more complex switching voltage-stabilising chip setup, to lower the voltage from about 5V to about 3V.

[<img src="http://i.stack.imgur.com/oOtkU.png" alt="Arduino Pro Mini pinout diagram" width="48%" />](http://i.stack.imgur.com/oOtkU.png) [<img src="http://www.nodo-domotica.nl/images/b/b5/NRF24L01_pinout.png" alt="nRF24L01+ pinout diagram" width="48%" />](http://i.imgur.com/6GbPGDO.jpghttp://www.nodo-domotica.nl/images/b/b5/NRF24L01_pinout.png)

The modules have 8-pins, 2 of which are power (GND and VCC), 4 are standard SPI signal pins (SCK, MISO, MOSI and Slave-Select/SS/Chip-Select/CSN) and 2 more are non-standard signal pins (CE and IRQ).  The GND and the set of SPI pins need to connect to the corresponding signals on the Arduino board.  The VCC should be connected to a 3.3V source.  The CE pin may be connected to any general-purpose digital pin of the Arduino board although by default the Sensorino libraries assume it's connected to A1 (aka. PC1 or digital pin 15).  This can be easily changed.  The IRQ pin similarly can be connected to any general-purpose digital pin and by default A0 is assumed (aka. PC0 or digital pin 14).  The Sensorino libraries can be configured to work without the IRQ pin connected but that'll prevent the ATmega328 from saving power.

Note that the nRF24L01's CSN pin can also be wired to any other Arduino digital pin, but then no input signal should be wired to the Arduino's SS pin.  It can only be used as an output.

It is easiest to make the connections on a breadboard but other, more compact ways exist to wire the two boards together. (TODO: pictures)

## Sensors and actuators choice

There are endless possible combinations and all depends on your specific use for this node.  Here are some example configurations and some tips on building them.

### Relays and wall light-switches

See the [[Lighting with relays]] page.

### Plant soil monitoring

_TO DO_

## Next steps

You can follow directly to the [[Node services setup]] or set up your new node's Arduino bootloader for wireless sketch uploads by following the instructions in the [[Installing Sensorino optiboot]] page.  Later, when making your Base node you can come back to this page to repeat the first few steps because a Base node is identical to a (non-battery-powered) remote node except for the lack of any sensors and actuators.  It is just the Arduino-compatible board with an nRF24L01+ module.