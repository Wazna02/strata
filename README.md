# Strata

An interactive fossil dig site with a neon hologram look. Brush away the rock, identify what you found, then spin it in 3D.

**Live demo:** https://wazna02.github.io/strata/

<p align="center">
  <img width="720" alt="Strata dig mode with a partly uncovered fossil glowing under a layer of rock" src="https://github.com/user-attachments/assets/7c684a0c-ac60-4848-a0e8-2b13f3693a08" />
</p>

<p align="center">
  <img width="720" alt="Strata 3D wireframe mode showing a rotatable fossil mesh in cyan and violet" src="https://github.com/user-attachments/assets/38530e09-c484-47df-9e7f-dcb16b9ba0ad" />
</p>


## Features
- **Dig:** drag across the rock layer to uncover a fossil. It is identified once about 30% is exposed.
- **3D wireframe mode:** rotate each fossil by dragging, or with the arrow keys.
- **8 fossils:** ammonite, trilobite, megalodon tooth, T. rex skull, Triceratops skull, saber-toothed cat skull, Dunkleosteus and a sea urchin.
- **Facts:** when and where each lived, its size, a short description and a fun fact.
- **Size and time:** compare each fossil to a person and see where it sits in geologic time.
- **Sound effects:** brushing, discovery and scan sounds made with the Web Audio API. There is a mute button.
- **Accessible:** keyboard controls and reduced-motion support.

## Controls
| Action | How |
| --- | --- |
| Dig | Drag over the rock layer |
| Reveal everything | Click **Reveal all**, or press Enter on the rock |
| Start again | Click **Bury again** |
| Rotate in 3D | Drag, or use the arrow keys |
| Mute | Click **Sound on/off** |

## Run it locally
Open `index.html` in any modern browser. There is nothing to install or build. The Orbitron font loads from Google Fonts, and the page falls back to a system font if you are offline.

## Built with
Plain HTML, CSS and JavaScript, using Canvas 2D and the Web Audio API. The 3D view is a small hand-written wireframe renderer, with no libraries.

## Ideas for next
- More fossils and a search box
- A quiz mode
- A compare-two-fossils view
- More detailed 3D models

## Note
Fossil facts are written for general interest. Dates and sizes are approximate and vary by source.
