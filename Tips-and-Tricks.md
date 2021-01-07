### Assorted guides of how to setup this plugin for additional functions, tips and tricks and more!
**This page is always evolving, if you have anything you want to add to it let me know!**

## Timelapse Flash
**Using WS281x LEDs to create a flash for a timelapse**

By using the power of [@ commands](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/wiki/Features#host--commands) it is very easy to make your LEDs react to other plugins that use GCODE scripts. For example, to make the LEDs flash for the timelapse, to light it up, you can use the following settings:

* Enable **'Torch mode is a toggle'** in the WS281x LED Status settings, and set the torch effect to solid colour & bright white (and colour will do, but white is the most common!)
* OctoLapse:
  * Custom Camera Gcode Scripts - **before snapshot**:
    ```
    @WS_LIGHTSON
    @WS_TORCH_ON
    ```
  * **After snapshot**:
    ```
    @WS_TORCH_OFF
    @WS_LIGHTOFF
    ```
That's it. Here is picture of the settings mentioned, provided by a user. Enter the above commands in the OctoLapse settings shown:

![OctoLapse settings](https://cdn.discordapp.com/attachments/704958479709765736/779374130456821790/unknown.png)