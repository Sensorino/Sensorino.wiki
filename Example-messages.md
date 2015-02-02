This page gives a few examples of actual messages that travel to and from Sensorino remote nodes and achieve things.  They should be enough to get familiar with the protocol practical basics.  See [[Sensorino Protocol]] for a specification.

## Normal operation

### Turn a light on

Tell service 5 in remote node 10 (e.g. a relay connected to a light-bulb), to start driving its actuator On:
```json
{ "to": 10, "type": "set", "serviceId": 5, "switch": true }
```

Or tell it to toggle the relay's state:
```json
{ "to": 10, "type": "set", "serviceId": 5 }
```

### Someone flipped the light switch On

Service 6 in remote node 10 (e.g. a wall light switch) will send us this when its switch has changed state to On:
```json
{ "from": 10, "type": "publish", "serviceId": 6, "switch": true }
```

### Request light status

Ask service 5 in node 10 for its status:
```json
{ "to": 10, "type": "request", "serviceId": 5 }
```

Or ask explicitly about the status of its relay -- this achieves the exact same thing except if the service has various activators or sensors and you want to specify which one you're asking about.
```json
{ "to": 10, "type": "request", "serviceId": 5, "dataType": "switch" }
```

The service will reply with a message similar to what we've seen earlier:
```json
{ "from": 10, "type": "publish", "serviceId": 5, "switch": false }
```

If you wanted to ask a light switch service whether the light switch is in an On or Off state, you'd do it the exact same way.

## Discovery

### Discover services

Ask the service 0 in node 10 (Service Manager) about the other services in this node:
```json
{ "to": 10, "type": "request", "serviceId": 0 }
```

(Or the more explicit version: `{ "to": 10, "type": "request", "serviceId": 0, "dataType": "serviceId" }`)

It'll reply with a list of service identifiers it knows about, including its own ID as the sender of the message (it'll skip special services from the list though, IDs 0 and 1):
```json
{ "from": 10, "type": "publish", "serviceId": [ 0, 5, 6 ] }
```

### Discover a service's characteristics

Ask the service 6 in node 10 about the data channels (sensors and actuators) it contains:
```json
{ "to": 10, "type": "request", "serviceId": 6, "dataType": "dataType" }
```

It'll reply with a list of data types, one for each sensor or actuator channel.  The `"count"` element says "of the channels I just listed, the first N are sensors", meaning that they are read-only.  You can't use a `"type": "set"` message on a sensor, only on an actuator.  But you get a `"type": "publish"` notification whenever the sensor, such as a light-switch, changes it's state.
```json
{ "from": 10, "type": "publish", "serviceId": 6, "dataType": "switch", "count": 1 }
```

If instead we asked service 5, a relay service, about its channels, it'd say "I have 0 sensor channels but I do have one actuator":
```json
{ "from": 10, "type": "publish", "serviceId": 5, "dataType": "switch", "count": [ 0, 1 ] }
```

If it had both a sensor and an a actuator it'd say something like: `"dataType": [ "switch", "switch" ], "count": [ 1, 1 ]`, and so on.

## Rule Engine

### Create a rule for the light switch

Tell the rule engine to flip the light in the room whenever someone flips the light switch.  In detail we're telling the service 1 in node 10 (Rule Engine Service) to save a new rule at position 0 in the EEPROM storage.  The rule predicate is: if the service 6's first switch channel's new value is different from its previous value, send a message to service 5.  That message is similar to the one we've seen in the second example on this page except it doesn't have a _"from"_, _"to"_ or _"type"_ because they are predefined.
```json
{ "to": 10, "type": "set", "serviceId": 1, "count": 0, "expression": "data:6:switch:0 != prev:6:switch:0", "message": { "serviceId": 5 } }
```

### See what rule we have under ID 0

Read the first rule in the node's storage:
```json
{ "to": 10, "type": "request", "serviceId": 1, "count": 0 }
```

(Again you can add `"dataType": [ "expression", "message" ]` if you want to be explicit about what you're requesting).

The Rule Engine will reply with the following:

```json
{ "from": 10, "type": "publish", "serviceId": 1, "count": 0, "expression": "(data:6:switch:0 != prev:6:switch:0)", "message": { "serviceId": 5 } }
```

Or with something like `{ "from": 10, "type": "err", "serviceId": 1, "dataType": "count" }` if there was no rule with ID 0.  Basically it would say "I didn't like your value of `"count"`".

### Wipe the rule storage

```json
{ "from": 10, "type": "set", "serviceId": 1`, "count": 0 }
```

(Note that in the current implementation, due to how tight an Arduino's memories are, this drops the rule 0 and all other rules saved after it.  Also there's no way to modify a rule other then wiping the rule storage clean and recreating.)

## Bluetooth Low-energy examples

While the Sensorino protocol knows nothing about Bluetooth, the [Sensorino-smarthome server](https://github.com/Sensorino/sensorino-smarthome) can talk to a limited number of Bluetooth Low-Energy devices.  The server uses a slightly extended version of the Sensorino protocol in which a node address doesn't need to be a number.  If a message is addressed at a Bluetooth address, it'll be sent to that device.  It's being extended with support for more radio technologies beyond Sensorino and BT Low-Energy.

Note that these devices, unlike Sensorino nodes, don't have a service 1 -- the Rule Engine service.

### Make a Yeelight "smart lightbulb" glow red

Send the Yeelight Blue lightbulb at address 78:A5:04:77:BD:7F a new colour value: maximum red, no green or blue and 100% intensity:
```json
{ "to": "78:A5:04:77:BD:7F", "type": "set", "serviceId": 45, "colorComponent": [ 255, 0, 0, 100 ] }
```

The service ID and channel types will have been discovered the usual way.

### Turn a Yeelight "smart lightbulb" off

```json
{ "to": "78:A5:04:77:BD:7F", "type": "set", "serviceId": 45, "colorComponent": [ 0, 0, 0, 0 ] }
```

### Receive temperature, pressue and humidity from a TI SensorTag

A [Texas Instruments SensorTag](http://www.ti.com/sensortag) will keep sending us a bunch of messages like the following periodically while it is connected:

```json
{ "from": "BC:6A:29:AB:5B:FF", "type": "publish", "serviceId": 45, "temperature": [ 18.928920211226, 23.15625 ] }
{ "from": "BC:6A:29:AB:5B:FF", "type": "publish", "serviceId": 89, "pressure": 95206.1045, "temperature": 22.887 }
{ "from": "BC:6A:29:AB:5B:FF", "type": "publish", "serviceId": 67, "relativeHumidity": 46.597, "temperature": 23.092384 }
```

The different temperatures are internal temperatures of different chips except the one in the first message which is from the directional non-contact IR thermometer.

## Sending and receiving messages

In the [Sensorino-smarthome server](https://github.com/Sensorino/sensorino-smarthome) you can spy on the messages sent and received by the server in the Console panel in your web browser.  You can also type messages into the field at the bottom of the page to send them out.

You can also just connect a Sensorino Base node to a computer and open the serial port in any terminal emulator and do the same thing.  For example if the Base is on a serial-to-USB adapter on Linux run `picocom -b 115200 /dev/ttyUSB0` or `screen /dev/ttyUSB0 115200`.