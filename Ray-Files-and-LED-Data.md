# Ray Files and LED Data

Refract describes each LED with a model in the **Library**: an emitting area, and one or more **channels** with their own flux, colour and light distribution. There are two ways to describe your own LED.

Built-in models can't be edited. To make your own, open **Library > LEDs**, select a built-in LED, and click **Duplicate to edit**. You can also click **New**. Click **Save** when you are done. The new LED then appears in the **Model** dropdown on the **LEDs** tab (see [LEDs and States](LEDs-and-States)).

## What an LED model contains

| Field | Meaning |
|---|---|
| **Name** | The name shown in lists. |
| **Emitting area (mm)** | *Point*, *Rectangle* (width × height) or *Disc* (diameter). |
| **Channel** | One emitter in the package, for example the blue die or the whole white LED. A white LED has one channel and an RGB LED has three, which you drive separately in **States**. Use **Add channel** for more. |
| **Flux (lm)** | The channel's light output. |
| **Colour (spectrum)** | *White LED by colour temperature* (give the CCT in K), *Single colour: peak wavelength and width* (peak in nm and FWHM in nm), or *Measured spectrum (table)* (lines of `wavelength nm, relative power`). |
| **Light source data** | *Datasheet: angular distribution* or *Measured ray set (text file)*. See below. |
| **Notes** | Free text. |

## Datasheet: angular distribution

With **Datasheet: angular distribution**, choose how the light spreads:

- **By half-intensity angle (datasheet viewing angle)**: enter the **half-intensity angle ±(°)**. A datasheet viewing angle of 120° is ±60° here.
- **Cosine power**: enter the **Exponent**. 1 is Lambertian (±60° at half intensity). Higher values give a narrower beam.
- **Polar table (angle, relative intensity)**: lines of `angle from axis in degrees, relative intensity`.

IES and LDT files hold an **intensity table**, not individual rays. Refract does not read them directly. Copy their values into a **polar table** instead.

## Measured ray set

If your LED supplier gives you a measured ray set, set **Light source data** to **Measured ray set (text file)** and click **Choose ray file** (or **Replace file**). After loading, Refract shows the number of rays, the source size, how much flux travels backwards (that part is ignored), and whether the file has a wavelength for each ray. A file without wavelengths uses the colour you set above.

### File format

A ray file is a plain **text file with one ray per line**:

```
x y z l m n flux [wavelength_nm]
```

| Column | Meaning |
|---|---|
| `x y z` | Where the ray starts, in **millimetres**, relative to the centre of the LED face. The **+z** axis is the emission axis. |
| `l m n` | The ray's direction, as direction cosines. |
| `flux` | The flux the ray carries. The channel's flux is the total of the forward rays. |
| `wavelength_nm` | Optional. The ray's wavelength in nanometres. |

Accepted file types are `.txt`, `.dat`, `.csv`, `.src` and `.ray`, as long as the content is this plain text.

### Binary and vendor formats

Binary and XML vendor formats (such as TM-25 and Zemax DAT or SRC) must first be exported to this plain text form with the tool that made them.

## Check the LED

After adding an LED to a design, run a quick look with only that LED on (a state such as *LED:1 only*) to see that it spreads light the way you expect. See [Running a Simulation](Running-a-Simulation).
