I've tried to make the plugin as easy to setup as possible, and while it was already easy with this guide its even easier!

**It boils down to 4 quick steps:**
* Install the plugin
* Wire your LEDs to your Raspberry Pi
* Setup SPI on your Pi
* Configure the LED strip in the plugin.

It may sound intimidating, but its easy, I assure you!

### Installation

Install via OctoPrint's bundled [Plugin Manager](https://docs.octoprint.org/en/master/bundledplugins/pluginmanager.html)
or manually using this URL:

    https://github.com/cp2004/OctoPrint-WS281x_LED_Status/releases/latest/download/release.zip

Once you have installed and enabled the plugin, OctoPrint will prompt you to restart the server. Once it is back up, please note **you may have to refresh the page in order for the wizard dialog to show up.**

### Wiring
Please see the sub-page [Wiring your LEDs](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/wiki/Wiring-your-LEDs) for details of wiring LEDs to your Pi.

### SPI Setup
There is a wizard on load of the plugin (if necessary) to configure the underlying OS of your Raspberry Pi. This only needs to be done once, and all you'll need to do is type in your password and press a few buttons.
[See more about this here](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/wiki/SPI-Setup)

### LED Strip configuration
The final step. All that's left now is for you to select the right strip type, and enter your number of LEDs, and off we go! You can read more about these steps in the [LED Configuration](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/wiki/LED-Strip-configuration) sup-page.

### Support my work on the plugin!
Well, not a mandatory step. If you think the effort I have put in to creating this plugin in my free time was worth it, feel free to [support it's development](https://github.com/sponsors/cp2004) through Github Sponsors. Thank you for your support!