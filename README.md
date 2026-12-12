# Limitless Technique Lab

A self-contained, browser-based interactive visual tribute to an iconic anime energy technique. Open `index.html` directly in a modern browser, or serve the repository with any static web server.

## Controls
- **1 / Red**: create the red energy orb
- **2 / Blue**: create the blue energy orb
- **Collide energies** or **Space**: converge and fuse into violet energy
- **Shoot** or **Space** after fusion: launch the energy and trigger an impact effect
- Click **Enable Hand Tracking** and allow camera access. Enabling the camera turns the visualizer into a clean, full-panel mirrored camera view (without field labels or graphics), with colored energy auras rendered around your detected fingertips/palm so you can see the effect on your own hand. Hold up only your index finger for red, then index + middle finger for blue (the energies automatically collide if red is already active). Pinch your thumb and index finger after fusion to shoot.
- Move the pointer around the visualization to gently influence the orbs

The visuals use the Canvas API with layered atmospheric auras, animated energy arcs, and motes. Hand tracking loads MediaPipe Tasks Vision and its hand-landmark model from public CDNs; camera access requires HTTPS (or localhost). Button and keyboard controls remain available without a camera.