## Network overview

The Sensorino network is mostly a star-topology network, it has one server at the center and most communication originates or is addressed at the server.  The peripheral nodes are identified by their addresses and are homogeneous from the server's point of view.  Actual network routing may be organised in different ways as supported by the RadioHead library, if needed.

Supported peripheral nodes are Arduino-compatible boards running the Sensorino firmware -- an Arduino sketch based on the Sensorino library (or compatible).  Their task is to expose the sensors and actuators connected to them to the Server through the network.  They are called the Sensorino _remote nodes_.  In addition they can execute simple automation rules if such rules have been uploaded by the server.

The supported radio technology is that of the cheap [[nRF24L01]]+ modules.  Each remote node has one such module connected directly to its SPI and GPIO signals.  The server typically uses its serial port to talk to an Arduino-compatible board with an nRF24L01+ module, similar to the peripheral nodes except for the lack of sensors or actuators.  That board is called the _Base node_.  There may be another computer between the server and the Base node, which if present is called a _gateway_.  All such a node does is forward the communication between its serial port and the server over the Internet or a local TCP/IP network.

![Sensorino hardware diagram](https://rawgit.com/Sensorino/Sensorino/master/doc/diagram-hardware.0.svg)

_Sensorino hardware diagram_

The server is a relatively powerful machine compared to the Arduino-compatible nodes.  It doesn't need to be very powerful by today's standards though, cheap Linux-capable routers such as the TP-Link TL-WR703N and development boards such as the Raspberry Pi are enough to run the server software.  The server may integrate with other radio technologies and sensor networks and provide a unified interface to all of them.

Sensorino node addresses are one byte long currently, this is quite easy to change though.  Address 0 is reserved for the Base node.

### Addressable entities

There's no concept of sensors and actuators as one logical sensor can produce data in multiple physical dimensions such as geometrical axes (XYZ) or colour components (RGB), and at the same time multiple sensors or actuators can act as one entity over the electrical interface and need one driver.  Instead each measured or actuated dimension is a data channel of a primitive type and multiple channels may be grouped into Services.  Typically a Service groups the channels exposed by one software driver.  Each channel is either a sensor or an actuator channel.  The difference is that sensor channels are read-only and may publish new values when a change is detected.  An actuator channel's value is the value with which an actuator is driven and such channel does not publish its value except on request from the server.

From the server point's of view there's a three-level hierarchy with data channels at its leaf level.  Services are at the second level and nodes are at the first level.

A Service's address is composed of the node address and a service ID which is an integer.  Currently two service identifiers are reserved for special services: 0 for the Service Manager and 1 for the Rule Engine.

In the address scheme channels within a Service are grouped by their Data Type.  Thus a channel's address has four parts: the node address, the service ID, the data type and the channel number within that type.

In many scenarios the full tree of addressable entities is known and a channel's address may be shortened to just the Service address or Service address and Data Type if that is unambiguous.

### Communication

The server software is connected to one or more Base nodes or gateways and through them listens to messsages emitted by remote nodes and can send messages to them.  The [[Sensorino protocol]] is used in this communication.  Between the server and the Base(s) messages are exchanged in the [JSON](https://en.wikipedia.org/wiki/JSON)-based text notation that is relatively human-readable.  The Base translates these messages to an equivalent [[binary notation|Over-the-Air message encoding]] which is then encapsulated by the nRF24L01+ chip and the optional RadioHead library, and sent over-the-air.  The nodes work with the binary notation internally.  Messages received by the Base over radio are translated back to the text form.

Incoming messages contain the sender's node address.  Either on an incoming message from a new node or on user's request the server will perform discovery on the new node.  Through the [[Sensorino protocol]] it'll scan the node for Services and the Services for their characteristics, and then expose them through the User Interface in graphical form.

## Sensorino Software overview

On the software side the following general diagram illustrates how different entities work with each other to create a sensor-network.

![Sensorino software diagram](https://rawgit.com/Sensorino/Sensorino/master/doc/diagram-software.0.svg)

_Sensorino software overview_

