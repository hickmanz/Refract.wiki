# Parameter Sweeps and Render Picture

## Parameter sweeps

A **parameter sweep** repeats the simulation for several values of one parameter, for example TiO2 loading from 0.02 to 0.3 %, and plots efficiency, uniformity and colour against it. **Your setup is not changed.**

Use it to find the right diffuser loading without running each case by hand.

### Set up a sweep

Open the **Run** tab and scroll to **Parameter sweep**.

![The Run tab with the Parameter sweep section](images/run-and-sweep.png)

1. **Part**: choose the diffusing part, for example *Light Pipe:1*.
2. **Parameter**: choose what to vary:
   - *TiO₂ loading (wt %)*
   - *TiO₂ particle diameter (µm)*
   - *Scattering coefficient (1/mm)*
3. **From**, **To** and **Steps**: the range and the number of values.
4. **Spacing**: *logarithmic* spreads the values evenly in ratio (good for loading, which spans orders of magnitude) and *linear* spreads them evenly in size.
5. Check the line below the form. It lists the values and the work, for example *Values: 0.002, 0.00502, 0.0126, 0.0317, 0.0796, 0.2. 6 runs of 100,000 rays per channel.*
6. **Rays per channel**: 50,000 to 5,000,000. The sweep runs one simulation per value, so keep this modest.
7. Click **Run sweep**.

### Read the sweep

The sweep appears on the **Results** tab under **Parameter sweeps**. Its rows fill in as each run finishes.

![A TiO2 loading sweep](images/sweep-result.png)

- **Efficiency and uniformity** against the parameter.
- **Colour spread (max Δu′v′)** against the parameter.
- A table with **Efficiency**, **Min/max**, **Hotspots** and **Δu′v′** for each value.

In this sample, efficiency drops steadily as TiO2 loading rises (from 53.6 % at 0.002 wt % to 13.6 % at 0.2 wt %), while uniformity peaks near 0.03 wt % and then falls again. That is the typical trade-off: a diffuser evens out the light but costs efficiency.

Each value is a full run that is saved with the project. The runs also appear in the project **Overview** (see [Comparing Runs](Comparing-Runs)). The bin icon on the sweep deletes it.

Sweep runs use few rays, so judge the **trend**. When you have picked a value, confirm it with a converged run.

## Render picture

**Render picture** makes a picture of the exit surface, as a camera in a room would see it. It uses the Mitsuba 3 renderer. It uses your NVIDIA graphics card when one works, and falls back to the processor otherwise.

It is in the results of a run, at the bottom of the panel, under **Picture of the Exit surface (Mitsuba 3)**.

![The Render picture controls](images/render-picture-panel.png)

| Setting | What it does |
|---|---|
| **Method** | *From this simulation (fast, smooth)* draws the exit surface straight from the simulated map. *Full light transport in Mitsuba (slow, noisy)* traces the light through the whole model again. |
| **Width** | The picture width, from 320 up to 3840 px. |
| **Samples** | How many samples per pixel. More samples are less grainy but slower. |
| **Turn**, **Tilt**, **Zoom** | The camera position. |
| **Exposure** | Brighter or darker picture, in EV. |
| **Room light** | The room light in lux. 0 lux is a dark room. The picture is exposed like a camera set for a white card in that light. |
| **neutral white balance** | A white-balance option for the picture. |

Click **Render picture** and wait for the picture to appear below the controls. The picture is for **how it looks**. The numbers on the results page always come from the simulation.

The exit surface is drawn as a matte (Lambertian) surface. The sides of the light pipe are shown dark. Receivers are drawn as matte surfaces too, with their apparent luminance toward the viewing direction.

For a live version while you edit, see the **Photoreal view** in [Live Preview](Live-Preview).

Mitsuba 3 is included only in installers built with the *Bundle Mitsuba 3* option. See [Installation and Updates](Installation-and-Updates).
