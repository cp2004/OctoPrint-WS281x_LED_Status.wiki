Here you can see details of all the available features in the plugin, what they do, how to use them, and their configuration options.

For many of these items below, they reference 'effects' - you can see all of the options for effects on the [effects page](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/wiki/Effects)
## Printing event tracking
At the core of the plugin is it's event reacting effects. The first feature to be created, and the most used!

The events that the plugin reacts to are:
* Printer connected - note that this may not be caught if you have 'auto connect on startup' enabled, as the connect can come before the plugin has initialised.
* Printer disconnected
* Print success
* Print paused
* Print failed
* Printing - note that this overrides the print progress effect if it is enabled.

## Progress tracking
The plugin can track the progress of different events too, and render this on the LEDs.

Each type can be turned on and off, as well as the progress bar colour and base colour can be configured. For temperature progress, there is also an extra option of the base temperature, where the progress bar will be shifted to 'zero' as that temperature. Recommended that this is set at room temperature.

### Printing Progress
Shows the same percentage progress that is shown on the progress bar of OctoPrint's web interface, on your LEDs for an easy update of how far through the print is.

### Heating Progress
Shows the progress of heating, from current temperature to target temperature. For this type there are a couple more options:
* Enable tracking tool heating - and which tool to track, as a zero-index. Don't change this from 0 if you have only one extruder!
* Enable tracking bed heating

### Cooling Progress
On print finish, the plugin can monitor the temperature of *either* your hotend or heated bed, and display how warm the printer is.

Extra configuration options for this feature are:
* Cooling threshold: The temperature to consider 'cool', where the tracking of progress is finished. **Do not set this below the temperature your printer cools to or this effect will never end!**


## M150 intercept

Plugin will intercept M150 commands, and display them on the LED strip. Commands should be formatted as below: -

`M150 [P<intensity>] [R<intensity>] [G<intensity>] [B<intensity>] [W<intensity>]`

**Parameters**
* `P`: Brightness, max 255. If not included, defaults to set brightness within plugin settings.
* `R`: Red intensity, max 255.
* `G`: Green intensity, max 255 (Can also be `U` for Marlin compatibility)
* `B`: Blue intensity, max 255
* `W`: White intensity, max 255. This parameter is ignored if any of `R`, `G` or `B` are included.

All of the parameters are optional, and can be included in any order. If an option is not included, its value is 0 - as a result ending an empty `M150` command turns the LEDs off. (This is **not recommended** as it means they come back on for the next effect. Please see [@ Commands](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/wiki/Configuration-options/_edit#-commands) below)

Examples:
```
M150 R255 G255  # Sets LEDs to yellow
M150 G238 B255  # Sets to light-ish blue
M150 W100       # Sets to white, at 100 intensity
M150 R255 P200  # Sets LEDs to red, at 200 brightness
```

## LED On/Off from navbar
A button in the navbar will turn the LEDs on and off, until it is switched back on. The button on the left is for on/off.

![navbar buttons](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/navbar_buttons.png)

## Host @ commands
*(From OctoPrint's documentation)*

> @ commands (also known as host commands elsewhere) are special commands you may include in GCODE files streamed through OctoPrint to your printer or send as part of GCODE scripts, through the Terminal Tab, the API or plugins. Contrary to other commands they will never be sent to the printer but instead trigger functions inside OctoPrint.

The plugin reacts to some different @ commands: 
* `@WS_LIGHTSON`: Turns lights on, same as pressing switch in navbar.
* `@WS_LIGHTSOFF`: Turns lights off.
* `@WS_TORCH`: Activates the torch mode, for timer mode
* `@WS_TORCH_ON`: Turn torch on, for toggle mode
* `@WS_TORCH_OFF`: Turn torch off, for toggle mode

These commands can be used in g-code scripts, or in custom controls in apps - see here for [instructions for OctoRemote](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/issues/6#issuecomment-668110507)

## Torch mode
You can select an effect that you can manually trigger from the navbar too, called 'torch' mode since it is recommended to light up the printer area. Configuration options are:
* Mode - Toggle or timed mode
* Effect, colour, delay - standard configuration for all other effects

* Time to last for: when pressed, how long will the effect last for. **Timed mode only**

 This effect runs for the time configured, then it goes back to the previous one. The torch button can be turned on and off via the settings interface.

![navbar buttons](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/navbar_buttons.png)