This is a HOWTO-type page for setting up a basic Sensorino remote node.  Sensorino nodes can be of various types, but the most basic and supported type is a small Arduino or Arduino-compatible board with peripherals.  A remote node's task is connecting electrically to sensors and actuators and exposing their functions to the rest of the Sensorino wireless network.

![Sensorino remote node handwaving](https://rawgit.com/Sensorino/Sensorino/master/doc/diagram-node.svg)

This page covers to the hardware side of things, see [[Node services setup]] for instructions on flashing a sketch onto a new node and setting up its services.

## Components

TODO: pictures

Electrically the central part of the node is an Arduino-compatible board, specifically an Atmega328p-based one since this is what the Sensorino libraries are tested on.  We'll later connect the radio module, a power supply and the sensors and actuators to it.  You can use any of the following for the node:

* An Arduino Uno, Duemilanove, Pro Mini that you have sitting at home collecting dust or any compatible model or clone.
* A $1.60 Pro Mini clone from e-bay or aliexpress such as [this offer](http://www.aliexpress.com/item/Free-Shipping-10PCS-LOT-Pro-Mini-Atmega328-5v-16MHz-For-Arduino-Compatible-nano-uno/1735348583.html) -- note the prices are still slowly dropping and direct links to sellers become outdated, but a new search for "pro mini 5v" will bring up the latest offers.  They usually ship in boxes of 10 or more, and it seems to be a good idea to get at least 10 as they're useful for all kinds of projects.  They come in various flavours, there are 8MHz and 16MHz versions.  Use the 16MHz version as that is what Sensorino sketches mainly target and higher frequency may also be slightly more power-efficient.  There are also 5V and 3.3V versions of these boards.  The best choice will depend on various factors.  Finding 5V power supplies is much easier and there are many peripherals that use 5V, but there are also many 3.3V peripherals available.  Importantly the nRF24L01+ module that we use require a 3.3 voltage suppplied so if you use a 5V Arduino that doesn't have a 3.3V output (as is the case with the cheap Pro Mini clones), you'll need to use diodes to produce 3.3V.  3.3V boards almost certainly win for battery powered nodes because you can then drive the entire node at the same voltage.
* A custom-made PCB.  You can use the schematics from the [SensorinoHardware repository](https://github.com/Sensorino/SensorinoHardware) which are designed specifically for Sensorino nodes.  The current version uses a DIP package Atmega328p chip.  You can also use one of the other board created for various Arduino projects where nRF24L01+ modules are used, such as [this one on hackaday.io](http://hackaday.io/project/2541-practical-home-automation) (This specific one uses a Pro Mini board like the one mentioned, that plugs into the custom PCB).  In both cases having the nRF24L01+ pins broken out as a ready-to-use connector is a big advantage of these designs.  Note: we also plan to add schematics in the SensorinoHardware repository for boards that integrate DC-DC voltage regulator for batteries or an AC-to-DC power line supply, and other possible variations.

Finally unless you use a custom PCB that has connectors for all of the node's elements, you'll want to mount the Arduino-compatible board as well as all the other peripherals below on a piece of something stiff for easier handling.  This can be a piece of wood with holes for screws or zip-ties drilled in it, a laser-cut piece of plywood or acrylic, or a PCB breadboard which is a nice choice because you can also use it for your connections.

### Connect power supply / battery

WIP

### Connect the radio module

WIP

## Sensors and actuators choice

There are endless possible combinations and all depends on your specific use for this node.  Here are some example configurations and some tips on building them.

### Relays and wall light-switches

WIP

### Plant soil monitoring

TODO

## Next steps

You can follow directly to the [[Node services setup]] or set up your new node's Arduino bootloader for wireless sketch uploads by following the instructions in the [[Flashing Sensorino optiboot]] page.  Later, when making your Base node you can come back to this page to repeat the first few steps because a Base node is identical to a (non-battery-powered) remote node except for the lack of any sensors and actuators.  It is just the Arduino-compatible board with an nRF24L01+ module.