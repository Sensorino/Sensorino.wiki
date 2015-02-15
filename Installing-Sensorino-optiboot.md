A [special version of the optiboot Arduino bootloader](https://github.com/balrog-kun/optiboot) has been made for this project.  It allows, under some conditions, to upload a new Arduino sketch to a Sensorino remote node wirelessly.  This is important because these nodes may be mounted inside junction boxes and other inaccessible places.  They are actually _embedded_.

This supports only for Arduino-based nodes with the nRF24L01+ radio module as documented in [[Node setup (hardware)]].  Adding suport for other platforms would be a major project.

The steps below require using only two Arduino boards and 6 jumper cables.

### Electrical connection

Flashing a bootloader is slightly more involved than uploading normal Arduino programs / sketches.  Special devices called ISP programmers (and other types) are used for that.  If you have one, use it.  Here I'll describe temporarily repurposing a second Arduino board as an ISP programmer.  You can later switch the roles and use the board you flashed (A) in the first step as a programmer to flash the second Arduino (B).

The board to be flashed (A) doesn't need a connection to the computer.  The programmer board (B) will need to be connected through a USB cable or a Serial-to-USB adapter, just as you normally do to upload sketches.  Put the two boards side by side and make six connections from A to B:

| A | B |
|---|---|
| GND | GND |
| VCC | VCC |
| RST (PC6) | 10 (SS, PB2) |
| 11 (MOSI, PB3) | 11 (MOSI, PB3) |
| 12 (MISO, PB4) | 12 (MISO, PB4) |
| 13 (SCK, PB5) | 13 (SCK, PB5) |

[<img src="http://i.stack.imgur.com/oOtkU.png" alt="Arduino Pro Mini pinout diagram" width="48%" />](http://i.stack.imgur.com/oOtkU.png) [<img src="http://i.imgur.com/6GbPGDO.jpg" alt="Two Pro Mini clones wired for ISP flashing" width="48%" />](http://i.imgur.com/6GbPGDO.jpg)

### On the software side

To convert board B into an ISP programmer we'll program it with the ArduinoISP sketch found in Arduino examples.  Assuming board B is connected to the computer, start the Arduino IDE (must be version about 1.5.0 or later.. there was a bug in earlier versions' ArduinoISP), in the menu go to File > Examples > ArduinoISP and there it is.  Now just compile and upload it.

![Arduino IDE menu screenshot](http://i.imgur.com/mxsugZp.png)

Now we'll need to download and build the bootloader itself.  We'll use the Linux command line for that.  If you have Arduino installed, you should also have avr-gcc and avrdude which we use here.  You'll need git installed.  Refer to the [booatloader's README](https://github.com/balrog-kun/optiboot/blob/master/README.md) for specifics of the commands we use here.
```shell
$ git clone https://github.com/balrog-kun/optiboot.git
$ cd optiboot/bootloaders/optiboot
$ make atmega328 LED_START_FLASHES=0 RADIO_UART=1 FORCE_WATCHDOG=1 SUPPORT_EEPROM=1
```
If something fails you may be missing one of the packages needed, you can install them from your distribution's package manager (e.g. `apt-get install git avrdude gcc-avr`).

Now everything is ready and we can tell Arduino ISP to go on and flash _optiboot_atmega328.hex_ to board A (assuming board B is on port _/dev/ttyUSB0_ now):
```shell
$ avrdude -p atmega328p -P /dev/ttyUSB0 -c arduino -b 19200 -U flash:w:optiboot_atmega328.hex
```
This may fail sometimes and you may need a few re-attempts until it gets to 100% in the _"Writing"_ part.  This is the only important part, if it stops when _"Reading"_ don't worry.

The last step is to assign a radio address to the board.  The address is 3-bytes long and you'll need to know it when you want to remotely flash a new sketch.  Here we use ASCII `sl1` for the address (Slave 1) and write it into the board's EEPROM:
```shell
$ avrdude -p atmega328p -P /dev/ttyUSB0 -c arduino -b 19200 -U eeprom:w:0x73,0x6c,0x31:m
```

That's it.  You can remove all the jumper cables now.  You can still flash sketches to board A as before (with USB or serial) but you can also use the radio option now.  Note two things:
* The BAUD rate in optiboot is 115200 bps by default.  If your board (Arduino Duemilanove, etc.) was at 57600 you'll need to change this setting in the Arduino IDE.
* We enabled the watchdog in the bootloader -- your new sketches need to do watchdog resets in their main loops or the watchdog timer will conclude the sketch has locked up and will helpfully restart it.  See AVR documentation and tutorials [such as this one](https://tushev.org/articles/arduino/item/46-arduino-and-watchdog-timer) for more information on using the Watchdog.  You can also drop FORCE_WATCHDOG=1 in the command we used earlier to avoid this.

### Actually flashing sketches remotely

Instructions coming soon, for now see the [booatloader's README](https://github.com/balrog-kun/optiboot/blob/master/README.md) for instructions.

To accept flashing, a board needs to be in bootloader mode.  It goes into this mode automatically every time you reset an Arduino board, stays there for 1 second (configurable) and then leaves this mode and lets the sketch run.  This means you need to start flashing a sketch within 1 second from reset.  The question is: for the wireless flashing to be useful how do you reset a board remotely?

The idea is that the Sensorino sketch will be able to accept a special command at a any time and will reset the board.  At this time the Sensorino libraries do not provide any way to do that though.  It is easy to add.

The other way to do it, for power-line connected nodes, is to flip the home's main circuit breaker or the lighting circuit breaker for a moment.  This is of course an inconvenience but it's the 100% reliable method and I've been using it during my Sensorino use until now.