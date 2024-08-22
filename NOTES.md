# Notes for KiCad

* Install the correct version

```bash
sudo add-apt-repository ppa:kicad/kicad-8.0-releases
sudo apt update
sudo apt install kicad
```

* Open KiCad and choose `File > New Project...`. Select the project location.
  **Un-check "Create a new directory for the project,"** and type the project
  name (here: `sb-cdh`). If asked for confirmation, choose "Yes" to continue.

* Launch the Schematic Editor. Accept "Copy default global symbol library table
  (recommended)" if prompted. Choose `File > Page Settings...`, select
  "Size: USLetter 8.5x11in", and press "OK." Save the schematic.

* Next, open the Symbol Editor by choosing `Tools > Symbol Editor` from the
  Schematic Editor.

* Using the Symbol Editor, choose `File > New Library...` and choose the
  "Project" scope when prompted. Enter the project name (here: `sb-cdh`).

* Import the `.kicad_sym` files from the `components/` directory. New symbols
  can be obtained from `componentsearchengine.com` (free account required).
  Select `File > Import > Symbol...` and save in the project library.

* Open the Footprint Editor. Accept "Copy default global footprint library table
  (recommended)" if prompted. Choose `File > New Library...` and choose the
  "Project" scope when prompted. Enter the project name (here: `sb-cdh`).

* Import the `.kicad_mod` files from the `footprints/` directory. New footprints
  can be obtained from `componentsearchengine.com`. Select
  `File > Import > Footprint...` and save in the project library.

* For each footprint, associate the corresponding `.stp` 3D model file from the
  `3d-models/` directory. Choose `File > Footprint Properties...` and specify
  the path to the 3D model file under the 3D Models tab.

* Lay out the schematic in the Schematic Editor. Set the label values.

* From the Schematic Editor, select `Tools > Annotate Schematic...` and choose
  "Use the entire schematic;" "Keep existing annotations;" "Sort components by X
  position;" and "Use first free number after 0."


