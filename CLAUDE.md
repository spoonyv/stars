# Deep Space Drift - Starfield Simulation

A relaxing, meditative starfield visualization built with HTML5 Canvas.

## Overview

This project renders a 3D starfield that slowly rotates, creating a peaceful "drifting through space" effect. Stars are distributed on a spherical shell and projected onto the screen with smooth, continuous rotation.

## Technical Details

### Rendering
- **Canvas-based**: Pure HTML5 Canvas 2D rendering, no dependencies
- **Projection**: Perspective projection with configurable 78° field of view
- **Stars**: 1200 stars distributed uniformly on a sphere (radius 120 units)

### Animation
- **Rotation**: Continuous rotation on all three axes (X, Y, Z) at different speeds for organic movement
- **Twinkling**: ~58% of stars have subtle brightness oscillation
- **Shooting stars**: Randomly spawned every 5-15 seconds, traveling along great circle arcs with fading trails

### Key Constants
- `numStars`: 1200 - total star count
- `radius`: 120 - sphere radius for star distribution
- `fov`: 78 - field of view in degrees
- Rotation speeds: X=0.009, Y=0.0062, Z=0.0031 radians/second

## Usage

Open `index.html` in any modern browser. The visualization is fullscreen and responsive.

### Settings Panel
Click or tap anywhere to open the settings overlay. Controls include:
- **Number of Stars**: 100 - 3000 stars
- **X/Y/Z Rotation Speed**: 0 - 0.05 radians/second per axis

Click or tap again to close the settings.

## File Structure

```
index.html  - Single-file application with all HTML, CSS, and JavaScript
```
