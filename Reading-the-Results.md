# Reading the Results

Open the **Results** tab and click a finished run. The results appear in a panel over the 3D view.

![Results of a converged 10 million ray run](images/results-overview.png)

## Controls at the top

| Control | What it does |
|---|---|
| **State** | Which LED state to look at: *All LEDs on*, *LED:1 only*, and so on. All states come from the same run. |
| **Quantity** | *Luminance (viewing cone)* is the brightness you see inside the viewing cone, in cd/m². *Exitance (all directions)* is the light leaving in all directions. For a receiver you choose between apparent luminance and illuminance. |
| **View cone** | A slider that changes the viewing cone after the run, within about ±15° of the cone it was traced with, without tracing again. **reset** returns to the traced cone. Colour comes from the traced cone only. |
| **Smoothing** | Smooths the drawn maps and the statistics: *none* (raw pixels), *1 px*, *2 px* or *3 px*. |
| **Hotspot ≥** | How far above average a local peak must be to count as a hotspot: 1.1×, 1.25×, 1.5× or 2× average. |
| **log scale** | Draws the map on a logarithmic colour scale, to see dim areas. |
| **Compare** | Put this run next to another. See [Comparing Runs](Comparing-Runs). |
| **Export** | Downloads a zip with the images, metrics and results. |
| **Look at the 3D view** | Closes the panel to show the map on the model. See [Using the 3D View](Using-the-3D-View). |

## The key numbers

| Number | Meaning |
|---|---|
| **Efficiency** | The share of the LED light that leaves through the exit surface. For example *27.4 % (13.71 lm out of 50.00 lm emitted)*. |
| **Average luminance** | Mean brightness of the exit surface in cd/m², with the maximum and minimum below. |
| **Uniformity (min / max)** | Dimmest pixel divided by brightest. Below it you see *min/avg* and **CV** (the variation across the surface). Higher is more even. |
| **Hotspots** | How many local peaks are above the threshold, and how strong the worst one is (for example *1.7× average*). |
| **Colour (average)** | Colour temperature in kelvin, the chromaticity (x, y), and the largest colour difference across the surface (**max Δu′v′**). About 0.005 or less is hard to see side by side. |

## Map noise: is the map smooth enough?

Refract traces a finite number of rays, so every map has some randomness. The **Map noise** line tells you how much:

> Map noise 31 % per pixel (worst 10 %: 40 %, target 5.0 %). Too noisy to judge shading or hotspots by eye. For 5.0 %: about 7.7 M rays per channel or a map resolution of 38 px.

- A map is judged **converged at 5 % or less**.
- Above that, **speckle on the map is noise, not light**. Don't draw conclusions from it, and don't chase hotspots that may not exist.
- The message tells you how many rays, or how coarse a map resolution, would reach 5 %.

![A noisy 200,000 ray quick look](images/results-noisy.png)

The picture above is a quick look. The scattered speckle disappears in the converged run at the top of this page (map noise 4.5 %, shown with a tick). Both runs are the same design.

The headline numbers (efficiency, average luminance) are much less sensitive to noise than the map. Here the quick look gave 27.4 % efficiency and the converged run 27.5 %. Uniformity, minimum and hotspots are the numbers that need a converged map: the quick look reported 26 % uniformity and the converged run 37 %.

## The luminance map

The coloured strip is the exit surface. Colours go from dark blue (no light) to red (brightest), with the scale on the right. The circled marks are hotspots, labelled with how far above average they are.

- **Drag on the map** to look at a region only. **Double-click** to reset. Statistics use the whole exit surface.
- The small red and green arrows at the corner of the map show its layout: red points to the right, green to the top. The 3D view shows the same arrows on the model.

## More under the map

Scroll down for:

- **Light path analysis**: why the map looks as it does. See [Light Path Analysis](Light-Path-Analysis).
- **What it looks like (true colour)**: the surface as the eye would see it. The brightest 2 % is shown as white.
- **Colour difference Δu′v′ from the average**: where the colour changes across the surface.
- **Along the length (u)** and **Across the width (v)**: brightness profiles. Peaks and dips along the length show the LED spacing.
- **Light by angle from the surface normal**: how brightness falls off as you look from the side.
- **Colour variation (CIE 1976 u′ v′)**: a scatter of colour across the surface, with rings at Δu′v′ of 0.005 and 0.010.
- **Contribution of each LED**: one small map per LED, so you can see which LED makes which part of the pattern.
- **Where the light goes (share of emitted flux)**: a bar that splits the emitted light into what reached the exit surface, what each part absorbed, what **escaped** through other surfaces (for example open sides) and what leaked through holes in the mesh. Absorption in the light pipe is split into volume (material) and surface losses.
- **Parts in this simulation**: the material and finish each part had in this run, and how much light it absorbed. These are kept with the run. Editing the library afterwards does not change them.
- **Picture of the exit surface**: see [Parameter Sweeps and Render Picture](Parameter-Sweeps-and-Render-Picture).

## Tips

- Compare designs on **efficiency**, **uniformity** and **colour** together. A design that gains efficiency may lose evenness.
- Check the **Where the light goes** bar before changing the pipe. If most light is absorbed by the PCB or escapes at the ends, no diffuser change will fix it.
- Use *LED:n only* states to check how far each LED's light spreads.
