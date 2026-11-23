# Glossary

| Term | Meaning |
|---|---|
| **Absorbs** | The share of the emitted light that a surface or material soaks up as heat instead of reflecting or passing it on. |
| **Auto-setup** | The top-bar button that suggests materials, LEDs, the exit surface and states from your CAD. |
| **Channel** | One emitter inside an LED package. A white LED has one channel. An RGB LED has three. |
| **CCT** | Correlated colour temperature, in kelvin (K). Lower is warmer (more orange), higher is cooler (more blue). |
| **Converged** | A map with map noise at or below 5 %. Its patterns are real light, not noise. |
| **CV** | Coefficient of variation: the spread of brightness across the exit surface relative to its average. Lower is more even. |
| **Design** | A distinct concept inside a project, such as "Baseline" or "Dome reflector". It holds one or more variants. |
| **Δu′v′ (Delta u′v′)** | A measure of colour difference between two points. About 0.005 or less is hard to see side by side. |
| **Efficiency** | The share of the LED's emitted light that leaves through the exit surface. |
| **Escaped** | Light that left the model through a surface that is not the exit surface, for example the open sides. |
| **Exit surface** | The face of the light pipe where brightness, uniformity and colour are measured. |
| **Exitance** | The light leaving a surface per unit of area, summed over all directions. Luminance is the same light counted only inside the viewing cone. |
| **Finish** | How a surface is textured (polished, VDI, Mold-Tech). It sets the roughness. |
| **Fresnel reflection** | The reflection that happens at any boundary between two materials, such as air and plastic. |
| **Hotspot** | A local peak in brightness that is a set amount above the average (**Hotspot ≥** in the results). |
| **LED state** | A setting that says how hard each LED channel is driven, from 0 to 1. |
| **Luminance** | How bright a surface looks from one direction, in cd/m². Refract measures it inside the viewing cone. |
| **Lumen (lm)** | A unit of light flux. The LEDs emit lumens and the exit surface passes on a share. |
| **Map noise** | How uneven the luminance map is purely because of the random sampling, as a percentage per pixel. 5 % or less is converged. |
| **Material** | What a part is made of. It can be a volume (light enters it) or an opaque surface (light reflects or is absorbed). |
| **Mesh** | The triangles that represent your CAD. Rays are traced against it. |
| **Mie theory** | The physics that predicts how small particles, such as TiO2, scatter light. |
| **Mitsuba 3** | The renderer behind *Photoreal view* and *Render picture*. |
| **Receiver** | A detector for light that lands on something else, such as a table. |
| **Revision** | One edit of the CAD for a variant: Rev 1, Rev 2, and so on. |
| **Solver** | The part that traces rays: CPU (processor) or GPU (NVIDIA graphics card). |
| **STEP file** | A standard CAD exchange file, with the extension `.step` or `.stp`. |
| **Total internal reflection (TIR)** | When light inside a dense material, such as a light pipe, hits the wall at a shallow angle and is reflected back in instead of escaping. It is how a light pipe carries light along its length. |
| **TiO2** | Titanium dioxide, a white pigment added to plastic to scatter light and make it diffuse. |
| **Uniformity** | How even the brightness is. Refract reports min/max and min/avg. Higher is more even. |
| **Variant** | One optical setup inside a design, with its own materials, LEDs and exit surface. |
| **Viewing cone** | The range of angles around the viewing direction in which luminance is measured (the half angle is set on the exit surface). |
| **wt%** | Weight percent. For a diffuser, the TiO2 loading as a share of the weight of the plastic. |
