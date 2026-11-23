# Projects, Designs and Variants

Refract organises your work in levels so that you can keep many design options in one place and compare them.

| Level | What it is | Example |
|---|---|---|
| **Project** | Everything about one product. | "Router dock light bar" |
| **Design** | A distinct approach. | "Baseline", "Dome reflector" |
| **Variant** | One optical setup inside a design: its own materials, LEDs and exit surface. | "0.03 % TiO2", "0.1 % TiO2", "3 mm wall" |
| **Revision** | One edit of the CAD for a variant: Rev 1, Rev 2, ... | The same variant after you moved a rib |

The grouping is only for tidiness. You can compare runs of **any** variants against each other.

A design always has at least one variant, and a project always has at least one design. Deleting a design deletes its variants.

## The design switcher

The **design switcher** in the top bar shows the current design and variant (here *Baseline > Default*). Click it to see all designs and their variants, and to jump between them. If a variant has several revisions, a revision dropdown appears next to it.

![The design switcher](images/design-switcher.png)

Each design row has buttons to add a variant, rename, and delete. Each variant row has buttons to **Duplicate** it and to **Move to design**.

## Adding more CAD

Drop another STEP file onto the start page (or anywhere the drop area is shown). The dialog lets you add it to an existing project or start a new one.

![The upload dialog](images/upload-dialog.png)

Once a file is in a project you can choose what it becomes:

- **A new revision of a variant**: the geometry changed a little. This is the normal case when you edit your CAD and re-import it.
- **A new variant in a design**: a different setup of similar geometry.
- **A new design**: a different concept.

A new variant or design starts from a **copy of the setup you pick**, then adapts it to the new geometry. It adds or removes LEDs as needed and regenerates the "LED n only" states. Check the notes that Refract shows afterwards.

## Top bar buttons

| Button | What it does |
|---|---|
| **New variant** | Pick another STEP file (for example another diffuser thickness). It becomes a new variant in the current design and starts with a copy of this variant's setup, adapted to the new geometry. |
| **Duplicate** | Make a new variant in the same design with the same geometry and a **copy of the setup**, with no upload. Use it to try other materials or LEDs next to the original. The CAD is imported again as Rev 1 of the copy, and no runs are copied. |
| **New design** | Pick a STEP file for a new concept (for example a new reflector). It becomes a new design whose first variant starts with a copy of this variant's setup. |
| **Re-mesh** (the small icon next to *New design*) | Add a revision of the **same CAD** at another mesh quality: *Coarse*, *Normal* (the default) or *Fine*. It is listed under its source revision and is not numbered. |
| **Library** | Open the library of materials, finishes and LEDs. See [Setting Up Parts and Materials](Setting-Up-Parts-and-Materials). |
| **Overview** | A table and chart of every finished run in the project, by design and variant. |
| **Auto-setup** | Suggest materials, LEDs, exit surface and states from the CAD. |
| **Adapt setup** | Keep the current setup but follow changed geometry: add or remove LEDs and regenerate the "only" states. |

## Renaming and deleting

- The **pencil** button next to the design switcher renames the current variant, and the **bin** button deletes it. A design must keep at least one variant.
- On the start page, each project has pencil and bin buttons to rename or delete the whole project. Deleting removes its CAD and results, so back up the data folder first if you might need them.

## Tips

- Name your runs clearly ("0.1 % TiO2, 10M rays"). You will compare them later.
- Make one variant per change you want to compare. Use **Duplicate** to start each one.
- Make a new revision (re-import CAD) when the geometry changes, and **Adapt setup** if the number of LEDs changes.
