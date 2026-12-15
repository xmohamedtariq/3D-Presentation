 Remotely Operated Rescue Boat — FPV Water Rescue System
Graduation project as a cinematic presentation with scrolling**FPV Camera System for Water Rescue Operation Using Remotely Operated Rescue Boat – Design and Development

Built with vanilla HTML5, CSS3 and ES6 JavaScript — **no frontend framework**. Three.js for 3D scene and GSAP for all animations. The boat is modeled with Three.js primitives. The geometry is generated in the browser and does not need separately downloaded 3D assets.

## Running it locally in VS Code

```bash
npm install
npm run dev
```

Vite requests port `5173` and opens the browser automatically. If that port is unavailable, use the URL printed in the terminal. The presentation source files are tracked at the repository root.

To build a static, production-ready bundle:

```bash
npm run build
npm run preview   # serves the dist/ output locally to sanity-check it
```

## Using the presentation

| Action | How |
|---|---|
| Advance / go back | Scroll, mouse wheel, `↓` / `↑`, or the arrow buttons in the floating control bar |
| Jump to a section | Click a dot in the right-hand navigation rail |
| Assemble the boat | Section 08 — click **Assemble Boat** |
| Inspect a component | Click any glowing label on the boat, or any component button in Section 07/10–15 |
| Auto-advance the deck | Play icon in the control bar (advances every 7s) |
| Ambient audio | Speaker icon in the control bar (see *Audio* below) |
| Fullscreen | Expand icon in the control bar |
| Close an info card | `Esc`, the ✕ button, or click outside the card |

## Project structure

| File or group | Responsibility |
| --- | --- |
| `index.html`, `style.css` | Presentation sections and visual styles |
| `main.js` | Application entry point and render loop |
| `scene.js`, `camera.js`, `lighting.js` | Scene, camera movement, and lighting |
| `boatParts.js`, `animations.js` | Boat geometry and assembly animation |
| `Navigation.js`, `HUD.js`, `Labels.js`, `InfoCard.js` | Navigation, overlays, and component details |
| `infoData.js`, `AudioManager.js`, `LoadingScreen.js`, `ParticleField.js` | Component copy, audio, loading, and particles |
| `package.json`, `vite.config.js` | Dependencies and build configuration |

## Design language

The visual direction is a naval telemetry / FPV HUD aesthetic rather
than a generic dark-mode template: a near-black abyss base, signal-blue
as the operational accent (echoing the boat's own RF and camera
systems), and a rescue-orange accent reserved for safety-equipment
moments — the battery warning stripe, the assemble button, the ESC
heat-shrink. The signature element is the rotating sonar-sweep HUD in
the top-right corner, which doubles as the section progress readout.

Typefaces: **Space Grotesk** for display type, **Inter** for body copy,
and **JetBrains Mono** for telemetry-style data (specs, eyebrows, the
timer, the sonar readout).

## Notes on the 3D content

Every boat component — hull, deck, flight controller, ESCs, FPV camera,
RF receiver, rescue pump, battery, and twin thrusters — is built from
primitive Three.js geometry (boxes, capsules, cylinders, cones, tori)
rather than an imported model, so there is nothing to download or
license to get the assembly sequence working. `boatParts.js`
is intentionally the place to swap in real glTF models later if the
project moves from a concept presentation to production CAD assets.

## Browser support

Built and tested against current Chrome, Edge, Firefox, and Safari.
Requires WebGL2. Respects `prefers-reduced-motion`.
