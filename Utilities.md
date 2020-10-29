## Useful Utilities

**Covers useful utilities that are included within the plugin to help you get setup and diagnose issues with your hardware.**

Provided for convenience, I make no claim that they are 100% accurate.

## LED Strip test

**Requires M150 intercept to be enabled & printer to be connected**

Press the 4 buttons to check that each segment of your LEDs are working. Useful if the colours are showing wrong, some LEDs don't work or anything hardware related. Each button sets that colour to maximum intensity, to isolate the individual colours.

## OS Configuration Test
The popup box will run a configuration test on your OS. For more details on what OS configuration it tests, please see the [SPI Setup page](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/wiki/SPI-Setup)

## Power Calculation

Calculates the approximate power consumption of the LED strip. Useful to work out if your power supply is up-to-the task. 

The nominal value included by default is 40mA, since this is what I have found to be most common. Brighter LEDs take more power, so adjust to what you think is right.