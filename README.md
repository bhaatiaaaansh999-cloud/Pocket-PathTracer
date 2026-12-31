# Pocket path tracer

Drop a 3D model in the browser, see what is wrong with it, fix it, render it and send it to a client. No install and no upload: the model never leaves your device.

I made it so I can stop opening Blender, Cinema 4D or Max just to check a model.

**[Open it here](https://claude.ai/artifact/2EmYZxpV4nzuKbY6qfAquk)**

![A path traced render with the material library open](docs/images/hero.jpg)

## Check a model

Open a GLB, GLTF, FBX, OBJ, STL or a zip, along with its textures. It lists the faults in plain words, shows each one on the model, and fixes the ones it can. Then save a clean GLB for Blender.

| The list | One fault, shown on the model |
| --- | --- |
| ![List of faults next to the model](docs/images/check.jpg) | ![Inside out faces marked in red](docs/images/faces.jpg) |

| UVs | Wireframe |
| --- | --- |
| ![UV checker on the model](docs/images/uv.jpg) | ![Wireframe of the model](docs/images/wire.jpg) |

- Missing or wrong textures, and DirectX normal maps
- Inside out faces, double faces, open edges and faces with no area
- Stretched and overlapping UVs
- Wrong scale, with real sizes, a measure tool and a section cut
- Shopify, Amazon and Google Search limits

## Render it

A real path tracer runs on your graphics chip. It has 20 materials, or bring your own, plus studio lights, HDRI, real camera presets and film finishes.

Six looks show how the same model may come out in different renderers: Pocket, Cycles, Redshift, Octane, Eevee and a web viewer. They are look-alikes, not the engines themselves.

![The same lamp in four looks](docs/images/looks.jpg)

It also saves 4K photos, turntable videos, colour variants, angle sheets and a client pack.

## Get feedback from a client

Make one file with the model and the viewer inside, and send it. The client turns the model around, taps the spot and writes a note. Paste their message back and the marks land on your model in the same places.

![A note pinned to the model](docs/images/review.jpg)

## Gaussian splats

Opens PLY, SPLAT and SPZ. Remove floaters, crop, and save a cleaned PLY.

![Gaussian splat of a flower](docs/images/splat.jpg)

## On a phone

<img src="docs/images/phone.jpg" width="260" alt="Glass block rendered on a phone screen">

## Controls

| | Mouse | Touch |
| --- | --- | --- |
| Turn | Drag | Drag |
| Zoom | Scroll, goes to the pointer | Pinch |
| Move | Shift and drag | Two fingers |
| Fit the model | F | Fit button |
| Undo | Ctrl Z | Undo button |

## What is inside

Everything is in `index.html`: the page, the path tracer (WebGL2 shaders), the model readers and the checks. There is no build step.

It loads [three.js](https://threejs.org) to read FBX, and small libraries for Draco files, SPZ splats and MP4 video, from a CDN. Those need the internet, everything else runs on your device.

## Run it on your computer

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Credits

Ansh Bhatia, [Behance](https://www.behance.net/anshbhatia999), Instagram [@daamnagency](https://www.instagram.com/daamnagency/). Made with Claude.

three.js, mp4-muxer and fzstd are under the MIT licence, Draco is under Apache 2.0. Everything else is all rights reserved. Blender, Cinema 4D, Max, Redshift, Octane and the store names belong to their owners, and this project is not connected to them.
