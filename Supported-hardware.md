# This page has been deprecated in favour of the new wiki, you can find it's equivalent [here](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/wiki/LED-Strip-configuration#strip-type)

The plugin is backed by the [rpi_ws281x](https://github.com/rpi-ws281x/rpi-ws281x-python) Python library, for controlling the LED Strips. Currently supported strips are:

* WS2811 (inc. B variants)
* WS2812 (inc. B variants)
* SK6812 RGB
* SK6812 RGBW - note that only the RGB space is used, for now.


Currently, all strip types available in the rpi_ws281x library are implemented. You can see these types in [this section of the library](https://github.com/rpi-ws281x/rpi-ws281x-python/blob/4d3f84cea005093e22e0d48c46e19edd22a23a29/library/rpi_ws281x.py#L73-L88)

If you would like support for further strip types, then the plugin would need to make use of a different library. If you find a promising candidate please open an issue and volunteer to test it, as I can't own every type of strip!