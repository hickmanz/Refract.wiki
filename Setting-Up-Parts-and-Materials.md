# Setting Up Parts and Materials

Every part of your CAD model needs optical properties. They tell Refract what happens to light when it reaches a part.

Open the **Parts** tab. It lists every part in your model. Click a part in the list or click it in the 3D view to select it.

![The Parts tab after Auto-setup](images/after-auto-setup.png)

## Material and finish

Each part has two settings:

- The **material** is what the part is made of. It decides how light behaves inside and at the surface.
- The **finish** (or **Texture / finish**) is how the surface is textured. It decides how rough the surface is.

### Two kinds of material

| Kind | What it does | Use it for |
|---|---|---|
| **Volume** | Light enters the body, travels through it, and can be absorbed or scattered inside. | Clear or diffusing light pipes, lenses, thin translucent white plastic walls. Parts with a volume material show a **transparent** tag. |
| **Opaque surface** | Light only reflects or is absorbed at the surface. | PCBs, plastic housings, painted parts. A faster shortcut for walls that are thick enough that nothing gets through. |

The **Material** dropdown groups them under *Opaque surface (PCB, plastic, paint)* and *Volume (clear, diffusing, translucent)*.

### Built-in materials

- **Opaque**: PCB with green or white solder mask, white silkscreen, opaque plastic in white, greys, black and several paint colours.
- **Clear**: Polycarbonate (clear), PMMA (clear), Silicone (optical), Epoxy (optical), Glass (N-BK7).
- **Diffusing**: polycarbonate with 0.001, 0.003, 0.01, 0.03, 0.1, 0.3, 1 or 3 wt% TiO2 (white pigment). Small loadings suit long light pipes. Large loadings suit thin, white, translucent walls.

### Surface presets (no material)

If a part has **no material**, you pick a ready-made **Surface preset** instead, for example *White diffuse (R 0.90)*, *Mirror / metallised (R 0.92)*, *Grey diffuse (R 0.50)* or *Black absorber*. This is the quickest way to set up housings and reflectors.

### Finishes

For a part that has a material, **Texture / finish** sets the surface roughness: *Polished (optical)*, generic textures, VDI 3400 grades and Mold-Tech (MT) grades. The roughness for each grade is a rule-of-thumb estimate, so calibrate against a real sample if it matters.

## Other things on each part

- The **eye icon** toggles whether the part is **Included in the simulation** or **Ignored**. Switch parts off to test a design without them.
- A **LED** tag marks parts that carry an LED.
- A **warning triangle** shows a problem found when the CAD was imported. Hover over it to read it. Common ones:
  - *Mesh is not watertight: use it as an opaque part only.* The part has gaps in its surface, so it can't hold a volume material.
  - *Contains no solid geometry (surfaces or shells only)*: it can only be used as an opaque shell.
  - *Could not be meshed and is ignored.*
- The **grid icon** shows the part's mesh in the 3D view.

### Face overrides

Select a part to see **Face overrides**. They let you give single faces a different texture, surface preset or opaque material. Use them for a painted end, a mirror strip, or one textured face. Click **Pick faces in 3D**, choose what the face should be, then click the faces in the 3D view.

### Reset

**Reset all parts** at the bottom of the tab clears the part settings.

## The Library

Click **Library** in the top bar to see, add and edit materials, finishes and LEDs. It has three tabs: **Materials**, **Textures & finishes** and **LEDs**.

![The library](images/library-materials.png)

- Built-in entries can't be changed. Click **Duplicate to edit** to make your own copy, change it, and **Save**.
- Click **New** to make an entry from scratch.
- A material records its kind (volume or opaque surface), refractive index, absorption, and for a diffuser, the amount and size of the TiO2 particles.

### Diffusers (TiO2 in polycarbonate)

The diffusing materials are calculated from Mie theory for an ideally dispersed filler (loading, median particle size 0.3 µm and a spread of 1.3 by default). A real compound usually scatters **less** than the ideal. A **dispersion efficiency** setting on the material scales the scattering (1 = ideal). Try 0.3 to 0.7, and set it from one measured part.

Loadings for light pipes are small. The built-in materials start at 0.001 wt%. Very high loadings are slow to simulate.

You can also fit a diffuser to a datasheet **transmission and haze** of a test plaque.
