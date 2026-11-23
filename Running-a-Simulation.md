# Running a Simulation

Open the **Run** tab. A simulation traces rays from every LED, through your parts, to the exit surface. Refract follows each ray as it reflects, refracts, scatters and gets absorbed, and counts where the light ends up.

![The Run tab](images/run-tab.png)

The top of the tab shows what will be simulated, for example *5 source channels · 1 exit surface · 332 triangles*.

## Settings

### Solver

The **Solver** dropdown chooses how rays are traced:

- **CPU**: runs on your processor. This is the default and works everywhere.
- **GPU**: appears if you have a supported NVIDIA graphics card and the GPU solver is installed. It traces the same physics roughly 20 times faster. See [Installation and Updates](Installation-and-Updates).

Results from the two solvers agree within the noise of the maps. They are not identical digit for digit.

### Rays per source channel

Each LED colour channel gets this many rays. More rays give a smoother map.

| Rays | Use it for |
|---|---|
| 50,000 to 200,000 (*quick look*) | A first check that the setup works. Maps are noisy. |
| 500,000 to 2,000,000 (*smooth*) | Comparing designs with large differences. |
| 5,000,000 to 10,000,000 (*converged map*) | Judging shading, hotspots and colour by eye. |
| 20,000,000 to 50,000,000 (*maximum*) | Very smooth maps or small differences. Takes a long time. |

The tab estimates the time, for example *About 7 s for 5 channels*.

### Stop early when map noise is below

Instead of tracing an exact number of rays, you can let Refract stop as soon as the map is smooth enough: **10 %**, **5 % (converged)** or **3 %**. It traces in growing passes. The ray count you chose is then the **maximum**.

If you tick **Keep light path analysis** (it appears when stop early is on), a final pass of about 2 million rays per channel is added. That pass provides the analysis views. Without it, a run that stopped early has no analysis.

### Quick look: one channel per LED

Tick this to trace only the brightest driven channel of each LED. It is about 3 times faster for RGB LEDs. It is enough to judge how the light spreads, but **not its colour or absolute brightness**.

### Name

Give each run a name that says what you changed, for example "0.1 % TiO2, 10M rays". You will thank yourself when you compare runs.

## Start the run

Click **Run simulation**. The view switches to the **Results** tab, where the run appears in **Runs of this revision** with its status (*Queued*, *Running*, then *Done*) and a progress bar.

![A run in progress](images/run-in-progress.png)

- Click the **x** on a queued or running run to cancel it.
- You can keep working while it runs. You can also queue several runs.
- Each finished run lists its date, ray count, solver, time, and efficiency.

## Run list actions

On each run in the list:

- The **pencil** renames the run.
- The **bin** deletes it.
- Clicking the run opens its results. See [Reading the Results](Reading-the-Results).

## Good habits

1. Start with a **quick look** (200,000 rays) to check that the setup is sane. A strange efficiency or an empty map points to a setup problem, not a design problem.
2. When it looks right, run a **converged** map (5 to 10 million rays per channel, or *stop early at 5 %*).
3. Change **one** thing at a time and give each run a clear name.
4. For wide parameter ranges, use a [Parameter Sweep](Parameter-Sweeps-and-Render-Picture) rather than many manual runs.
5. To judge a change quickly, try [Live Preview](Live-Preview) first.

## Things that slow a run down

- Strongly scattering parts (high TiO2 loading) need many scattering events per ray.
- Very large ray counts.
- Many LED channels. Each channel is traced separately, so an RGB LED costs three times a white one.
