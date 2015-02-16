The Base node is what Sensorino server uses to send and receive message from remote nodes.  There's only one Base in a network and it's simpler to set up than remote nodes.

## Build it

A Base node is just an Arduino-compatible board with an [[nRF24L01]]+ radio so it is very similar to remote nodes without any sensors or actuators, or power supply.  Refer to the [[Node setup (hardware)]] instructions for wiring the radio module.

The Base may be powered directly from a USB port of the server to which it connects, if you're using a USB cable (for USB-capable Arduinos) or a USB-to-serial adapter.  If both the Arduino board and the server have a serial port you can take a shortcut and skip USB.  There's no point using a powered hub, the Base shouldn't need more than 50mA at any time.

You may also not need any enclosure for the Base node, it might just fit inside the enclosure of your server so just a blob of hot-glue should be enough.  A Pro Mini-clone-based Base node even fits inside the tiny TP-Link TL-WR703n router's enclosure for example (barely).

[<img alt="Radio module with pins broken out to Pro Mini layout and 5V to 3.3V diodes" src="http://i.imgur.com/tfIgl32.jpg" width="47%" />](http://i.imgur.com/tfIgl32.jpg)
[<img alt="Arduino Pro Mini clone with pin headers" src="http://i.imgur.com/9EflQN5.jpg" width="52%" />](http://i.imgur.com/9EflQN5.jpg)
[<img alt="Complete base" src="http://i.imgur.com/AdxQt1y.jpg" width="47%" />](http://i.imgur.com/AdxQt1y.jpg)
[<img alt="Complete base" src="http://i.imgur.com/GjFWNr1.jpg" width="52%" />](http://i.imgur.com/GjFWNr1.jpg)

_A quite messy but quick and compact build seen here_

Note however that the cheapest version of the nRF24L01+ module (PCB antenna) works with quite weak signals in the 2.4GHz frequency band, same as 2.4G Wi-Fi routers.  In my experience they can't be too close or the nRF24L01+ transmission success rate drops to near zero with the interferences.  Experiment with it before finalizing your setup.

# Program it

The Base software is also simpler than a remote node, there's basically nothing to configure.  The _Base_ library inside Sensorino repositories leaves you the freedom to run additional tasks on the Base but it's difficult to think of any such tasks...

See the [[Node services setup]] page for library installation instructions.  Then just open the _sketch0.ino_ example sketch (the only example) in the _Base_ library, compile it and upload to the node.

![Base sketch0.ino in Arduino IDE screenshot](http://i.imgur.com/qaoPNAz.png)

Unlike the remote node firmware, the Base uses polling instead of interrupts because the server, to which it is connected, is likely a much more power-hungry machine and powering the Base is not a concern.