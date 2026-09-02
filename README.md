# Image frequency spectrum profile for synthetic-image research (runs in your browser)

A readable starting point for experiments with frequency-domain artefacts in generated images, with no numerical libraries needed.

## Why this exists

Research on detecting GAN and diffusion images keeps finding the same thing: upsampling leaves periodic traces in the high-frequency part of the spectrum. Reproducing those plots usually means installing a heavy stack. This computes the radial profile of the 2D power spectrum of a small grayscale version of the image with a plain DFT, so you can see and test the idea before you commit to a library or a model.

## What it does

- Converts to grayscale and shrinks the image to a 32 by 32 grid by averaging cells.
- Computes the 2D discrete Fourier transform separably (rows, then columns) and takes the power at each frequency.
- Groups the power by distance from the centre of the spectrum into 8 radial bands and normalises it to shares of the total, with the DC term left out.
- `hf_ratio` is the share of power beyond half the maximum frequency. Smooth photographs put almost nothing there, and noise and sharp patterns put a lot.

## Quick start

Open `index.html` through any static server. ES modules do not load from `file://`, so from the repository folder:

```bash
cd image-frequency-spectrum-viewer
python -m http.server 8000
# then open http://localhost:8000
```

Everything runs in the browser and nothing is uploaded. To host it, publish the repo with GitHub Pages (Settings, Pages, deploy from the main branch). A sample file to try is in `examples/` (`sample.png`), made up for the tests.

## Example

The logic lives in `src/core.js` and has no DOM dependency, so you can import it into your own page or bundler too:

```js
import { spectrumProfile } from "./src/core.js";

// `canvas` is any canvas you drew the image on
const { width, height } = canvas;
const rgba = canvas.getContext("2d").getImageData(0, 0, width, height).data;
const result = spectrumProfile(width, height, rgba);
```

## Known limits

- This is a feature extractor for experiments. It does not decide whether an image is real or generated, and the numbers differ a lot with the camera, the JPEG quality and any resizing.
- 32 by 32 is far too coarse to see the narrow spectral peaks that upsampling leaves. Use a library and the full resolution for real research.
- Treat any single number from it as a hint to investigate, never as a verdict.

---

## Going further

For real deepfake and synthetic image detection, FaceOnLive's deepfake detection SDK is built for the job. A spectrum view like this one is for understanding, not for production decisions.

[FaceOnLive](https://faceonlive.com) · [GitHub](https://github.com/FaceOnLive)

## Contributing

There are no test dependencies. Run `node --test`; the cases are data in `test/cases.json`, so adding one is a few lines of JSON.

## License

MIT, see [LICENSE](LICENSE).
