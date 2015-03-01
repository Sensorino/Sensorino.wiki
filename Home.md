Sensorino is an opensource toolkit for building small-scale wireless sensor networks, home automation setups, IoT solutions, etc.  It stands out for a few things:

* On budget.  If you want to use DIY Arduino-based nodes you can go below $5 per node -- this includes a tiny Arduino clone, a radio module for it and the power supply (battery or an AC to 5V DC adatper).  This is our [[default supported platform|Node setup (hardware)]] but you can also build your setup with Linux-capable devkits, routers or off-the-shelf "smart" appliances.
* Easy software setup.  Once you're done with the wiring, run a command or two and you have a good-looking 
web GUI to monitor and control your home.  No need for cloud, writing new user interfaces, plugins, etc.
* Lightweight and small -- [run the server](https://github.com/Sensorino/sensorino-smarthome/wiki) on a tiny, power-efficient router.  A remote node can also be quite small.
* Local and global rule engines -- simple automation can be configured remotely but executed directly on an Arduino-based node if it only concerns sensors and actuators connected to this specific node, making important tasks independent of the sometimes unreliable radio communication.

![Sensorino hardware diagram](https://rawgit.com/Sensorino/Sensorino/master/doc/diagram-hardware.0.svg)

Other features:
* Times from user input in the UI to action on the remote node on the order of 20ms, assuming fast network connection.
* Wireless sketch flashing support.
* Maker oriented.

The easiest and smallest examples of a Sensorino network include temperature/humidity/moisture monitoring setups, and connecting home lighting and wall switches to the Internet while keeping their old functionality independent of radio comms.

This wiki is mainly dedicated to working with the Arduino-based nodes.  The server is where other Radio Access Technologies get integrated into a seamless single sensor network experience.  Our curent server implementation is called Sensorino-Smarthome and it is being [documented in its respective github wiki](https://github.com/Sensorino/sensorino-smarthome/wiki) which is tightly interlinked with this wiki.

## HOWTO

Documentation work-in-progress.

Sensorino setup steps:

1. [[Node setup (hardware)]] instructions.
1. _Optional_: [[Installing Sensorino optiboot]] instructions for enabling remote sketch uploads.
1. [[Node services setup]] in the Arduino IDE.
1. [[Base setup]] instructions.  Then follow with the Server setup below.

* Sensorino [[home lighting with relays and switches|Lighting with relays]] tips.
* [Sensorino wireless home lighting with Arduino](http://www.instructables.com/id/Sensorino-wireless-home-lighting-with-Arduino/) at instructables.com.
* [Hackaday.io project page](http://hackaday.io/project/4210-sensorino) - instructions to be added.
* [[Useful commands]].

Server setup:

* [Sensorino smart-home](https://github.com/Sensorino/sensorino-smarthome/wiki) server setup.

See also the [project's README](https://github.com/Sensorino/Sensorino/blob/master/README.md)

## Architecture

[[Network and software architecture|Sensorino Architecture]].

[[Sensorino Protocol]] and [[Example Messages]].

Arduino [[Service API]].

## Contact

sensorino@googlegroups.com is the open mailing list for the project. You can also submit specific feedback through the github Issues for each specific subproject.