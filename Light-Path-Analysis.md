# Light Path Analysis

The results tell you **what** the light looks like. Light path analysis tells you **why**: which surfaces the light touched on its way to the exit, and which ones lose it or shape the pattern.

It is available for **saved runs**. Refract keeps the analysis for the first 2,000,000 rays of each channel. A run that stops early only has it if you ticked **Keep light path analysis**. See [Running a Simulation](Running-a-Simulation).

You find it under the luminance map, as the section **Light path analysis: what makes this pattern?** It has five tabs.

## Step 0: choose the surfaces (Groups tab)

First decide which surfaces to track. Open the **Groups** tab on the left.

![The Groups tab](images/groups-tab.png)

By default, **every opaque face** (reflector, housing, PCB) becomes a group of its own, the largest 62. The tab tells you how many it made, for example *Now 46 face groups*. Faces that are not in a group are not analysed.

To define your own groups:

- **Add group** creates a named group, for example "reflector sides". You then add faces to it.
- **One group per face of the selected part** makes a group for every face of the part you selected.
- You can also add faces of the **light pipe** itself, such as a prism or a texture.

Changes apply to the **next** run.

## Surfaces

The **Surfaces** tab lists every surface and how the exit light relates to it.

| Column | Meaning |
|---|---|
| **Last surface** | The share of the exit light that **left** this surface last, just before reaching the exit. |
| **Touched** | The share of the exit light that **touched** the surface at some point. |
| **Hit by** | The share of **all the light the LEDs emit** that reaches this surface, whether or not it later gets out. |
| **Absorbs** | The share of the emitted light that this surface absorbs. A high value on a reflector or PCB points to a loss you could reduce. |

The top row, **Straight from the LED**, is light that went to the exit without touching any tracked surface.

Click a surface to see where it is on the model and where on the exit surface its light lands. **View in 3D** shows it on the model.

## Where does it come from?

Draw a **Box** or an **Outline** around part of the exit map, for example a dark spot, a hotspot, or the zone in front of one LED. Double-click the map to clear.

![Where does the light in this region come from?](images/analysis-where-from.png)

Refract then breaks down the light that lands there:

- **Which surface did it leave last?** A bar chart.
- **Which LED?** The share each LED contributes.
- **Routes**: the most common paths.
- **Number of bounces** and the kinds of events along the way.

For example, a dark gap between two LEDs is usually lit mostly by the two nearest LEDs. If it is lit by far-away LEDs, check why the near ones don't reach it.

## Routes

**Routes** groups all rays by the **sequence of surfaces** they touched, for example *LED:3 → straight to the exit* or *LED:3 → Reflector Tray:1 face 9 → Exit*. Numbered coloured chips show the order. Click a route to see where it goes and where its light lands on the exit surface.

![Routes](images/analysis-routes.png)

A route that says *straight to the exit* never meets a tracked surface. It travels from the LED to the exit surface, bouncing only inside the light pipe itself (total internal reflection).

## Flow diagram

The **Flow diagram** shows the light as bands from the **LED**, past the **1st surface it meets** and the **2nd surface it meets**, to where it **lands on the exit surface**. The exit surface is cut into parts along the length of the map. A band's width is its share of the exit light.

![Flow diagram](images/analysis-flow.png)

Click a surface or a part of the exit to follow only the light that goes through it. A band that goes straight from the LED to the exit does not meet any of your surfaces.

## What to change

**What to change** is the most practical tab. It compares your map with a target brightness (the average, unless you type another **Target level**) and shows:

- A **deficit map**: red where the exit is darker than the target, blue where it is brighter.
- *Now* versus *If the advice is followed*: the predicted spread, darkest and brightest.
- **Surfaces to change**: each surface with its share, the factor it would need to change by, and advice such as *send more light to the exit*.

![What to change](images/analysis-what-to-change.png)

This is a **first-order estimate**. It scales the footprint of each surface on its own. Treat it as a pointer to the surfaces worth changing first, then run again to check. Changing one surface also moves where its light lands.

## Look at it in 3D

Every list can send its rays to the 3D view. Use the **View in 3D** buttons, or open the **Analysis** panel from the 3D toolbar. See [Using the 3D View](Using-the-3D-View).

## A typical workflow

1. Open a converged run.
2. In **Surfaces**, look at the **Absorbs** column. Which surface loses the most light?
3. In **Where does it come from?**, draw a box around your worst dark spot.
4. In **What to change**, find which surface would help most.
5. Change that surface (a reflective finish, a different geometry), run again, and [compare](Comparing-Runs).

## Limits

- The ray logs behind the analysis views cover the first 2,000,000 rays of each channel.
- A run's rays can only be replayed by the solver that traced them (CPU or GPU), so each analysis remembers its solver.
- The faces of a receiver are not tagged for the analysis groups.
