# Pure Randomness Art Generator

**Every image is made by chance, and you will not see the same image twice.**

Pure Randomness Art Generator is a small browser app that makes abstract, neon-style art. It has 13 modes. In each mode a random number decides every color, position, size, direction and shape. The app uses no seeds, presets, input images or AI models.

The whole app is one HTML file. It has no dependencies and no build step, and it sends nothing over the network.

![The app: control panel on the left, canvas on the right](docs/app.png)

---

## Why "pure randomness"?

Most generative art starts from a fixed structure, for example a seed, a template or a source photo, and then adds randomness. This project does the opposite. Randomness is the only source of creative decisions, and the code only gives each mode its rules:

| The code decides | Chance decides |
|---|---|
| The rules of each mode (for example, "drops fall and splash", "a walker moves to one of 8 neighbors") | Every value inside those rules: color, position, size, speed, angle, count |
| The canvas size, pixel size and density that you set | Which pixels, shapes or particles appear, and where |
| When an animation stops | What the final frame looks like |

The results:

- **No two runs are the same.** Each click on **Generate** starts a new, unrepeatable image.
- **You cannot replay an image.** The app stores no seed, so the only way to keep an image is **Download Art**.
- **You do not choose the result. You choose the rules.** The mode, density and pixel size change the character of the image, not its content.

### A note on how random it is

The app uses the browser's built-in `Math.random()`. This is a pseudo-random number generator (PRNG): fast, statistically uniform and unpredictable for practical purposes, but not suitable for cryptography. Here, "pure" means that randomness is the only creative input. It does not mean that the numbers come from a physical entropy source.

---

## Modes

| # | Mode | What chance controls |
|---|---|---|
| 1 | **Pure Chaos** | The number of pixels (from 1 to the full canvas), and the position, hue, saturation, lightness and transparency of each pixel |
| 2 | **Digital Rain** | Which columns rain, and the speed, start height and length of each glowing green stream |
| 3 | **Random Walk** | Each step of a walker that starts at the center and moves to one of 8 neighbors, with a fading color trail |
| 4 | **RGB Noise** | Gray or colored noise for each block, then random horizontal "glitch" slices |
| 5 | **Neon Flow Field** | Particle start points and colors, and a changing flow field that steers the particles |
| 6 | **Cyber Voronoi** | The seed points, the neon color of each cell, and the links between nearby points |
| 7 | **Geometric Glitch** | The shape (rectangle, circle or triangle), and its size, color, blend mode and offset "ghost" copy |
| 8 | **Spirograph Chaos** | The radii, speed, phase and hue of several overlapping hypotrochoid curves |
| 9 | **Pixel Sorter** | A noise image and column widths. The columns are then sorted by brightness |
| 10 | **Recursive Circuits** | Branch count, angle, size and depth of circuit-board-like patterns, and the links between them |
| 11 | **Binary Storm** | Falling 0s and 1s: their position, speed and brightness |
| 12 | **Gravity Splatter** | Paint drops with random size, color and drift. They fall under gravity and splash into random shapes at the bottom |
| 13 | **Fake Audio Viz** | A mirrored spectrum-style bar display. The bars move with random values; the app uses no audio |

### Gallery

These images come from the app. When you run a mode, you get a different image.

| | | |
|:-:|:-:|:-:|
| ![Pure Chaos](docs/gallery/01-pureChaos.png)<br>**1. Pure Chaos** | ![Digital Rain](docs/gallery/02-digitalRain.png)<br>**2. Digital Rain** | ![Random Walk](docs/gallery/03-randomWalk.png)<br>**3. Random Walk** |
| ![RGB Noise](docs/gallery/04-rgbNoise.png)<br>**4. RGB Noise** | ![Neon Flow Field](docs/gallery/05-neonFlowField.png)<br>**5. Neon Flow Field** | ![Cyber Voronoi](docs/gallery/06-cyberVoronoi.png)<br>**6. Cyber Voronoi** |
| ![Geometric Glitch](docs/gallery/07-geometricGlitch.png)<br>**7. Geometric Glitch** | ![Spirograph Chaos](docs/gallery/08-spirographChaos.png)<br>**8. Spirograph Chaos** | ![Pixel Sorter](docs/gallery/09-pixelSorter.png)<br>**9. Pixel Sorter** |
| ![Recursive Circuits](docs/gallery/10-recursiveCircuits.png)<br>**10. Recursive Circuits** | ![Binary Storm](docs/gallery/11-binaryStorm.png)<br>**11. Binary Storm** | ![Gravity Splatter](docs/gallery/12-gravitySplatter.png)<br>**12. Gravity Splatter** |
| ![Fake Audio Viz](docs/gallery/13-fakeAudioViz.png)<br>**13. Fake Audio Viz** | | |

---

## How to run

You do not need to install anything.

**Option 1:** Download the repository and open `index.html` in a modern browser.

**Option 2:** Serve the folder with a local web server:

```bash
git clone https://github.com/gokhanatar/Random_Art.git
cd Random_Art
python3 -m http.server 8080
# then open http://localhost:8080
```

## Controls

| Control | Effect |
|---|---|
| **Canvas Width / Height** | Canvas size in pixels (100–2000) |
| **Pixel Size** | Size of one "pixel" or grid step in pixel-based modes (1–50 px) |
| **Density** | How much the canvas fills: the number of pixels, particles, shapes or streams (1–100%) |
| **Algorithm** | Selects one of the 13 modes |
| **Generate** | Stops the current animation and starts a new, random image |
| **Download Art** | Saves the current canvas as a PNG file (`randomness-art-<timestamp>.png`) |

---

## How it works

- **One file.** The HTML, CSS and JavaScript are all in `index.html`.
- **Canvas 2D.** All modes draw with the Canvas 2D API. Some modes write pixels directly with `ImageData`.
- **Animation.** Animated modes use `requestAnimationFrame` and stop by themselves after 10–15 seconds. When an animation stops, **Generate** becomes active again.
- **Safe restarts.** Each click on Generate starts a new run with its own ID. A stop timer from an earlier run cannot stop a newer one.
- **Sharp on high-DPI screens.** The drawing buffer is scaled by `devicePixelRatio`.
- **Private by design.** The app has no network requests, no tracking and no storage. Your images stay in your browser until you download them.

### Project structure

```
.
├── index.html     # the complete app: markup, styles and all 13 modes
├── docs/
│   ├── app.png    # screenshot of the interface
│   └── gallery/   # one sample image for each mode
├── LICENSE
└── README.md
```

### Add a new mode

1. Write a `generateYourMode(pixelSize, density)` function in `index.html`. Use `Math.random()` for every visual decision.
2. Add an `<option>` to the **Algorithm** list and a `case` to the `switch` in `generateArt()`.
3. If the mode animates, call `stopAfter(10000, 'Your Mode complete!')` so that Generate becomes active again.

## Browser support

The app works in all current versions of Chrome, Edge, Firefox and Safari, on desktop and mobile. On narrow screens the canvas scales down and keeps its aspect ratio.

## License

This project uses the [MIT License](LICENSE). You can use, change and share the code, also commercially. Keep the copyright notice.

---

Made by [Gokhan Alpatar](https://github.com/gokhanatar) · [denix.studio](https://denix.studio)
