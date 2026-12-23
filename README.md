# Rack Viewer

Interactive 3D visualizer for a 12U 10-inch desk rack (DeskPi RackMate T2 / GeeekPi rack).

**Live site:** https://mcurtsinger07-freeai.github.io/rack-viewer/

## About

Open the live site in a modern desktop browser. The page loads Three.js r128 and GLTFLoader from public CDNs, so it needs an internet connection when it opens. The rack model is embedded in `nas_visualizer.html`.

Features: add racks side by side or stacked, place 12U rack items on the front or back, share U slots when depths fit, drag the router, route power and Ethernet cables, save layouts in the browser, and export or import layout files.

## Files

| Path | Content |
| --- | --- |
| `index.html` | Opens the visualizer. |
| `nas_visualizer.html` | The complete app: UI, layout logic, embedded rack model and default layout. |

This repository holds the published app files. The model build script, Blender source, full README and build blueprint live in the private `Rack` repository. The app files here are copied from there.
