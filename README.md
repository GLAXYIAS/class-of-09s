# Class of '09 web copies

Three browser copies of the Class of '09 games, stored in this repository and served on GitHub Pages:

- **Live site:** https://glaxyias.github.io/class-of-09s/
- **Class of '09:** https://glaxyias.github.io/class-of-09s/class-of-09/
- **Class of '09: The Re-Up:** https://glaxyias.github.io/class-of-09s/the-re-up/
- **Class of '09: The Flip Side:** https://glaxyias.github.io/class-of-09s/the-flip-side/

The files come from the three Ren'Py web builds that xque.dev loads in its "Class of 09" window. They were downloaded directly from those builds:

- Class of '09: `https://visionary-kashata-ba7c3e.netlify.app/`
- The Re-Up: `https://tiny-scone-143cb7.netlify.app/`
- The Flip Side: `https://superlative-snickerdoodle-4e9895.netlify.app/`

## What is stored here

Each game folder has the complete build: `index.html`, `game.zip`, the Ren'Py runtime, icons, and the loose `game/` media files. The file lists come from each build's `pwa_catalog.json`, plus `favicon.ico` and `pwa_catalog.json` itself.

- `manifests/<game>.sha256` has the SHA-256 hash of every stored file.
- `scripts/mirror.py` downloads the files, verifies the hashes, and commits them.
- `scripts/build_pages.py` builds the small GitHub Pages site.
- `.github/workflows/mirror.yml` runs the whole process and deploys GitHub Pages.

The full files total about 3.1 GB. A GitHub Pages site must stay under 1 GB, so the Pages site holds each game's page, runtime, `game.zip`, and icons (about 270 MB in total). The loose media under each game's `game/` folder is served from this same repository through `raw.githubusercontent.com`. A small patch in the deployed `service-worker.js` sends those requests to the stored files, and the deployed `index.html` waits for that service worker before Ren'Py starts. Every file still comes from this repository.

## Update or re-run

Go to **Actions → Mirror Class of '09 games and deploy Pages → Run workflow**. Leave **Download fresh copies from the source sites** unchecked to check the stored files against the saved hashes. Check it to download the files again and accept changes from the source sites.

Next time, the reusable example is in [GLAXYIAS/example-workflow](https://github.com/GLAXYIAS/example-workflow).

## Credits

Class of '09 and its assets belong to SBN3. This mirror is not affiliated with or endorsed by SBN3. The web builds were decompiled and hosted by xque.dev. This repository stores them at the request of the repository owner, who confirmed permission to use and extract these files.
