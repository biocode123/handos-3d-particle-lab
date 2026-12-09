# HandOS — Webcam 3D Particle & Physics Lab

A browser-based spatial computing sandbox that turns your laptop webcam into a touchless 3D physics controller. Built with Three.js and MediaPipe Hands in a single standalone HTML file.

## Live Demo
👉 `https://biocode123.github.io/handos-3d-particle-lab/` *(Requires webcam permission over HTTPS; includes automatic mouse fallback)*

## Features
- **25,000-Particle Real-Time Physics:** Spring-damped 3D particles with additive glow shaders and live morphing between 5 geometric formations (Sphere, Torus Knot, Spiral Galaxy, Cube Lattice, Double Helix).
- **Touchless Hand Gestures (MediaPipe Hands):**
  - **Open Palm:** Orbit and push particles in 3D space.
  - **Pinch (Thumb + Index):** Spawn a live gravity well at your fingertips.
  - **Fist → Open Hand:** Compress particles and trigger a radial shockwave explosion.
  - **Two Hands:** Scale the 3D hologram up and down in mid-air.
- **Spatial HUD:** Picture-in-picture skeletal landmark overlay, live gesture detection badge, and FPS telemetry.

## Running Locally
Because browsers require HTTPS or `localhost` for webcam access:
1. Clone the repo:
   ```bash
   git clone [https://github.com/biocode123/handos-3d-particle-lab.git](https://github.com/biocode123/handos-3d-particle-lab.git)
