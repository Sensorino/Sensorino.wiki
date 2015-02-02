Sensorino is a toolkit for building small-scale wireless sensor networks, home automation setups, IoT solutions, etc.  It stands out for a few things:

* On budget.  If you want to use DIY Arduino-based nodes you can go below $5 per node -- this includes a tiny Arduino clone, a radio module for it and the power supply (battery or 110/220V AC to 5V DC adatper).  This is our default supported platform but you can also build your setup with Linux-capable devkits, routers or off-the-shelf "smart" appliances.
* Easy software setup.  Once you're done with the wiring, run a command or two and you have a good-looking web GUI to monitor and control your home.
* Lightweight and small -- run the server on a tiny, power-efficient router.  A remote node can also be quite small.

This wiki is mainly dedicated to working with the Arduino-based nodes.  The server is where other Radio Access Technologies get integrated into a seamless single sensor network experience.  Our curent server implementation is called Sensorino-Smarthome and it is being [documented in its respective github wiki](https://github.com/Sensorino/sensorino-smarthome/wiki) which is tightly interlinked with this wiki.

![Sensorino hardware diagram](https://rawgit.com/Sensorino/Sensorino/master/doc/diagram-hardware.0.svg)

## HOWTO

Documentation work-in-progress.

TODO: [[Node setup]] instructions.

TODO: [[Base setup]] instructions.

TODO: "Arduino-based home lighting with Sensorino" at instructables.com.

TODO: Hackaday.io project page?

Server setup:

[Sensorino smart-home](https://github.com/Sensorino/sensorino-smarthome/wiki) server setup.

## Architecture

[[Network and software architecture|Sensorino Architecture]].

[[Sensorino Protocol]] and [[Example Messages]].

## Contact

sensorino@googlegroups.com is the open mailing list for the project. You can also submit specific feedback through the github Issues for each specific subproject.