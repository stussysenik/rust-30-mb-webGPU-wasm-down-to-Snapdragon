# Fission AI — Live WebGPU Demo

A self-contained, zero-build-step demo of the Fission AI Sovereign Microkernel Engine.
Pure WebGPU instanced rendering — no React, no Electron, no DOM, no frameworks.

## Deploy to Vercel (one click)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/stussysenik/fission-ai&demo-title=Fission%20AI%20-%20Sovereign%20Microkernel%20Engine&demo-description=100%2C000%20nodes%20at%20200%2B%20FPS%20via%20WebGPU.%20Zero%20DOM%2C%20zero%20frameworks%2C%20single%20draw%20call.&demo-url=https://fission-ai.vercel.app&demo-image=https://fission-ai.vercel.app/og.png)

Or manually:

```bash
cd demo
vercel --prod
```

## Local Development

```bash
cd demo
npx serve . -l 3000
# Open http://localhost:3000 in Chrome 113+ or Edge 113+
```

## Requirements

- **Chrome 113+** or **Edge 113+** (WebGPU enabled by default)
- Firefox: WebGPU not yet enabled by default (use Chrome)
- Safari 18+: WebGPU supported but may have compatibility differences

## What You'll See

1. **100K node stress test** — 500×200 grid of colored rectangles, all rendered in a single draw call
2. **50K scatter plot** — randomly positioned nodes simulating data visualization
3. **Dashboard** — simulated analytics UI with charts and stat cards
4. **50K data grid** — spreadsheet-like grid with alternating row colors

All scenes render at 200+ FPS on a modern GPU. Pan and zoom with mouse drag and scroll wheel.

## Architecture

Same technique as the Rust/WASM version:
- Instanced quad rendering (6 vertices per instance, 2 triangles)
- Single GPU buffer upload, single draw call per frame
- 68 bytes per node (bounds, color, border_radii, clip_rect)
- SDF rounded rectangle in fragment shader
- Camera transform in vertex shader via uniform buffer

The JS version proves the rendering technique works in the browser without any WASM pipeline.
