# Image Enhancement in C

A tiny neural network — written from scratch in pure C, no ML libraries — that learns to map `(x, y)` pixel coordinates to grayscale intensity for a single image. Once trained, the network can be sampled at a higher resolution than the source image, producing an upscaled/reconstructed version of it. A real-time Win32 GDI visualizer is also included so you can watch the network train.

## How it works

This is a coordinate-based MLP (sometimes called an "implicit neural representation"):

1. **`data.h`** loads a grayscale image (via `stb_image.h`) and builds a training set where each pixel becomes one sample: input `(x, y)` normalized to `[0, 1]`, target = normalized pixel brightness `[0, 1]`.
2. **`nn.h`** implements a minimal fully-connected feed-forward network (allocation, random init, forward pass with sigmoid activations, mean-squared-error cost, and manual backpropagation) on top of a small matrix library.
3. **`mat.h`** is a bare-bones matrix type (`Mat`) with alloc/fill/rand/dot/add/sigmoid helpers.
4. **`train.h`** runs gradient descent for a given number of epochs, printing the cost every 1000 epochs.
5. **`render.h`** samples the trained network on a `width × height` grid and writes the result out as a PNG (via `stb_image_write.h`) — effectively "rendering" the learned image at a new resolution.

Network architecture: `2 → 7 → 4 → 1` (input layer takes `x, y`; output layer predicts brightness), trained for 100,000 epochs with a learning rate of `1.0`.

## Files

| File | Purpose |
|---|---|
| `main.c` | Entry point: loads `input.png`, trains the network, renders `upscaled.png` |
| `main_vis.c` | Entry point for the real-time training visualizer (Windows only) |
| `nn.h` | Neural network: allocation, forward pass, cost, backprop, gradient descent step |
| `mat.h` | Minimal matrix library used by `nn.h` |
| `data.h` | Loads an image and converts it into `(x, y) → brightness` training data |
| `train.h` | Training loop driver |
| `render.h` | Samples the trained network onto a grid and writes a PNG |
| `visualizer.h` | Win32 GDI visualizer: loss curve, live image reconstruction, network topology heat-map, and on-screen controls |
| `stb_image.h` / `stb_image_write.h` | [stb](https://github.com/nothings/stb) single-header image I/O libraries (vendored) |
| `input.png` | Sample training image |
| `build_vis.bat` | Windows build script for the visualizer |
| `nn_vis.exe` | Prebuilt Windows binary of the visualizer |

## Building

### Basic version (`main.c`)

Requires only a C compiler and libm — this works on Linux, macOS, and Windows.

```bash
gcc -o nn main.c -lm -O2
./nn
```

This trains on `input.png` (must be in the working directory) and writes `upscaled.png`.

### Visualizer (`main_vis.c`, Windows only)

The visualizer uses the Win32 API directly, so it only builds on Windows (e.g. with MinGW).

```bat
build_vis.bat
```

or manually:

```bat
gcc -o nn_vis.exe main_vis.c -lgdi32 -lm -O2 -mwindows
```

Then run `nn_vis.exe`.

## Visualizer controls

| Key | Action |
|---|---|
| `Space` | Pause / resume training |
| `R` | Reset the network and restart training |
| `↑` / `↓` | Increase / decrease epochs trained per frame |
| `+` / `-` | Adjust learning rate |
| `Esc` | Quit |

The visualizer window shows four panels: the loss/cost curve, a live preview of the network's current image reconstruction, a heat-map of the network's topology/activations, and a dashboard with the controls above.

## Notes

- The network overfits to a *single* image — this is an image-representation/compression demo rather than a general-purpose image enhancer or super-resolution model in the deep-learning sense.
- `input.png` is loaded as a single-channel (grayscale) image regardless of its original format.
- Change the `arch[]` array or the epoch/learning-rate arguments in `main.c` / `main_vis.c` to experiment with different network sizes and training settings.
