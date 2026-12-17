# ELEG103 Medium-Wave Radio — Build Guide (M1–M4)

A single-page, DIY guide documenting all four milestones of our medium-wave radio:

| Milestone | What it is |
|---|---|
| **M1** | Tuner & detector: 75-turn coil + 20–280 pF capacitor, 1N60P peak detector, calculator and simulations |
| **M2** | RF amplifier, board 1′: two 2N3904 common-emitter stages + 1N4148 detector (LAB3 Part B) |
| **M3** | Soldered boards + LM386 audio amplifier at gain 200 (LAB4 Part B) |
| **M4** | Signal meter: LM358 (gain 11) + LM339 four-LED indicator (LAB5 Part B) |

Plain HTML, CSS and JavaScript. No build step, no dependencies (Google Fonts only; it falls back to system fonts offline).

## Repository structure

```
your-repo/
├── index.html
├── README.md
└── images/
    ├── m1/   led-working.jpg  homemade-5turns-coil.jpg  homemade-75turns-coil.jpg
    │         old-radio.jpg  old-radio-coils.jpg  xr2206-generator.jpg  theCircuit.jpg
    ├── m2/   breadboard.jpg  oscilloscope.jpg  link-coil.jpg
    ├── m3/   board1-soldered.jpg  lm386-audio-board.jpg  speaker-setup.jpg
    └── m4/   signal-meter-soldered.jpg  three-board-wiring.jpg  lit-leds.jpg
```

File names are **case-sensitive on GitHub Pages** (`theCircuit.jpg` ≠ `thecircuit.jpg`) and must match exactly.
Missing photos show an "Add your experiment photo here" placeholder, and each gallery shows a "Photos loaded X of N" badge.
Tip: resize photos to about 1200 px wide so the page loads quickly.

## Adding or changing photos

- **Replace a photo:** save the new file in the same folder with the same name.
- **Add a photo to a stage or milestone:** add its file name to the matching list in `index.html`
  (`PIPELINE` for M1's "Our Work" stages, `PHOTOS` for M2–M4), then upload the file.

## Run locally

Double-click `index.html`. Your ticked checklists and typed table values are saved in your browser (`localStorage`), per browser and per device.

## Publish with GitHub Pages

1. Create a GitHub repository and upload `index.html`, `README.md` and the whole `images/` folder.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select branch `main` and folder `/ (root)`, then **Save**.
4. After a minute, the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Notes on the content

- Hand values (e.g. M4's T1–T4 and LEVEL rises, M2's rail) come from the lab sheets; blank cells are for your own Qucs-S and measured values.
- The simulators are simplified educational models, not hardware measurements.
- The "Challenges & How We Solved Them" blocks for M2–M4 are starter templates: edit them to match what actually happened.
