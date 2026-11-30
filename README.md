# AURA-7 · Particle Robot

A floating robot assembled from **up to 1.6 million tiny particles** that *follow your cursor and then re-form* — on a white studio floor with a perspective grid, soft shadow and floor reflection. No libraries, no build step, single self-contained HTML file.

![teaser](docs/teaser.png)

## Features

- **GPU particle engine (WebGL2)** — all physics run per-particle in a vertex-shader transform-feedback pass (ping-pong position/velocity buffers). A plain 2D canvas can't animate millions of points; this can.
- **Mouse = magnet, not repeller** — particles inside a cursor radius are pulled *toward* it (with a slight swirl) and spring back to re-form the robot when you move away.
- **Auto quality** — every second the engine measures FPS and grows/shrinks the live particle count (and render resolution on weak devices) to hold ~60fps. Desktop budget: 1,600,000 particles; mobile: 600,000. The HUD shows the live count.
- **Procedural robot** — head with glowing cyan eyes, antenna with amber tip, face plate, shoulder joints, arms and hands, chest ring + glowing core, pelvis, legs, feet. Body parts are statistically interleaved across the particle buffer, so every quality level draws the complete robot.
- **White studio scene** — centered perspective grid floor with horizon fade, a soft breathing shadow under the floating robot, and a faint particle reflection on the floor.
- **Disperse / Reassemble** — blow the robot into a particle cloud and watch it reassemble itself.

## Controls

| Action | Input |
| --- | --- |
| Attract particles | Move the cursor / drag one finger |
| Orbit | Left-drag |
| Zoom | Mouse wheel |
| Disperse / Reassemble | Button, or `Space` |
| Reset view | Button, or `R` |

## Run locally

Just open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari) — everything is inline, there is nothing to install. WebGL2 is required; a friendly error message appears otherwise.

## Deploy on GitHub Pages

1. Push this repository to GitHub.
2. **Settings → Pages → Source: Deploy from a branch** → pick `main` and `/ (root)`.
3. Your site is live at `https://<username>.github.io/<repo>/`.

## Tuning

Open `index.html` and look for the `Configuration` section:

- `MAX_N` — particle budget (raise it if your GPU is fast; the auto-tuner still adapts the live count to your measured FPS).
- `FOV`, `CAMZ`, `MOUSE_R` — camera framing and cursor attraction radius.
- Colors and part layout live in `buildHome()` and the `RENDER_VERT` shader.

## Tech notes

- The simulation vertex shader projects particles to screen space to compute the cursor force, then rotates the force back into model space (orthonormal transpose) so physics stays consistent while you orbit the scene.
- Clip-space positions carry a real per-vertex `w` so varyings interpolate perspective-correctly across the floor quad.
- Floor grid lines are anti-aliased analytically with `fwidth`.

## License

MIT — see [LICENSE](LICENSE).
