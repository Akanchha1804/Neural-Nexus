# Neural-Nexus
3D Portfolio Interface

**Akanchha Singh**

An immersive interactive portfolio with real-time 3D and ray-traced fallback views.

## Run
Serve this directory with any static HTTP server (for example, `python -m http.server 8000`) and open `http://localhost:8000/`.
For GitHub Pages, publish the repository root containing index.html, app.js, styles.css, assets-map.js, and assets/. No build step or server-side API is required. The separately delivered standalone HTML should be used for opening directly with file://.

## Structure
- index.html: HTML entry point.
- app.js: self-contained browser JavaScript bundle (React/Three.js plus the current application). This is the exact runnable application, not a reconstructed unbundled React/TypeScript source tree.
- styles.css: visual styles and responsive layouts.
- assets-map.js / assets/: locally served model and render assets, loaded on demand.
- .nojekyll: GitHub Pages preserves the static bundle.

## Features
- Section and project deep links, e.g. #skills, #projects, #projects/retail.
- Back/Forward browser navigation, light/night preference, all scene controls.
- Mobile labeled nav, direct verified credentials, no-camera retail occupancy illustration.

## Attribution
Brain geometry: Human Brain by agher08 (CC BY 4.0).
https://sketchfab.com/3d-models/human-brain-c9c9d4d671b94345952d012cc2ea7a24
https://creativecommons.org/licenses/by/4.0/
Modified materials, colors, narrative, and visual design for Neural Nexus. The original project uses React, React DOM, Three.js, @react-three/fiber and @react-three/drei. The dependency inventory and accompanying THIRD-PARTY-NOTICES.txt preserve license texts and attribution from the pinned packages and upstream sources. The inventory is intentionally conservative: some candidates may have been removed by bundling. The original application code is not assigned a new open-source license by this commit.

## PrognosAI screenshot showcase
The six original project dashboard screenshots in `assets/prognosai/` are presented under Projects → PrognosAI. They demonstrate the fleet overview, model monitoring, RUL history, sensor analysis, batch selection, and simulation output. The gallery is a recorded demonstration, not live engine telemetry.

## Project status
Some certification verification links and public project demo URLs remain to be supplied. The Contact region links to professional profiles. A public link to a GitHub repository/setup README is not a live demo. The retail camera application is separate from this repository; the portfolio contains a clearly labeled illustrative fallback, not a live prediction.
