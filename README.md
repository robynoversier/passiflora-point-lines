# Passiflora · Point-Lines

A blue passion flower (*Passiflora caerulea*) that grows from nothing into full bloom, made with nothing but **HTML, CSS and JavaScript**.
No libraries, no 3D software, no images: every petal, filament and glowing hair is drawn from around 300,000 points with WebGL.

<p align="center">
  <img src="assets/growth.gif" alt="Blue passion flower growing and blooming, made of points in WebGL" width="360">
</p>

## Features

- 🌱 **Grows from scratch**: stems rise, leaves unfold, buds form and each flower opens one by one
- 💙 **Botanically inspired**: 5 sepals + 5 petals, a crinkled purple/white/blue corona, central column, 5 stamens with anthers and 3 styles with stigmas
- ✨ **Glitter burst** with sparks and stars the moment each flower opens
- 🪶 **Hairy, glowing fringe** along every petal and leaf edge
- 🌫️ **Point-lines style** grey streaks behind the bouquet
- 🌬️ **Breathing motion**: everything gently moves and follows your mouse
- 📱 **Instagram-ready** 4:5 frame and one-key PNG screenshots

## Getting started

### Option 1: Download
1. Click the green **Code** button → **Download ZIP**
2. Unzip the folder
3. Double-click `index.html` and it opens in your browser

### Option 2: Clone
```bash
git clone https://github.com/robynoversier/passiflora-point-lines.git
cd passiflora-point-lines
```
Then open `index.html` in your browser, or use the **Live Server** extension in VS Code (right-click `index.html` → *Open with Live Server*).

### Option 3: Copy & paste
Everything lives in one file. Open [`index.html`](index.html), copy all of it, paste it into a new file called `index.html` and open it in your browser.

## Controls

| Key | Action |
|---|---|
| `R` or double-click | Grow the bouquet again from the start |
| `Space` | Pause / resume |
| `I` | Toggle Instagram 4:5 frame |
| `S` | Save a PNG screenshot |
| `H` | Show / hide the controls text |
| Mouse | Tilt the bouquet |

**Tip for recording:** go full screen, press `I` and `H`, start your screen recording, then press `R`.

## Customise

All settings are plain numbers in `index.html`:

| What | Where |
|---|---|
| Corona colours | `PURPLE`, `WHITE`, `BLUE`, `VIOLET` in `addPassion()` |
| Flower positions, sizes and timing | the `F` array in `buildScene()` |
| Amount of edge fringe | `hair: n(650)` in `addPassion()` |
| Number of grey streaks | `made < 14000` in `buildScene()` |
| Glitter burst size | the `2400` (stars) and `4500` (sparks) loops in `buildScene()` |
| Motion strength | `wobble()` in the shaders |

## How it works

- Every part of the plant is a **parametric surface or curve** sampled into points.
- Each point stores three positions: its **final shape**, its **closed-bud shape** and the **anchor** it grows from. The vertex shader blends between them over time, so the whole growth animation runs on the GPU.
- The fringe is drawn as short `GL_LINES` that sway in the shader.
- Glitter and sparks are separate particle buffers drawn with additive blending.

## Browser support

Works in any modern browser with WebGL (Chrome, Edge, Firefox, Safari), on desktop and mobile.

## Credits

Inspired by [@art.diaryy](https://www.instagram.com/art.diaryy/).

## License

[MIT](LICENSE): free to use, remix and share. A credit or tag is always appreciated 💙
