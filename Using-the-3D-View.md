# Using the 3D View

The 3D view on the right shows your model. It is where you pick faces, check the setup, and see results on the real geometry.

## Moving around

| Do this | To |
|---|---|
| **Drag** with the left mouse button | Orbit around the model. |
| **Drag** with the right mouse button | Pan. |
| Scroll the **wheel** | Zoom. |
| **Middle-click** and drag | Set the point you orbit around. |
| **Fit the whole model** (the corner-arrows icon in the toolbar, or the **Home** key) | Return to a view of the whole model. |

The small axes at the bottom right show the model's orientation.

## The toolbar

![The 3D toolbar with a section cut](images/section-cut.png)

| Control | What it does |
|---|---|
| **Off, X, Y, Z** (scissors) | **Cut through the model** with a plane along the X, Y or Z axis. Drag the plane's handle in the 3D view to move the cut. *Off* removes the cut. |
| Handle icon | Show or hide the cutting-plane handle (**P**). |
| Section planes icon | Set the cut distances, and flip the cut. |
| **Model tree** (**T**) | A tree of the assembly. Tick the eye to show or hide each part. |
| **Fade others** | When you select a part, fade all other parts. |
| **See-through** | Make every part transparent, to see what is inside. |
| **LEDs** | Show or hide the LED markers. |
| **Mesh** | Show the mesh that the rays are traced against, for all shown parts. |
| **Live** | Open the [Live Preview](Live-Preview). |
| **Analysis** | Open the analysis panel (see below). |

![The model tree](images/model-tree.png)

### Keyboard shortcuts

Click the **keyboard icon** in the top bar (or press **Shift + ?**) to show the list. The main ones:

| Key | Action |
|---|---|
| **H** | Hide the selected part(s). |
| **I** | Hide everything but the selected part(s). |
| **Alt + H** | Show all parts. |
| **T** | Model tree. |
| **P** | Show or hide the cutting-plane handle. |
| **Home** | Fit the whole model. |
| **Shift + ?** | Toggle this help. |

Hiding a part in the model tree is only for looking. To leave a part out of the simulation, use the eye icon on the **Parts** tab.

## Picking faces

Many setup steps ask you to click faces in the 3D view: LEDs, the exit surface, receivers, groups and face overrides. A **Pick faces** or **Add faces in 3D** button switches on picking. Click faces in the view and click the button again when you are finished.

## Map on the model

In the results, click **Look at the 3D view**. The exit-surface map is draped on the model, so you see the brightness pattern in place.

![The luminance map on the model](images/map-on-model.png)

Click **Back to results** (bottom right) to return to the numbers.

## The Analysis panel

Click **Analysis** in the toolbar to open the **What to show** panel.

![The Analysis panel](images/analysis-panel.png)

| Section | What it does |
|---|---|
| **Map on the exit surface** | Choose what the exit surface shows: *The run* (the whole map), *Selection* (only the light of a surface, route or region you picked in the results), *Shown rays*, or *Off*. Tick **Show the colour scale in the 3D view** if you want a legend. |
| **Surfaces** | *Selected* shows the surface you picked. **Heat map** paints every surface by the light it gets. *Off* turns it off. |
| **Rays** | Draw ray paths: *The rays of the selection*, *All light that reaches the exit*, *All light that is absorbed*, or *All light that escapes elsewhere*. |
| **Inspect a surface** | Click any face of the model to see what it does: what hits it, what it absorbs, and where its light comes from and goes. |

### Rays

Rays are traced again exactly and drawn as lines, coloured by LED. **Ray options** lets you colour them by remaining flux, bounce, event or surface, use a bounce slider, switch to a glow (density) look, and filter them. Turn on **See-through** to see rays inside a solid part. A few hundred rays are drawn at a time (for example *400 shown of 1,243,899 matching rays*), so the picture stays readable.

![Rays that reach the exit, seen through the model](images/rays-in-3d.png)

### Surface heat map

The heat map paints every face by how much light hits it per area. Hot spots show where light piles up. Dark faces do nothing.

![Surface heat map](images/surface-heat-map.png)

## Tips

- Close the Analysis panel (the **x** in its corner) to see the whole model.
- To find where a loss happens, turn on **See-through**, then show *All light that is absorbed*.
