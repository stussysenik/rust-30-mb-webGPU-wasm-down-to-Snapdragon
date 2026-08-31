# MSDF Text Rendering Pipeline

## Problem

The current engine renders only geometric primitives (quads, rounded rects).
Real applications need text: labels, numbers, tables, headings. Without GPU
text rendering, every text element must fall back to DOM overlay — breaking
the zero-DOM guarantee and adding layout complexity.

## Goal

Implement a Multi-channel Signed Distance Field (MSDF) text rendering
pipeline that draws glyphs as GPU instances alongside geometric nodes.
Text becomes a first-class primitive type — same instance buffer, same
draw call, same 60 FPS guarantee.

## Non-Goals

- Full text layout engine (shaping, bidi, line breaking) — use a pre-built
  shaping library or compute layout on CPU, upload positions to GPU
- Runtime font loading from system fonts — bundle a fixed font atlas at build time
- Subpixel/CSS-style text rendering — MSDF is resolution-independent, that's the point
- Text editing / cursor / selection — that's a product feature, not an engine primitive

## Architecture

```
font file (.ttf) → msdf-atlas-gen → atlas texture + glyph metadata
                                              ↓
text string → shape (harfbuzz or rusttype) → positioned glyphs
                                              ↓
                                        instance buffer (same NodeInstance layout)
                                              ↓
                                        single draw call (same pipeline)
```

### New IR Type

```rust
pub struct TextInstance {
    pub bounds: [f32; 4],      // same as NodeInstance
    pub color: [f32; 4],       // same as NodeInstance
    pub border_radii: [f32; 4], // repurpose: [u0, v0, u1, v1] UV coords into atlas
    pub clip_rect: [f32; 4],   // same as NodeInstance
    pub z_index: u32,
    pub flags: u32,
    pub primitive_type: u32,   // 2 = Text (new)
}
```

### Shader Changes

Fragment shader gets a new dispatch branch for `primitive_type == 2`:

```wgsl
// Sample MSDF atlas, compute coverage
let msdf_tex = textureSample(atlas_sampler, atlas_texture, uv);
let median = msdf_tex.r; // simplified — real MSDF uses 3 channels
let coverage = smoothstep(0.5 - feather, 0.5 + feather, median);
output.color = vec4(text_color.rgb, text_color.a * coverage);
```

### Atlas Generation

- Use `msdfgen` or `msdf-atlas-gen` crate to pre-compute a 512×512 or 1024×1024
  atlas covering ASCII + Latin-1 at build time
- Store atlas as embedded texture data (`include_bytes!`)
- Glyph metrics (advance, bearing, UV rect) stored in a static array

### Text Scene API

```rust
pub fn text_scene(
    text: &str,
    x: f32,
    y: f32,
    size: f32,
    color: [f32; 4],
) -> Vec<NodeInstance> {
    // Shape the text, compute glyph positions, emit instances
}
```

## Implementation Steps

1. **Add `msdf-atlas` crate** to workspace, generate atlas at build time
2. **Extend `NodeKind`** with `Text` variant (primitive_type = 2)
3. **Add atlas texture** to renderer (sampled texture + sampler)
4. **Update shader** with MSDF sampling branch
5. **Implement `text_scene()`** generator in valoric-core
6. **Add atlas bind group** to pipeline (separate from camera)
7. **Demo integration**: render axis labels, KPI numbers, table text on canvas

## Verification

- [ ] Atlas texture loads and binds correctly
- [ ] Single line of 20 glyphs renders at correct positions
- [ ] 10,000 glyph instances render at 60+ FPS (same draw call)
- [ ] Text color, opacity, and clip rects work correctly
- [ ] Demo shows on-canvas text labels on chart axes

## Dependencies

- Decides: Pillar 4 (Text Layout & High-Performance UI) becomes real
- Blocks: Any future product feature needing on-canvas text
- Blocks: Snapdragon demo (text is needed for any real UI)

## Specs

- [specs/msdf-text-pipeline.md](specs/msdf-text-pipeline.md) — full requirements with WHEN/THEN/AND scenarios
- [tasks.md](tasks.md) — 20 tasks across 6 phases, independently verifiable
