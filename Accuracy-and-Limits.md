# Accuracy and Limits

## What Refract is for

Refract is meant for **comparing designs**. This is called *relative accuracy*. If design B shows 15 % higher efficiency than design A in Refract, you can usually trust that B is better. How much better in real life depends on how well the inputs match reality.

**Check absolute numbers against a measurement of one real part before relying on them.**

## The biggest uncertainties

| Uncertainty | Why it matters |
|---|---|
| **LED binning** | Real LEDs differ in flux, colour and angular pattern from the datasheet typical values. |
| **Real diffuser scattering** | The built-in diffusers assume an ideally dispersed TiO2 filler. A real compound usually scatters **less**. Use the **dispersion efficiency** of the material (try 0.3 to 0.7) and set it from one measured part. See [Setting Up Parts and Materials](Setting-Up-Parts-and-Materials). |
| **Surface texture** | The roughness of each texture grade (VDI, Mold-Tech) is a rule-of-thumb estimate. |
| **Material data** | Absorption, refractive index and colour of real plastics vary between batches and suppliers. |

## How to calibrate

1. Build one real part and measure it: for example its average luminance at a known LED current.
2. Simulate the same part in Refract.
3. Adjust the one thing you are least sure about (usually the diffuser's dispersion efficiency, or the LED scale) until the number matches.
4. Use those settings for all your design comparisons.

## What the simulation includes

- **Light transport**: Fresnel reflection and total internal reflection, rough surfaces (Beckmann), opaque finishes (diffuse plus specular), absorption inside materials (Beer-Lambert), volume scattering (Henyey-Greenstein), nested media, and Russian roulette to end weak rays without bias.
- **Colour**: each ray carries a wavelength, so colour mixing and the wavelength dependence of scattering come out of the same run.
- **LEDs**: a datasheet model (flux, spectrum, angular pattern, emitting area) per channel, or a measured ray list.
- **Diffuser**: TiO2 in polycarbonate from Mie theory (loading, particle size and spread), or fitted to a datasheet transmission and haze.

## Good to know

- Surfaces are modelled as **opaque** (reflect or absorb at the surface) or as **volumes** (light goes in). A thick wall can be an opaque surface for speed. A thin translucent wall needs a volume material.
- Volume scattering events have their own limit per ray (20,000), apart from a limit of 500 surface hits per ray (*max_bounces*). Strongly scattering parts don't lose light to the bounce limit, but very high loadings are slow.
- **CPU and GPU solvers** agree within the noise of the maps, but not digit for digit. The GPU solver uses single precision for ray state and optics, and sums its tallies in double precision.
- Results can depend on **mesh quality**. If a result matters, check it with a **Re-mesh** at *Fine*. See [Projects, Designs and Variants](Projects-Designs-and-Variants).
- The **Photoreal view** and **Render picture** show how it looks. They are not measurements.

## Noise is not accuracy

A noisy map is imprecise, not wrong. Run more rays until **Map noise** is 5 % or less. See [Reading the Results](Reading-the-Results). Noise falls with the square root of the ray count, so four times the rays halves the noise.
