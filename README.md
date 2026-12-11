# 3D Halloween Pumpkin

A browser-based pumpkin scene rendered with Three.js. It is a web demo, not an installation guide for a separate 3D modeling application.

- [Deployed demo](https://3d-halloween-pumkin-abdulaziz.netlify.app/)
- [`index.html`](index.html) creates the main and arrow canvases. [`script.js`](script.js) holds the scene, embedded geometry and Three.js/OrbitControls imports. [`main.css`](main.css) styles the page.

## Run locally

From the repository root, start a static HTTP server, for example `python3 -m http.server 8000`. Open `http://localhost:8000`. The browser needs WebGL and network access to load the JavaScript modules from jsDelivr.

## What to try

Drag in the scene to inspect the model from different angles; if the canvas is blank, check for blocked module requests in the browser console before troubleshooting the geometry.

## Contributing
Contributions are welcome! If you have any ideas, suggestions, or improvements, please fork this repository and submit a pull request.
