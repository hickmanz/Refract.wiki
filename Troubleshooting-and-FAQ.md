# Troubleshooting and FAQ

## Results look wrong

### The map is speckled or patchy
That is **noise**, not light. A quick look (200,000 rays) is too few to judge a map. Look at the **Map noise** line in the results. It tells you how many rays would bring it to 5 %. Run again with more rays, or use **Stop early when map noise is below 5 %**. See [Reading the Results](Reading-the-Results).

### Efficiency is almost zero, or the map is empty
Check the setup, in this order:

1. **LEDs tab**: is every LED **placed** on a face (it shows *LED:1 · face 5*, not *Not placed on a face yet*)? Is each LED ticked on? If an LED sends light into the wrong side of its face, tick **flip**.
2. **Exit tab**: does the exit surface have faces? Check the area shown under the list. Are they the right faces?
3. **States tab**: is the state you are looking at driving the LEDs (for example *All LEDs on*)?
4. **Parts tab**: does the light pipe have a **volume material** (for example *PC + 0.03 wt% TiO2* or *PMMA (clear)*)? A part with no material and *Black absorber* swallows all the light.
5. **Warnings**: look for warning triangles on parts and for warning messages at the top of the tabs.

The quickest fix for a fresh model is **Auto-setup** (see [Quick Start](Quick-Start)), then check each tab.

### The result changes a lot between two runs of the same design
The difference is probably within the noise. Check the **Map noise** of both runs. A difference smaller than the noise is not real. See [Comparing Runs](Comparing-Runs).

### My absolute brightness doesn't match my measurement
Refract is accurate for comparing designs, but absolute numbers need calibrating against one real part. See [Accuracy and Limits](Accuracy-and-Limits).

### The map is the wrong way round
On the **Exit** tab, use **Flip left-right** or **Flip top-bottom**. Then run again. Old runs keep the orientation they were made with, and open results show a note about it.

### Colour looks odd in a quick look
If you ticked **Quick look: one channel per LED**, the run traces only the brightest channel of each LED. It judges light spread only, **not colour or brightness**. Turn it off for colour work.

## Importing CAD

### The part shows a warning after import
Common messages:

- **Mesh is not watertight: use it as an opaque part only.** The part has gaps in its surface. Give it an opaque material or a surface preset. A clear or diffusing material needs a closed (watertight) body, so fix the CAD if the part has to be a light pipe.
- **Contains no solid geometry (surfaces/shells only)** and **can only be used as opaque shells**. The CAD has surfaces without a solid body. Export it as a solid if it must be a volume.
- **Could not be meshed and is ignored.** Refract couldn't make a mesh of the part, so it is left out. Check the CAD for errors, or export it again.

### My STEP file won't upload
Refract accepts `.step` and `.stp` files only. Make sure the file has one of those extensions.

### I changed the CAD
Drop the new STEP file onto the start page and add it as a **new revision** of the variant (or a new variant). If the number of LEDs changed, use **Adapt setup**. See [Projects, Designs and Variants](Projects-Designs-and-Variants).

## Speed

### Runs are slow
- Reduce **Rays per source channel**, or use **Stop early when map noise is below** so Refract stops when the map is smooth enough.
- Use **Quick look: one channel per LED** if you only need to judge how light spreads.
- Strongly scattering diffusers (high TiO2 loading) are slow because each ray scatters many times.
- If you have an NVIDIA graphics card and the GPU solver, choose it in **Solver**. It is roughly 20 times faster.
- Use [Live Preview](Live-Preview) to try ideas before doing full runs.

### The GPU option is missing
The **GPU** solver only appears if the GPU solver package is installed and you have a supported NVIDIA graphics card. The packaged installer does not include it. See [Installation and Updates](Installation-and-Updates).

## Updates and installation

### Windows says "Windows protected your PC"
The installer is not code-signed. Choose **More info**, then **Run anyway**. See [Installation and Updates](Installation-and-Updates).

### Refract doesn't offer an update
- Check **Settings > Updates**: is **Check for updates when the app starts** ticked? Click **Check now**.
- With the default source, Refract looks at the GitHub releases of the project. It needs an internet connection.
- Beta versions only show if **Include pre-releases (betas)** is ticked.

### I can't change the data folder
If Settings says the folder *is fixed by the REFRACT_DATA environment variable*, someone set that variable on this computer, and Refract can't change it. Remove the variable to be able to choose a folder.

## General

### Where is my data?
In the data folder shown in **Settings > Data folder**. Back up that folder to back up your work.

### Does Refract send my CAD anywhere?
No. Everything runs on your computer and stays there. The only network use is the optional check for updates.

### How do I quit?
Close the window, or use **Quit the app** in **Settings**.

### What do the terms mean?
See the [Glossary](Glossary).

### Where do I report a problem?
Use the Issues tab of the [Refract GitHub page](https://github.com/hickmanz/Refract). Please say what you did, what you expected and what happened, and attach a screenshot.
