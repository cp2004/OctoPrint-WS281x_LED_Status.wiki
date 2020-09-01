# This page has been deprecated in favour of the new wiki, you can find it's equivalent [here](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/wiki/Wiring-your-LEDs)

The most important part of the setup! Getting your LEDs connected.

I recommend this guide from Adafruit, [Raspberry Pi Wiring](https://learn.adafruit.com/neopixels-on-raspberry-pi/raspberry-pi-wiring) to get you setup.

**Some important things to consider when connecting the LEDs:**
* **Make sure they get enough power!** I don't recommend powering more than a couple LEDs directly from the Pi, as this can cause power issues that can cause all sorts of problems from connection to printer to WiFi issues. Best to get an external power supply rated for 5V and power the LEDs separately
* **3.3V vs 5V logic**: WS281x strips take a 5V signal input, however the Raspberry Pi can only output 3.3V. I have seen some success using 3.3V signal however this will heavily depend on your strips. To get to a 5V signal, I use a logic level shifter as outlined in the Adafruit guide above.
* **Connect the LEDs to GPIO 10!** OctoPrint can not be run as root, so you must complete the SPI setup wizard and have your LEDs connected to GPIO 10 (Physical Pin 19). See the [Raspberry Pi Pinout](https://pinout.xyz/pinout/pin19_gpio10) for details of how to find it.