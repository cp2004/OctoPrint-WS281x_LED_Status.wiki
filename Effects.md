Here are all of the available effects that you can select in the plugin, with fancy visualisations!

## Effect Options
Standard options available for all effects
* Effect: One of the effects detailed below
* Colour: Selected colour for the effect
* Delay: Time between frame of the effect in milliseconds.

## Available effects

### Solid Colour
Sets all LEDs to one colour, forever.
![Solid Colour effect](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/solid_colour.gif)

### Colour Wipe
Wipes colour across the strip pixel by pixel, then clears it pixel by pixel.
![Colour Wipe effect](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/color_wipe.gif)

### Colour Wipe V2
Wipes colour pixel by pixel, as above, but to clear it turns around and heads backwards
![Colour Wipe 2 effect](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/color_wipe_2.gif)

### Pulse
Fades brightness up and down. Looks better in real life than the visualisation below!
![Pulse effect](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/pulse.gif)

### Bounce
Sends a pulse of light bouncing from one side of your strip to the other
![Bounce effect](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/bounce.gif)

### Solo Bounce
Sends just a single pixel from one side to the other, bouncing about
![Solo Bounce effect](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/solo_bounce.gif)

### Rainbow
Cycles all the LEDs through the rainbow
![Rainbow effect](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/rainbow.gif)

### Rainbow Cycle
Rainbow that cycles across the rainbow, so a full rainbow is across the whole strip at once
![Rainbow Cycle effect](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/rainbow_cycle.gif)

### Crossover
Two pixels bouncing in opposite directions, crossing over
![Crossover effect](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/crossover.gif)


### Blink
LEDs on, LEDs off. LEDs on, LEDs off.
![Blink effect](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/blink.gif)

### Random
Sets all LEDs to a random colour, then changes a random pixel, to a new random colour
![Random effect](https://github.com/cp2004/OctoPrint-WS281x_LED_Status/blob/master/assets/random.gif)

### Bouncy Balls
A physics based effect, simulating 2 balls bouncing up and down. Looks great on longer strips (and shorter ones too...).

Unfortunately creating the simulation for this effect didn't work, so is unavailable for now. Sorry!

---

Simulations created with TinkerCAD's circuits options. I translated my plugin's python code for running the effects into an Arduino sketch (C++) then recorded each effect.