# Sound Studio

Four browser-based sound tools with a shared homepage and navigation.

## Deploy on GitHub Pages
1. Extract the ZIP. Use your public GitHub repository [ThoughtStream42/SoundStream](https://github.com/ThoughtStream42/SoundStream).
2. Upload all files from the extracted folder to the repository root (not a nested folder). Commit changes.
3. In Settings > Pages, choose Deploy from a branch, `main`, `/ (root)`, then Save.
4. Open https://thoughtstream42.github.io/SoundStream/ after deployment.

## Tools and source versions
- `mini-keys.html` — Mini_Keys_Sustain_Toggle.html
- `singing-bowl.html` — singing_bowl_chakra_buttons_fixed.html
- `handpan.html` — Celestial_Handpan_Dynamic.html (latest located; no MP3 accompaniment)
- `frequency-generator.html` — Frequency_Brainwave_Generator_v13.html
- `index.html` — Sound Studio homepage with embedded graphics.

The instrument pages retain their individual visual themes and share a charcoal/turquoise navigation bar. No build step is required. Start with low volume; browser audio generally requires a click or key press. Use headphones for binaural tones.

## Local preview
Open index.html in Chrome or Edge, or run `python -m http.server 8000` in this folder and visit http://localhost:8000.

## Validation
Internal navigation targets and JavaScript syntax checked; live audio and browser behavior not tested.

## Published links
- https://thoughtstream42.github.io/SoundStream/
- https://thoughtstream42.github.io/SoundStream/mini-keys.html
- https://thoughtstream42.github.io/SoundStream/singing-bowl.html
- https://thoughtstream42.github.io/SoundStream/handpan.html
- https://thoughtstream42.github.io/SoundStream/frequency-generator.html
