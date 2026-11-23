# Quick Start

This walks through a complete first simulation using the sample file `lightbar_a.step` from the [`samples` folder](https://github.com/hickmanz/Refract/tree/main/samples). It takes about ten minutes. You can use your own STEP file the same way.

## 1. Import your CAD

1. Start Refract. You see the start page with a large **Drop a STEP file here** area.
2. Drag your `.step` or `.stp` file onto that area.
3. A dialog asks where to put it. For a first file, choose **New project** and give it a name. Click **Upload**.

![The upload dialog](images/upload-dialog.png)

Refract reads the CAD and builds a mesh. This usually takes a few seconds for a small part and longer for a large assembly. When the project shows **Ready**, click it to open it.

You now see your model in 3D on the right and a set of tabs on the left: **Parts, LEDs, Exit, Groups, States, Run, Results**.

![A newly imported model, before any setup](images/workspace-new-project.png)

At this point every part is a black absorber and there are no LEDs. The next step fixes that.

## 2. Let Auto-setup make a first guess

Click **Auto-setup** in the top bar. Refract looks at your CAD and suggests:

- **Materials** for each part, for example *PC + 0.03 wt% TiO2* for the light pipe.
- **LED positions** (the LED tab shows how many it found).
- The **exit surface** (the face of the light pipe you look at).
- A set of **States** (for example "All LEDs on" and "LED 1 only").

![After Auto-setup](images/after-auto-setup.png)

**Always check what Auto-setup suggests.** It is a starting point. Open each tab and fix anything that is wrong:

- [Setting Up Parts and Materials](Setting-Up-Parts-and-Materials)
- [LEDs and States](LEDs-and-States)
- [Exit Surface and Receivers](Exit-Surface-and-Receivers)

## 3. Run a simulation

1. Open the **Run** tab.
2. Leave **Rays per source channel** at *200,000 (quick look)* for a first try.
3. Type a name, such as "Baseline, 200k rays". Click **Run simulation**.

![The Run tab](images/run-tab.png)

The window switches to the **Results** tab and shows the run's progress. A quick look takes a few seconds to a minute.

![A run in progress](images/run-in-progress.png)

## 4. Look at the results

When the run says **Done**, click it. You see:

- **Efficiency**: the share of the LED light that leaves through the exit surface.
- **Average luminance**, **Uniformity** and **Hotspots**.
- **Colour** (colour temperature and colour variation).
- A **luminance map** of the exit surface.

![Results of a 200,000 ray quick look](images/results-noisy.png)

Notice the orange **Map noise** warning in this picture. A quick look uses few rays, so the map is speckled. Treat speckle as noise, not light. For a map you can judge by eye, run again with more rays (5 to 10 million per channel). See [Running a Simulation](Running-a-Simulation) and [Reading the Results](Reading-the-Results).

## 5. Change something and compare

The real value of Refract is comparing options.

1. Change something, for example the diffuser material on the **Parts** tab.
2. Run again on the **Run** tab with a new name.
3. Use **Compare** in the results to see the two runs side by side. See [Comparing Runs](Comparing-Runs).

## Where to go next

- [Projects, Designs and Variants](Projects-Designs-and-Variants) to organise several options.
- [Light Path Analysis](Light-Path-Analysis) to learn why the light looks the way it does.
- [Live Preview](Live-Preview) to see the effect of an edit within seconds, without a full run.
