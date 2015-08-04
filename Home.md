Welcome to the Heatpump_IRremote_nodemcu wiki!

I assume you know your way around git, github, can establish a serial session in a terminal and can do basic electronic stuff. If you are not sure use the google-brain-extension thing to help

# Hardware setup
## ESP8266
We are using version 12 of this module here due to the greater number of I/O options
### Flashing nodemcu firmware

1. Get software environment sorted for flashing
1. Get the firmware
1. Connect the ESP chip to a serial port and in firmware flashing mode

**The software**

I use linux (generally) so can't use the fancy GUI for flashing, but never fear this problem has been solved buy the good folk over at [esptool](https://github.com/themadinventor/esptool.git) - head along to their page for documentation about how to do this, but first download your image of nodemcu.

**The firmware**

You can get a custom build or the all-built firmware from the nodemcu [github page](https://github.com/nodemcu/)
* [Custom build](http://frightanic.com/nodemcu-custom-build/)
* [NodeMCU latest releases](https://github.com/nodemcu/nodemcu-firmware/releases/) - you'll be wanting a non-dev either float or integer version if you want it to work out of the box

**Connect the pins**

For flashing firmware:
* VCC/CH_PD/GPIO2 -> 3.3v
* GPIO15/GPIO0/GND -> ground
* TX-> RX and TX -> RX

cd into the esptool directory and run something like:
sudo python esptool.py --port /dev/ttyUSB0  write_flash 0x00000 The_Path_To_The_NodeMCU_Firmware.bin

For normal operation make sure GPIO0 is floating

### Flashing lua files

Then we need to 'install' the lua files onto the chip. The most convenient way I have found to do this is by doing the following
1. Set up the esp chip in normal operation mode
1. Ensure you aren't connected to a serial session
1. Flash files one at a time using [luatool](https://github.com/4refr0nt/luatool)

## Arduino
See the most excellent circuit diagram in the readme on the front page for how to connect the arduino to the esp module (take that fritzing). The arduino is needed to provide the precise timing for IR signal generation.

## Parts list
* Arduino nano
* ESP8266 v12 with breakout board (converts 2mm pitch to 2.54mm pitch - americans and imperial measurements are a pain in the ass, what more can I say?)
* Mini-B USB breakout board (to get power to this sucker)
* Some form of 5v (at least 1A) power supply for the mini-b usb connection
* LM1117T-3.3 to drop that 5V down to 3.3V - 5V is fatal to ESP8266 modules
* DS18B20 for digital temp measurement
* some headers and jumpers if you want to be able to re-flash the esp with nodemcu firmware at some point
* Some form of FTDI or similar serial breakout. Can use an HC-06 bluetooth serial adaptor if you have bluetooth on your PC
* 1000microF capacitor
* 100micorF capacitor
* some resistors (RTFM)
* a TSAL6100 emitter (narrow range so point it right)
* a 2N2222 transistor
* some perfboard

# Software
It may not be obvious, but you will have to configure this to suit your purposes as well as installing something to interface with the built up piece of hardware. Essentially it subscribes to a MQTT service (in this case mosquitto) and I interact with that using [openHab](https://github.com/openhab) because it provides a web based ui, android and iOS ui

## Site specific configuration
You'll need to insert
* Your SSID and password for WIFI in the init.lua file
* Your broker ip or URL (yes, this little thing does DNS) in sub.lua
* Modify topics in poll.lua and sub.lua to make sense for you and your openhab config. See [the MQTT stuff](https://github.com/nodemcu/nodemcu-firmware/wiki/nodemcu_api_en#mqttclient)

# A note about heatpumps

Heatpumps suck. I can't easily test their state (except looking for rising temperature) so you don't know wheter to turn them on or off, or if you IR signal even made it to the unit, as anyone with a heatpump can attest to - the button sometimes needs to be pressed more than once on the remote. Some good people have done some work reverse engineering the IR pulses generated - search the net for your model. If you can't find a reverse engineered library for your model that you can make an arduino sketch out of then reverse engineer it yourself, or just grab some raw ir code and send that see the [panasonic_raw](https://github.com/marcass/Heatpump_IRremote_nodemcu/tree/master/panasonic_raw/panasonic_raw_send) sketch example.

To harvest have a look at
* [long signal sketch](https://github.com/marcass/Heatpump_IRremote_nodemcu/tree/master/long_signal)
* build yourself an IR receiver circuit with arduino
* and point the remote at it in a dark room so you can copy and past the signal sent.
* You'll need to remove the leading "-" symbols (i think) before it is useful code