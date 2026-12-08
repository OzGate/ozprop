# OzProp

OzGate's VRML 1.0 models and Traveler worlds (DSpace/OnLive `.wrl`, `.dsv`, `.olv`, 1998–2014),
converted to glTF, with a browser gallery and AR viewer.

Live: https://OzGate.github.io/ozprop/

- `index.html` – gallery (Models, Avatars, Traveler worlds)
- `view.html?m=<slug>` – 3D/AR viewer (model-viewer 4, WebXR / Scene Viewer / Quick Look)
- `models.json` – list of entries; `models/*.glb` – converted models; `thumbs/*.png` – 400×400 thumbnails
- `model.glb` – the original OzProp head (25 cm tall)

Models are scaled for AR: heads, avatars and props about 25–50 cm, Traveler worlds about 1 m (tabletop).
No build step; it is a static site served by GitHub Pages.
