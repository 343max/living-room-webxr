# Living Room · WebXR

An interactive 3D living room you can explore in your browser or in VR. Orbit a cutaway scale model of the room, step inside for a first-person walk, or visit it on a Meta Quest.

![Cutaway view of the living room from an edge, with two cats asleep on the sofa](docs/screenshot.jpg)

**[Open the live demo →](https://343max.github.io/living-room-webxr/)**

## Highlights

- **Cutaway and walk modes** — Orbit the roofless model from outside or step inside at eye level.
- **WebXR** — Enter immersive VR on a Meta Quest and move around the room.
- **Two sleeping cats** — Curled up on the sofa, with a dedicated preset view in Walk mode.
- **Animated details** — An animated shoreline lamp and Nanoleaf wall panels.
- **Furnished or empty** — Toggle **Furniture** to see the bare room.
- **Preset views** — Jump to the door, windows, sofa, TV, sleeping cats, entrance, and wall art.
- **Real-world scale** — Roughly 19.6 m² of floor space, measuring about 3.66 × 5.36 m with a 3.15 m ceiling. The layout follows a room scan; furniture and architectural details are simplified approximations.

## Controls

### Desktop

- **Cutaway:** Drag to orbit, scroll to zoom, and click an open patch of floor to step inside. **Top view** and **Reset view** are in the toolbar.
- **Walk:** Drag to look around, use **WASD** or the arrow keys to move, and press **Q** / **E** to turn. Click a clear spot on the floor to jump there.
- **Furniture:** Toggle the furniture on and off.

### Touch

- In Walk mode, drag the on-screen joystick to walk, drag the view to look around, and tap a clear spot on the floor to jump there.

### Meta Quest (WebXR)

- Open the live page in Quest Browser and select **Enter VR**.
- Point at a clear patch of floor and squeeze the trigger to teleport. The left stick walks and the right stick turns 30° at a time. Stay inside your real play boundary.
- WebXR requires a secure context (HTTPS), which the GitHub Pages URL provides.

## Run locally

The whole experience is a single self-contained `index.html` — there is no build step and nothing to install. Serve the repository over HTTP:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. A browser with WebGL 2 is required.

To publish, serve the repository root with GitHub Pages. The included `.nojekyll` file makes Pages serve the files as-is.

## Built with

- [Three.js](https://threejs.org/) (bundled inline, MIT license) for WebGL 2 rendering.
- The WebXR Device API for immersive VR (`immersive-vr` with `local-floor`).
- Everything — geometry, textures, and model data — is embedded in `index.html`; the page makes no external asset requests.
