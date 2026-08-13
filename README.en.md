# 🔥 Heat Conduction Heatmap

> 2D heat conduction simulator built on HTML5 Canvas + Finite Difference Method
> HTML5 Canvas 기반 2D 열전도 시뮬레이터 (Finite Difference Method)

Place a hot heat source on a cold metal plate with the mouse and watch the heat diffuse to neighbors in real-time — visualized as a blue-to-red colormap (Inferno). Drop an **insulator wall** between the source and a region and the heat stops or detours around it. **5-point Laplacian Explicit FTCS** with auto-clamped stability (`r ≤ 0.25`), 10/10 self-test pass.

[🇰🇷 한국어](./README.md) · [🇺🇸 English (default)](#)

---

## 🔥 Live Demo

> **👉 [https://sigco3111.github.io/heat-conduction-heatmap/](https://sigco3111.github.io/heat-conduction-heatmap/)** — Run directly in the browser (FDM 60fps, Inferno colormap)

| | |
|---|---|
| ![Demo](https://img.shields.io/badge/Live-Demo-222222?style=for-the-badge&logo=githubpages&logoColor=white) | [![Repo](https://img.shields.io/badge/GitHub-sigco3111%2Fheat--conduction--heatmap-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sigco3111/heat-conduction-heatmap) |
| ![Status](https://img.shields.io/badge/Status-Live-22C55E?style=flat-square) | ![Stack](https://img.shields.io/badge/Stack-Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| ![License](https://img.shields.io/badge/License-MIT-F1C40F?style=flat-square) | ![Deps](https://img.shields.io/badge/Dependencies-0-9CA3AF?style=flat-square) |

### 🎮 Quick usage
1. Click the demo link above → page opens in your browser
2. **LMB drag** — 🔥 paint heat (held = hot spot, release = Gaussian pulse)
3. **RMB / Shift+LMB** — 🧱 paint insulator wall (Neumann mirror BC)
4. **W** — cycle mode (heat → wall → erase)
5. **Space** — pause / resume (toggle)
6. **C** — full reset (temperature + walls)

---

## 🤖 Attribution

This project's code was **auto-generated** using the model and prompt below.

| Item | Value |
|---|---|
| **Model** | MiniMax-M3 |
| **Runtime** | OpenCode CLI |
| **Repository** | [`sigco3111/heat-conduction-heatmap`](https://github.com/sigco3111/heat-conduction-heatmap) |
| **License** | MIT |
| **Dependencies** | None (Vanilla JS, single HTML, custom Inferno LUT) |

### 📝 Prompt used (verbatim, KR)

```
차가운 금속 판 위에 마우스로 뜨거운 열원(Heat Source)을 배치하면,
열전도 방정식을 통해 열이 서서히 주변으로 퍼져나가는 과정을 실시간
컬러 히트맵(파란색에서 빨간색)으로 시각화하고, 중간에 단열재 벽을
설치하면 열의 흐름이 막히거나 우회하는 열역학 시뮬레이션을 만들어줘.
Implementation Advice: Use HTML5 Canvas. Solve the 2D Heat Equation
on a grid (Finite Difference Method). Iterate per frame to diffuse
the heat values to neighbors. Map the scalar values to a color
gradient for the heatmap. 모든 의존관계의 코드를 하나의 HTML에
담는 형태로 코드 작성.
```

---

## ✨ Features

- 🔥 **Real-time heat simulation** — Canvas 2D + `Float32Array` ping-pong, 200×150 default (100×75 / 300×225 presets)
- 🌡️ **Physics-based** — 2D heat equation `∂u/∂t = α∇²u` integrated as 5-point Laplacian Explicit FTCS
- ⚖️ **Auto-stability** — `r = α·dt/dx² ≤ 0.25` clamp + warning banner
- 🧱 **Interactive insulator walls** — Mouse-drawn walls become Neumann mirror (`∂u/∂n = 0`) BCs
- 🔥 **Hybrid heat source** — Held = Dirichlet hot-spot, released = Gaussian pulse plume
- 🎨 **Inferno colormap** — 256-entry LUT, monotonic luminance, auto-scale + 5% hysteresis
- 🧪 **Self-test** — `?test=1` URL gate runs 10/10 pure-function assertions
- 💻 **Single HTML** — Zero external CDN, zero `<link>` tags, inline 14-section structure
- 🔒 **On-device** — All physics + LUT + rendering runs in the browser (zero server)

---

## 🚀 Quick Start

### Option 1: Live demo (GitHub Pages, easiest)
Open the URL in the "Live Demo" section above. Zero external deps, runs immediately.

### Option 2: Open directly in a browser
```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### Option 3: Local static server (recommended — cleaner console logs)
```bash
python3 -m http.server 8000
# → http://localhost:8000
```

### Option 4: Self-test (developer mode)
```
http://localhost:8000/index.html?test=1
```
The page shows `🧪 Self-Tests · N/10 passed` at the top. **10/10 pass = build integrity verified**.

> **Note**: Zero external dependencies — no `<script src>` or `<link href>`. All physics + rendering inlined into one `index.html`.

---

## 🎮 Controls

### Mouse

| Input | Action |
|---|---|
| **LMB** drag | 🔥 Paint heat (held = Dirichlet hot spot, release = Gaussian pulse) |
| **RMB** or **Shift+LMB** | 🧱 Paint insulator wall (Neumann mirror BC) |
| **Erase mode + RMB** | ✖ Erase walls |

### Keyboard

| Key | Action |
|---|---|
| **W** | Cycle mode (heat → wall → erase → heat) — ignored while IME is active |
| **Space** | Pause / resume (toggle) |
| **C** or **R** | Full reset (temperature + walls) |

### Sliders

| Control | Range | Default | Effect |
|---|---|---|---|
| **Brush radius** | 3 – 30 cells | 8 | Heat / wall paint size |
| **α diffusivity** | 0.05 – 0.24 | 0.20 | Higher = faster diffusion |
| **dt time step** | 0.10 – 2.00 | 1.00 | Auto-clamped if stability limit exceeded |
| **Substeps** | 1 – 8 | 1 | FDM steps per render frame |
| **Grid** | 100×75 / 200×150 / 300×225 | 200×150 | Triggers reset on change |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Physics solver** | Explicit FTCS (Forward-Time Central-Space) 5-point Laplacian |
| **Stability** | von Neumann analysis → `r ≤ 0.25` auto-clamp + NaN guard |
| **Data structures** | `Float32Array` ping-pong (Ta / Tb) + `Uint8Array` (wall bitmap) |
| **Boundary conditions** | Dirichlet (outer) + Neumann mirror (inner walls) + Dirichlet brush (heat source) |
| **Color map** | Inferno LUT (256 entries, 5-segment polynomial, monotonic luminance) |
| **Rendering** | Canvas 2D `ImageData` direct write + wall white-tone overlay |
| **Input** | Pointer events + IME-safe keyboard listener |
| **Bundling** | None (single HTML, 14-section structure) |
| **Language** | Vanilla JavaScript (ES6+) |

---

## 📂 Project Structure

```
heat-conduction-heatmap/
├── index.html      # Single HTML (14 sections: META · CSS · DOM · Constants · State · LUT · stepHeat · Input · Heat · Wall · Renderer · HUD · Stability · Main loop · Self-tests · Controller)
├── README.md       # Korean (default)
├── README.en.md    # English (this file)
└── LICENSE         # MIT
```

---

## 🎨 Design Choices

Seven decisions from the brainstorming stage:

| Decision | Choice | Rationale |
|---|---|---|
| **Numerical method** | Explicit FTCS (5-point Laplacian) | Simplest & most intuitive, no GPU needed for 60fps, stability bound `r ≤ 0.25` is explicit |
| **Data structures** | `Float32Array` ping-pong (Ta / Tb) + `Uint8Array` (Wall) | TypedArrays have zero GC overhead, fastest memory layout in JS |
| **Boundary conditions** | Dirichlet (outer) + Neumann mirror (inner walls) + Dirichlet brush (heat source) | Insulator walls handled as `T_neighbor = T_center` → flux = 0 expressed exactly in code |
| **Stability guarantee** | Auto `dt` clamp (α fallback), NaN/Inf guard | Slider-driven `α·dt/dx² > 0.25` blows up in 1–2 frames — destroys UX |
| **Colormap** | Inferno (matplotlib) 256-entry LUT | Perceptually uniform — absolute value comparison reads visually correct (Jet/Viridis tradeoffs) |
| **Auto-scaling** | Tmax EMA + 5% hysteresis | Prevent single spike from collapsing the whole scale; hot/cold both readable |
| **Bundling** | None (single HTML, custom LUT) | Zero CDN → instant offline / internal hosting swap; 14-section structure is self-documenting |

### Want to customize?

Tweak these constants near the top of `index.html` to change physics & visuals:

```js
const DEFAULTS = Object.freeze({
  W: 200, H: 150, dx: 1.0,           // Grid size
  alpha: 0.20, dt: 1.0, substeps: 1,  // FDM parameters (respect stability bound)
  ambient: 0.0, sourceMax: 100.0,    // Ambient / source temperature
  brushRadius: 8, brushSigma: 3,     // Mouse paint size
  hysteresisPct: 0.05,               // Scale hysteresis (5%)
  pulseAmplitude: 60.0,              // Gaussian pulse amplitude on release
});

const GRID_PRESETS = Object.freeze({
  '100x75':  { W: 100, H: 75  },     // Mobile / low-end
  '200x150': { W: 200, H: 150 },     // Default (60fps stable)
  '300x225': { W: 300, H: 225 },     // High-res (substeps recommended)
});
```

Lower `alpha` to `0.05` for slow, even spreading (insulator-like feel); raise to `0.24` (max) for metal-like instant propagation. Bump `substeps` to `4` to keep large grids visually smooth at higher CPU load.

---

## 🧠 How It Works

```
LMB drag (heat mode)
       │
       ▼
  ┌─────────────────────────────────────┐
  │ Each render frame:                  │
  │ 1. Pointermove coord → grid cell    │
  │ 2. Held = Dirichlet  T=100         │ ← hot spot hold
  │    Released = Gaussian σ=br/2       │ ← natural plume
  │ 3. substeps × FDM steps             │
  │ 4. 5-point Laplacian per step       │
  │ 5. NaN/Inf guard                    │
  └─────────────────────────────────────┘
       │
       ▼
  Ta / Tb ping-pong (Float32Array)
       │
       ▼
  ┌─────────────────────────────────────┐
  │ 6. updateScale: Tmax/min EMA + 5% hysteresis │
  │ 7. LUT lookup: t → (r, g, b)        │ ← Inferno 256-entry
  │ 8. ImageData direct write           │ ← fast without GPU
  │ 9. Wall white-tone overlay          │
  └─────────────────────────────────────┘
       │
       ▼
  Canvas 2D → screen
```

### 5-point Laplacian (Explicit FTCS)

```
u^{n+1}_{i,j} = u^n_{i,j} + r · (u^n_{i+1,j} + u^n_{i-1,j} + u^n_{i,j+1} + u^n_{i,j-1} − 4·u^n_{i,j})
```

where `r = α·dt/dx² ≤ 0.25` (von Neumann stability bound for 2D FTCS).

### Neumann Mirror (Insulator Wall)

```
       ┌──┐
       │██│ ← Wall[c] = 1 (insulator)
   ────┘  └────
If left cell is Wall → T[L] = T[c] → (L − c) = 0 → flux = 0
```

When a neighbor is a wall, substitute its value with `T[c]` → `(neighbor − center) = 0` → flux naturally nullified. No separate branch — one-liner.

---

## 🧪 Verification Scenarios

| # | Scenario | Expected behavior | PASS condition |
|---|---|---|---|
| **S1** | Happy Path | Page load → LMB drag → red plume visible | `T_max > 10` within 30 frames, 60 fps |
| **S2** | Insulator wall | Draw wall → heat doesn't leak past | Wall-back `T < 0.1 × T_max` |
| **S3** | Reset | Press `C` → all cells 0, all walls cleared | `wallCount = 0`, `T_max < 1` |
| **S4** | Wall eraser | Erase mode + RMB → existing walls removed | `Wall[idx] = 0` after drag |
| **S5** | Stability | `α=0.24` + `dt=2.0` → auto-clamp + warning banner | `dt ≤ 1.042`, banner visible |
| **S6** | Performance | 300×225 + substeps=4 + LMB held → 60 fps | Average FPS ≥ 50 |
| **S7–S10** | Math kernel | `?test=1` → 10 pure-function assertions | 10/10 passed |

> Current build **passes all scenarios** (10/10 self-test + visual verification).

---

## 🔬 Verification

| Item | Value |
|---|---|
| **Local index.html** | 53,763 B |
| **GitHub Pages response** | HTTP 200 · 53,763 B (bit-perfect match) |
| **Dependencies** | None (0 CDN scripts, 0 `<link>` tags) |
| **Physics step** | FTCS Explicit (`r ≤ 0.25` auto-clamp) |
| **Rendering** | Canvas 2D ImageData direct write |
| **Self-test** | 10/10 pure-function assertion PASS |
| **Anchor breakage** | 0 (KR/EN mixed headings: 0) |

---

## 📝 Prompt Log

| Round | When | Work |
|---|---|---|
| Round 1 | 2026-07-09 10:34 | Coding-mission scaffolding — README + placeholder `index.html` |
| Round 2 | 2026-07-09 11:28 | OpenCode implements FDM core (5-point Laplacian + Inferno LUT + wall interaction) |
| Round 3 | 2026-07-09 11:42 | Math kernel 10/10 self-test pass + cold floor lift bugfix |
| Round 4 | 2026-07-09 11:50 | Initial deployment + multi-layer README v1.0 (this file) |

---

## 📜 License

MIT © 2026 sigco3111

---

## 🙏 Acknowledgments

This project was generated with [MiniMax-M3](https://example.com) in the OpenCode CLI environment. Prompt engineering and design decisions were made directly by the repository owner.

- **Physics reference**: Strikwerda, *Finite Difference Schemes and Partial Differential Equations* (SIAM, 2004), Ch. 1, 4
- **Colormap**: Stéfan van der Walt, Nathaniel Smith — matplotlib inferno colormap
- **Coding-mission reference page**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)
