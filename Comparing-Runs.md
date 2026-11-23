# Comparing Runs

Refract is built for comparing designs. You can compare any runs in a project, including runs of different variants and designs.

Open a run in the **Results** tab, then click **Compare** at the top of the results.

## Two runs, side by side (maps)

1. Click **Compare**, then make sure **Two runs (maps)** is selected.
2. The run you opened is **A**. Use the **B** dropdown to choose a second run.

![Two runs compared](images/compare-two-runs.png)

You see:

- The map of **A** and the map of **B**, on the same colour scale.
- **B − A**: a difference map. Red areas are brighter in B, blue areas are brighter in A.
- A table of the key numbers for A and B, with the change from A to B: efficiency, flux at the exit, average luminance, uniformity, variation, hotspots, colour temperature and colour difference.
- **Profile along the length** and **Intensity by angle** charts with both runs on them.

Both maps are resampled to the same normalised surface (length and width are scaled to fit), so surfaces of slightly different size can still be compared.

Green numbers are improvements and red numbers are changes for the worse. Always judge efficiency, uniformity and colour together.

## Several runs (table)

1. Click **Compare**, then **Several runs (table)**.
2. Tick the runs you want. You can pick 2 to 12.
3. Choose which one is the **baseline** with the radio button on its row. Every change is measured against it.

![Several runs in one table](images/compare-table.png)

The table lists every picked run with its key metrics. Small figures below each number show the change against the baseline. Overlaid profile and angle charts sit under the table.

Runs are grouped by design and variant, so you can compare runs from different variants in one table.

## Tips for fair comparisons

- Compare runs with **similar ray counts** and, ideally, converged maps. A difference smaller than the noise is not real. See [Reading the Results](Reading-the-Results).
- Compare the same **State** (for example *All LEDs on*).
- Change one thing at a time between runs, and give each run a clear name.

## Overview of the whole project

**Overview** in the top bar lists every finished run in the project, by design and variant, with headline results and an efficiency chart. Click a row to open that run. The figures there are the ones stored with each run, using the analysis defaults it was saved with.

## Close the comparison

Click **Close comparison** to go back to the single-run view.
