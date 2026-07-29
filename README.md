# SineAnimation

A satisfying, looping 3D animation of a grid of boxes whose heights ripple up and
down according to a sine wave, built with [p5.js](https://p5js.org/) and JavaScript.
The wave radiates out from the center of the grid, creating a soothing pulsing pattern.

**Live demo:** https://arsham1024.github.io/SineAnimation/

![Demo](Demo.gif)

## How to run

It's a static page, so just open it in a browser. Because it loads `main.js` as a
separate file, serve it over a local web server rather than opening the file directly:

```bash
# from the project folder
python3 -m http.server 8000
# then visit http://localhost:8000
```

Or simply open the live demo link above.

## Usage

There are no controls — it's an ambient animation that runs on its own. The boxes
oscillate continuously as the sine angle advances each frame.

## File overview

- `index.html` — page shell; loads p5.js from a CDN and `main.js`.
- `main.js` — the animation: sets up a WEBGL canvas and, in `draw()`, lays out a grid
  of boxes whose heights are mapped from `sin(angle + offset)` based on each box's
  distance from the center.
- `Demo.gif` — recorded preview of the animation.

## Tech

- p5.js 1.1.9 (loaded via CDN)
- Plain JavaScript, WEBGL canvas
