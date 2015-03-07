When a Sensorino node is complete with the microcontroller, radio module, sensors and/or actuators, it's time to program it by uploading an Arduino sketch based on the Sensorino library.  You may want to do that and do some testing before mounting it in an inaccessible place and wiring up to things like light bulbs.

### Prepare Arduino IDE

You'll first need to download and install the Sensorino libraries as described in the [README](https://github.com/Sensorino/Sensorino/blob/master/README.md).  Basically clone the repository: `git clone https://github.com/Sensorino/Sensorino.git`, launch the Arduino IDE, in the menu go to _Sketch_ > _Import Library..._ > _Add Library..._ and point at the _Sensorino_ subdirectory in the cloned source tree.  Then go to _Sketch_ > _Import Library..._ > _Add Library..._ again and point at the _Base_ subdirectory, both libraries will be needed.

Then open the _sketch2.ino_ example sketch found in a subdirectory of the Sensorino library.  This example comes with a bunch of Relay and Switch services that you should modify or delete when adding your own specific services, you can also delete the comments.

![Minimal Sensorino sketch, no services, IDE screenshot](http://i.imgur.com/1jwknvb.png)

## Sensorino sketch

We'll first go through the important pieces of the basic Sensorino sketch with no services defined, before we add them.  This is the boilerplate code that you'll usually want in every sketch but you are free to add anything else you need in the setup(), loop() or at the global scope.

```c++
#include <Sensorino.h>
#include <RelayService.h>
#include <SwitchService.h>
```
Use the Sensorino library, also include definitions of the services we'll want to create (see below).

```c++
#define MY_NODE_ADDR 10
```
Macro for the node's radio address.  In the current addressing scheme numbers between 1 and 254 are valid node addresses.  Each node needs a unique address within the network.  See [[Sensorino Architecture]] for details on addressing.

```c++
Sensorino s;
```
Declare an object of the [Sensorino class](https://github.com/Sensorino/Sensorino/blob/master/Sensorino/Sensorino.h#L20).  The constructor will take care of initialising the radio module, the internals that handle communication, etc.  The object doesn't need to be a global and doesn't need to be statically allocated.  Only one object of this class can be created and it needs to exist before any Service objects are created.

```c++
void setup() {
  ...
  s.setAddress(MY_NODE_ADDR);
```
Actually set the node's address.

This is all that's needed.  There's some other code in the example sketch to stop the watchdog timer (in case it was started by the Sensorino optiboot bootloader) and some power-management tuning -- stopping unused Atmega328p on-chip peripherals which is optional.

There's no need to do anything special in the loop() as the internal work of the Sensorino node is triggered by interrupts, but you can add any code of your own in the loop() or just tell the microcontroller to sleep as in the example sketch.

## Create services

You can now create services by declaring objects of subclasses of the abstract [Service class](https://github.com/Sensorino/Sensorino/blob/master/Sensorino/Service.h#L15).  The objects can be allocated any way you want but must be created after the Sensorino-class object (see above).  The Sensorino library ships with just some basic service types implemented, let's use the Relay service as an example.

```c++
RelayService rel(10, 5, 0);
```
This creates an object of the [RelayService class](https://github.com/Sensorino/Sensorino/blob/master/Sensorino/RelayService.h) in a variable named `rel` (unimportant) and passes three parameters to the constructor:
* the Service's ID used in network addressing (see [[Sensorino Architecture]]), this is the service's name as seen from outside.
* the Arduino digital pin number to which the Relay is connected.
* the initial state of the Relay - 0 for circuit open, 1 for closed.

You can use macros to make this clearer, like in the _sketch2.ino_ example.

There are currently six Arduino-based service types implemented in the library itself.

|Class name|Description|
|---|---|
|[ServiceManagerService](https://github.com/Sensorino/Sensorino/blob/master/Sensorino/ServiceManagerService.h)|**Special service** that replies to discovery requests and enables other nodes in the network to learn about the capabilities of this node.  One such service is created by default by the Sensorino constructor (unless asked not to) so there's no need to create it.|
|[RuleService](https://github.com/Sensorino/Sensorino/blob/master/Sensorino/RuleService.h)|**Special service** that implements the local rule engine.  It accepts requests to create, remove or query automation rules.  One such service is created by default by the Sensorino constructor (unless asked not to) so there's no need to create it.|
|[RelayService](https://github.com/Sensorino/Sensorino/blob/master/Sensorino/RelayService.h)|Simple actuator service that uses one Arduino digitial pin to drive a relay, enables switching appliances on and off.  Create as many as you need.  See [[Lighting with relays]] for example.|
|[SwitchService](https://github.com/Sensorino/Sensorino/blob/master/Sensorino/SwitchService.h)|Simple sensor service that uses one Arduino digitial pin to sense the state of a light switch (or any other switch).  Create as many as you need.  See [[Lighting with relays]] for example.|
|[ADCService](https://github.com/Sensorino/Sensorino/blob/master/Sensorino/ADCService.h)|Voltage sensor service that uses the on-chip Analog-to-Digital Converter (ADC) to periodically measure voltage on one of the Arduino analog pins (A0 to A7).  Configurable.  Create as many as you need.|
|[OnchipThermometerService](https://github.com/Sensorino/Sensorino/blob/master/Sensorino/OnchipThermometerService.h)<br/>(_ADCService_ subclass)|Temperature sensor service that uses the chip's built-in thermistor to sense the die temperature.  The die temperature usually correlates with ambient temperature.  Needs minimal calibration to be useful.  There's no point creating more than one service of this type.|

Service classes normally accept the Service ID as their first parameter.  For the remaining parameters see the class declaration.

With a little Arduino or C++ programming skill you can easily create new Service subclassses for different sensor chips that you may be using.  You can use existing Arduino libraries to help you.  See [[Service API]] for details of implementing new services.