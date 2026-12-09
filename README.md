# Digital Bread-Board Trainer Simulator

A browser-based copy of the DBT-16 digital trainer for practising all 12 digital logic lab experiments: 74LS chips, patch cords, data switches, LEDs, seven-segment display, pulsers, clock, logic probe and a 4-channel oscilloscope. Includes reference circuits, practice mode with live checklists, automatic verification, viva questions and an exam mode.

The whole site is one file, `index.html`. It has no build step and no server code, so any static host works.

## Run it on your computer

Double-click `index.html`, or serve the folder:

```
python -m http.server 5180
```

Then open http://localhost:5180

## Deploy it (free)

**Netlify Drop (easiest, no account setup needed beyond sign-in)**
1. Go to https://app.netlify.com/drop
2. Drag `index.html` (or this whole folder) onto the page.
3. You get a public link like `https://your-name.netlify.app`.

**GitHub Pages**
1. Create a new repository and upload `index.html`.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / root.
3. The site appears at `https://<user>.github.io/<repo>/`.

**Vercel / Cloudflare Pages**
Import the folder or repository as a static site. No build command, output directory = root.

## Notes
- Circuits save automatically in the visitor's browser (localStorage). Use *Save / Load* to download or open a `.json` file.
- Fonts load from Google Fonts; without internet the page falls back to system fonts and still works.
