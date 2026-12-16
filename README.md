# typewriter

A quiet typewriter on a sheet of paper — one full-screen page, no framework, no external requests.

- The whole screen is one sheet: a warm stand-lamp cone rising from the lower left, pooled on the line being written, cool grey-beige toward the upper right, fine paper grain.
- A thin metal rail sits at 64% of the viewport. You always type on the line just above it; the paper rolls up a line at a time as your text grows.
- A white pill and a small T hammer ride the rail under the caret, striking with every keystroke, with a carriage bell on Enter (Web Audio, with an iOS silent-switch guard).
- The only chrome is a row of small words in the top right: `N words`, `docs`, `sound`, `night`, `copy`, `.txt`.
- Documents and their contents autosave to `localStorage`; nothing leaves the browser.
- Korean IME composition is guarded: the caret measurement and paper scroll hold still while a syllable is being composed.

Open `index.html` directly, or serve the folder as static files.
