# Installation and Updates

## Install

1. Open the [Releases page](https://github.com/hickmanz/Refract/releases) and download the latest `Refract-Setup-<version>.exe`.
2. Run the installer and follow the steps.
3. Start **Refract** from the Start menu.

Refract is for Windows. It needs no internet connection to run. The only network use is the optional check for updates.

### Windows SmartScreen warning

The installer is not code-signed, so Windows SmartScreen may show "Windows protected your PC" when you run it by hand. If you downloaded it from the Releases page above, choose **More info**, then **Run anyway**.

Each release also has a `.sha256` file. Compare it with the checksum of your download if you want to check the file arrived intact.

### If you used LightSim before

Refract was called LightSim before. On the first start, your old data folder is renamed and your saved settings are carried over automatically.

## The data folder

All projects, uploaded CAD, setups and results live in one data folder. To see or change it:

1. Click the **gear icon** at the top right of the start page.
2. Open the **Data folder** section.

You can pick a new folder with **Browse…**. Tick **Copy my current projects into the new folder** if you want to take your work with you, then click **Use this folder**.

Back up this folder to back up your work.

## Settings

The gear icon opens **Settings**:

- **Appearance**: **Theme** (Dark, Light or System) and **Accent** colour. The sun/moon button at the top right switches theme quickly.
- **Data folder**: see above.
- **Updates**: see below.
- **This app**: shows the version and has **Quit the app**.

## Updates

When Refract starts, it checks whether a newer installer exists. If it does, a banner appears at the top of the window:

> Refract 0.3.0 is available (you have 0.1.0). What's new · Details · Later

- **What's new** shows the release notes.
- **Details** (or **Update now**) downloads the installer, checks it against its SHA-256 checksum and runs it silently. Refract restarts by itself afterwards.
- **Later** hides the banner.

In **Settings > Updates** you can:

- Choose the **Update source**: *GitHub releases* (the default), or *A folder or web address of my own*. That can be a local folder, a network share such as `\\server\share\Refract`, or an `https://` address that holds the installers.
- Tick **Include pre-releases (betas)**.
- Untick **Check for updates when the app starts**.
- Click **Check now** to look right away.

## Optional: GPU solver

Refract can trace rays on an NVIDIA graphics card, which is much faster than the processor. When it is available, the **Solver** dropdown on the Run tab offers your graphics card next to the CPU. The CPU solver stays the default.

The packaged installer does not include the GPU solver. If you want it, see the "GPU solver" section of the [README](https://github.com/hickmanz/Refract#readme).

## Optional: photoreal pictures

The *Photoreal view* in [Live Preview](Live-Preview) and *Render picture* in [Parameter Sweeps and Render Picture](Parameter-Sweeps-and-Render-Picture) use the Mitsuba 3 renderer. It is included only in installers built with the *Bundle Mitsuba 3* option (it adds several hundred MB).
