# LogoWriter GL 3D

Serve the root with `python3 -m http.server 8000` and open `index.html` over HTTP in a WebGL 2 browser. There is no build step. Keep the standalone page thin and the screensaver in [logowriter3d.js](logowriter3d.js).

Preserve the [embedding contract](README.md#embedding). Importing the module must leave the DOM alone. Keep runtime, camera and GL resources local to each mount. Disposal must be safe twice. Missing WebGL 2 should throw `no-webgl2` without leaving a canvas. Missing `EXT_color_buffer_float` should select the 8-bit fallback.

## Checks

- Add playlist entries to `PROGRAM_DEFS` with unique, stable kebab-case IDs and a `STARTUP` procedure. Keep `internals` for tests only. Run `node tests/run-programs.mjs` with a Node release that detects ES modules in `.js` files (tested on Node 22.23.3) and inspect segment counts and XYZ bounds. For planar programs, check that the drawing stays in XY.
- The Node runner stubs drawing. For renderer or embedding changes, run `python3 tests/embed_check.py` with Playwright, Chromium, NumPy and Pillow. It serves the pages and checks rendering, keys, context cleanup, remounting and two simultaneous instances. See [Testing](README.md#testing).
