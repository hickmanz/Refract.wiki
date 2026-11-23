# Refract

Refract is a desktop tool for designing LED light pipes. You import your CAD model (a STEP file), describe the LEDs and materials, and Refract traces millions of light rays through it. It then shows you how bright and even the light is where it leaves the part, how much of the LED light gets there, and what colour it is.

Everything runs on your own computer. Your projects and results are stored in a data folder on that machine.

![The Refract start page](images/home.png)

## Start here

1. [Installation and Updates](Installation-and-Updates): get Refract running.
2. [Quick Start](Quick-Start): your first simulation, from STEP file to results, in about ten minutes.

## Guides

**Setting up a design**
- [Projects, Designs and Variants](Projects-Designs-and-Variants): how your work is organised.
- [Setting Up Parts and Materials](Setting-Up-Parts-and-Materials)
- [LEDs and States](LEDs-and-States)
- [Exit Surface and Receivers](Exit-Surface-and-Receivers): choose where brightness is measured.

**Simulating and reading results**
- [Running a Simulation](Running-a-Simulation)
- [Reading the Results](Reading-the-Results)
- [Comparing Runs](Comparing-Runs)
- [Light Path Analysis](Light-Path-Analysis): find out why the light looks the way it does.

**Other tools**
- [Using the 3D View](Using-the-3D-View)
- [Live Preview](Live-Preview): see the effect of a change within seconds.
- [Parameter Sweeps and Render Picture](Parameter-Sweeps-and-Render-Picture)
- [Ray Files and LED Data](Ray-Files-and-LED-Data)

**Reference**
- [Accuracy and Limits](Accuracy-and-Limits): read this before trusting absolute numbers.
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
- [Glossary](Glossary): what the terms mean.

## What Refract is good at

- Comparing design options against each other: wall thickness, diffuser loading, reflector shape, LED position.
- Showing where light is lost and which surface to change first.
- Estimating brightness evenness, hotspots and colour mixing before you cut tooling.

Refract is meant for **comparing designs**. For absolute brightness numbers, check them against one real part first. See [Accuracy and Limits](Accuracy-and-Limits).

## Sample files

The Refract repository includes two small sample light bars in the [`samples` folder](https://github.com/hickmanz/Refract/tree/main/samples) (`lightbar_a.step` and `lightbar_b.step`). The screenshots in this wiki use them. They are a good way to follow along.
