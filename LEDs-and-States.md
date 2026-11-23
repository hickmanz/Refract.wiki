# LEDs and States

## LEDs

Open the **LEDs** tab. Each LED emits from one face of an LED part in your CAD, using a library model that carries the LED's spectrum and angular pattern from its datasheet.

![The LEDs tab](images/leds-tab.png)

### Add LEDs

If **Auto-setup** found your LEDs, they are already listed. To add LEDs yourself:

1. Pick a **Model** from the dropdown at the top. This is the model new LEDs will use.
2. Click **Pick faces to add LEDs**.
3. In the 3D view, click the **emitting face** of each LED, once per LED. Orange squares in the 3D view mark the LEDs.
4. Click the button again to finish.

### Edit an LED

Each LED has its own card:

| Control | What it does |
|---|---|
| Tick box | Include or exclude this LED from the simulation. |
| Name field | Rename the LED. |
| Copy icon | Duplicate the LED. |
| Bin icon | Remove the LED. |
| **Model** | The LED model (spectrum, angular pattern, flux). |
| **Scale** | Multiplies the LED's flux. Use 0.5 for half brightness, 1 for the datasheet value. |
| **flip** | Turns the emission direction around, if the LED points into the wrong side of the face. |
| **Re-pick face** | Move the LED to another face. |

Under each card you see the model's number of colour channels and flux, for example *1 channel · 10.0 lm*. The tab also shows the total number of LEDs and the total flux.

### LED models

The built-in LED models include generic white LEDs (several beam angles and colour temperatures), a generic amber LED, a generic RGB LED, and a few named parts. Open **Library > LEDs** to see them. You can duplicate one to make your own or add a measured ray list. See [Ray Files and LED Data](Ray-Files-and-LED-Data).

An RGB LED has three channels (red, green and blue) that you can drive separately with states.

## States

A **state** says how hard each LED channel is driven, from 0 (off) to 1 (full). Open the **States** tab.

![The States tab](images/states-tab.png)

Every channel is simulated **once** per run, so states cost nothing extra. You can look at any state afterwards, in the **State** dropdown of the results. Use states for:

- **Single-LED checks**: *LED:1 only* shows what one LED does on its own.
- **Colour mixing**: set R, G and B levels on an RGB LED.
- **Dimmed versions**: drive everything at 0.5, for example.

Auto-setup creates *All LEDs on* and one *LED:n only* state per LED.

For each state:

- The text box is its name. The bin icon deletes it.
- The line under the name summarises the drive, for example *5 channels all on*. Click the arrow to open each channel and set its level.
- **All 1** and **All 0** set every channel to full or off.

If you add or remove LEDs later, use **Adapt setup** in the top bar to regenerate the "LED n only" states. See [Projects, Designs and Variants](Projects-Designs-and-Variants).
