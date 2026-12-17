# Toggle Plate Generator

A parametric generator for 3D-printable **toggle plates**: a sliding strip holding two words (CLEAN / DIRTY, OPEN / CLOSED, IN / OUT, and so on) inside a printed housing. Slide the strip to show the current state.

Everything runs in the browser from a single page (`index.html`). There is no server and nothing to install.

## Features

- Live 3D preview that updates as you change settings
- Any two words, with your choice of text style:
  - two-colour inlay
  - engraved
  - outline canal, for painting
- Two designs:
  - **Design 1:** window housing with grip tabs
  - **Design 2:** closed sleeve that hides the inactive word, in a split or one-piece housing
- Hold options: magnets, groove and ridge, or nothing (design 1 only)
- Stop pin on design 2, so the strip cannot slide out
- Friction-fit slot pegs to join the housing halves (a drop of glue helps)
- Adjustable window size, wall thickness, clearances and magnet size
- Downloads: STL files (.zip) and 3MF (.zip)

## Use it

Open `index.html` in a browser, or visit the GitHub Pages site for this repo:

`https://apptest413.github.io/toggle-plate-generator/`

1. Pick a design.
2. Type your two words.
3. Adjust sizes and the hold option.
4. Click **Download STLs (.zip)** or **Download 3MF (.zip)**.

## Publish with GitHub Pages

1. Go to **Settings, then Pages**.
2. Set the source to **Deploy from a branch**.
3. Choose `main` and `/ (root)`, then save.

## Printing tips

- Print the housing and the strip in separate colours for a clear contrast.
- Magnets are optional. Pockets are sized for 6 mm round magnets by default; change the size in the settings.
- Check the sliding fit with a test print, then adjust the clearance for your printer.
- For the outline canal style, print the strip, then fill the canal with paint.

## MakerWorld version

`toggle_plate.scad` is an OpenSCAD version for MakerWorld's Parametric Model Maker. Upload it as a raw model file to get a Customize button. It has the same designs and options. The font setting defaults to "Liberation Sans:style=Bold"; change it if MakerWorld does not offer that font.

## Notes

- The first version of this project was a dishwasher CLEAN / DIRTY sign. The generator is now generic.
- Downloads were tested in a desktop environment. If a download button does not work in your browser, please open an issue.
