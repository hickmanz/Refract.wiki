# Live Preview

**Live** simulates your setup **as it is in the editor**, without you starting a run. Change a part, an LED or the diffuser and the result updates within seconds. Use it to try ideas quickly, then confirm the promising ones with a full run.

## Switch it on

1. Click **Live** in the 3D toolbar. The Live panel opens at the bottom right.
2. Tick **Physics**.

![The Live panel, before Physics is switched on](images/live-panel.png)

Within a few seconds the exit-surface map is drawn on the model. It **sharpens while more rays are traced**.

![Live preview with Physics on](images/live-physics.png)

## What the panel shows

| Item | Meaning |
|---|---|
| Status line | For example *Done, 400,000 rays per channel*. |
| **State** | Which LED state to look at. All states come from the same simulation. |
| **Efficiency**, **Min / max**, **Hotspots**, **Δu′v′**, **CCT**, **Exit** | The same key numbers as in the [results](Reading-the-Results). *Exit* is the light flux leaving the exit surface, in lumens. |
| **Map noise** | How smooth the preview is. See [Reading the Results](Reading-the-Results). A live preview is often noisy at first. |

## What to change

- **Diffuser**: pick the diffusing part, then move the **TiO₂** slider. The map updates each time, but the setup itself is **not** changed.
- **Rays per channel**: 100,000 up to 10,000,000. More rays give a smoother map but take longer.
- **Solver**: CPU, or your graphics card if it is available.
- **Stop when map noise is below**: *Off*, *10 %*, *5 % (converged)* or *3 %*.

Any edit of a part, LED, state or the library also starts the preview again.

## Keep a result

When a preview looks good, click **Keep**. It turns the finished preview into an ordinary run that you can find under **Results**. Previews that you don't keep are not listed there.

Live previews use coarser maps (at most 200 pixels per side) than a normal run, so use a full run for final numbers.

## Photoreal view

Tick **Photoreal view** to draw the model lit by the simulated exit surface, as a camera would see it. It is rendered by the Mitsuba 3 renderer on your graphics card, refines while the camera is still, and follows the simulation as it improves. While you orbit, the picture is hidden and the plain view is shown, so moving the camera stays smooth. It comes back a moment after you let go.

It needs Mitsuba 3. See [Installation and Updates](Installation-and-Updates).

| Control | What it does |
|---|---|
| **Light** | *Exit surface only (smooth)* lights only the exit surface. *Full light transport (noisy)* lets the LEDs light the whole model, so light leaking through the sides or glowing in the pipe is visible too. The second mode is a plain path trace. It is grainy at first and cleans up over many seconds while the camera is still. Its brightness is scaled to the exit surface of the simulation. |
| **Camera** | *Perspective* or *Orthographic*. |
| **Resolution** | The picture size, from the size of the 3D view up to 4096 px along the long side. A bigger picture is sharper but each pass takes longer. |
| **Exposure** | Brighter or darker picture. |
| **Room light** | The light in the room, in lux. It lights the housing and shows reflections in the parts. It sets the exposure, like a camera set for a white card in that light. |
The status line at the bottom shows how many samples have been rendered and the speed.

Cuts and hidden parts are not shown in the Photoreal picture. The numbers in the panel always come from the simulation, never from the picture.

## When to use Live and when to run

| Use Live to... | Use a full Run to... |
|---|---|
| Try a diffuser loading, a material or an LED change. | Get converged numbers you can compare and report. |
| See roughly where the light goes. | Use light path analysis. |
| Spot a mistake in the setup early. | Keep a permanent, named result. |
