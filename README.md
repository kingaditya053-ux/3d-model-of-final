# 3D Model Viewer — GitHub Pages

This repository contains a website that displays the supplied STL model in an interactive 3D viewer.

## Files

- `index.html` — the website and viewer.
- `final-comp2.stl` — the 3D model loaded by the website.
- `.nojekyll` — prevents GitHub Pages from applying Jekyll processing.

## Publish with GitHub Pages

1. Create a new GitHub repository (for example, `final-comp2-viewer`).
2. Upload **all three files** in this folder to the repository's root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/(root)` folder, then save.
6. Wait for GitHub Pages to publish the site. The URL will look like:

   `https://YOUR-USERNAME.github.io/final-comp2-viewer/`

## Viewer controls

- Drag with the left mouse button to rotate the model.
- Scroll to zoom in and out.
- Drag with the right mouse button to pan.
- Use the on-screen controls to reset the view, toggle auto-rotation, and show wireframe.
- The viewer reports the model's bounding dimensions and triangle count.

## Important

The STL model is a separate file, not an HTML file. Keep `final-comp2.stl` in the same repository folder as `index.html` and do not rename it unless you also update the `MODEL_URL` value in `index.html`.

The viewer loads Three.js modules from jsDelivr, so visitors need an internet connection for the viewer libraries to load. GitHub Pages hosts the HTML page and STL model.
