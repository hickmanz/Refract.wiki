# Exit Surface and Receivers

Refract needs to know **where** to measure the light. That is the job of a detector. There are two kinds:

- An **exit surface** is the face of the light pipe that you look at. Brightness, uniformity and colour are measured here.
- A **receiver** is for light that lands on something else, such as a table lit by the pipe.

Open the **Exit** tab.

![The Exit tab](images/exit-tab.png)

In the 3D view, the exit surface is highlighted in blue-green. The red and green arrows show how the map is laid out: **red points to the right** of the map, **green to the top**.

## Exit surface

An exit surface counts every ray that leaves the part through its faces (including the Fresnel loss at the surface), and then **ends** the ray there. Brightness is measured inside the **viewing cone**.

### Choose the faces

1. Click **Add faces in 3D**.
2. Click the faces you want in the 3D view. Click the button again when you are done.
3. To remove a face, click the **x** next to it in the list.

The tab shows the total area and the size of the map, for example *220.0 mm² · map 240 × 22 px*.

### Settings

| Setting | What it does |
|---|---|
| **Name** | A label, shown on the results. |
| **Type** | *Exit surface (light leaving the pipe)* or *Receiver (light landing on a surface)*. |
| **Viewing cone (half angle °)** | Luminance is the light inside this cone. 30° is the default. Use a narrower cone if people look at the part from straight on. |
| **Let the light go on after this surface** | Normally, light that leaves through the exit surface is counted and the ray ends. Tick this if the light has to carry on, for example to land on a table too. The numbers for this surface stay the same. Light that comes back and leaves again counts again. |
| **Resolution (px)** | The map's pixel count along its long side. More pixels give more detail but need more rays to be smooth. |
| **Map of a curved surface** | *Automatic (unwrap if curved)*, *Flat projection* or *Always unwrap*. A flat map projects along the average normal. Unwrapping flattens a strongly curved surface so every pixel covers the same area. |
| **Flip left-right**, **Flip top-bottom** | Turn the map over. Use them if the map is the wrong way round compared with how you hold the part. |

You can have more than one detector. Click **Add exit surface** for another one. Each has its own map.

If you change a detector after a run, open run results show a note that they were made with the previous map orientation. Run again to see the change.

## Receiver

A receiver measures light that lands on a surface that is **not** the end of the light pipe. For example, a table below a lamp or a wall behind a light bar.

1. Model the surface as real geometry in your STEP file, with the finish it really has.
2. Click **Add receiver**.
3. Pick the face of that part with **Add faces in 3D**.

Unlike an exit surface, a receiver does **not** consume the light. Every ray that arrives on the face from the air side is counted, and then carries on (it is absorbed, or reflected by the finish). The energy budget is unchanged.

One receiver gives two maps:

- **Illuminance** (quantity *all directions*, in lux): the light that arrives.
- **Apparent luminance** (quantity *viewing cone*, in cd/m²): the light the surface reflects towards the viewer.

Receiver-only settings:

| Setting | What it does |
|---|---|
| **View cone (half angle °)** | The cone around the viewing direction in which reflected light is measured. The default is 10°. |
| **View elevation °** | The height of the viewer above the surface. 90° looks straight down. Small angles look along the surface. |
| **View azimuth °** | The direction of the viewer around the surface. 0 is along the red arrow of the map and 90 along the green one. The 3D view shows the viewing direction as a blue arrow. |

### Receiver limits

- The reflected map comes from parametric opaque finishes only (no subsurface scattering).
- A clear body counts the light that arrives on it, but has no reflected map.
- Faces of a receiver are not listed as surfaces in the [Light Path Analysis](Light-Path-Analysis).
- Reflected luminance is estimated by sampling, so it needs more rays than illuminance.
