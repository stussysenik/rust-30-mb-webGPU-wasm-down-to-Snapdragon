# msdf-text-pipeline Specification

## Purpose
The MSDF text rendering pipeline makes text a first-class GPU primitive in
Fission AI. Glyphs are rendered as instances in the same instance buffer,
same draw call, same 60 FPS guarantee as geometric nodes. This spec gates
`valoric-core/src/text.rs`, `valoric-render/src/typography.rs`,
`valoric-render/shaders/core.wgsl` (MSDF branch), and the atlas texture
bind group in `valoric-render/src/engine.rs`.

## Requirements

### Requirement: Text is a first-class primitive type
The IR SHALL treat text nodes identically to geometric nodes — same
`NodeInstance` layout, same instance buffer, same draw call. The only
difference is `primitive_type == 2` and the interpretation of the
`border_radii` field as atlas UV coordinates.

#### Scenario: Text instance reuses NodeInstance layout
- **WHEN** a text node "Hello" is generated
- **THEN** 5 `NodeInstance` entries with `primitive_type == 2` are produced
- **AND** each entry's `border_radii` field encodes `[u0, v0, u1, v1]` atlas UV coordinates
- **AND** each entry's `bounds` field encodes the glyph's screen-space bounding box
- **AND** the entries are byte-identical in layout to quad/rounded-rect instances

#### Scenario: Text and geometry share one draw call
- **WHEN** a scene contains 100 quads, 50 rounded rects, and 200 glyphs
- **THEN** all 350 instances are uploaded to the same `wgpu::Buffer`
- **AND** exactly one `draw(0..6, 0..350)` call renders them
- **AND** no pipeline state change occurs between geometry and text rendering

#### Scenario: Text instance is Pod-compatible
- **WHEN** `bytemuck::cast_slice(&text_instances)` is called
- **THEN** it produces a `&[u8]` of `text_instances.len() * 64` bytes
- **AND** no compilation error occurs (Pod bound satisfied)
- **AND** no runtime validation error occurs (Zeroable bound satisfied)

### Requirement: MSDF atlas is generated at build time
The font atlas SHALL be pre-computed at compile time and embedded as static
data. No runtime font loading, no runtime MSDF rasterization for the default
font.

#### Scenario: Atlas texture is embedded in binary
- **WHEN** `valoric-render` is compiled with the `default-font` feature
- **THEN** the atlas texture data (512×512×4 RGBA8) is embedded via `include_bytes!`
- **AND** the glyph metrics table (ASCII 32–126) is compiled as a `&'static [GlyphMetrics]`
- **AND** no external font file is required at runtime

#### Scenario: Atlas covers printable ASCII
- **WHEN** the atlas is generated
- **THEN** it contains glyphs for codepoints 32 (space) through 126 (~)
- **AND** each glyph has a 4-pixel padding border to prevent bleeding
- **AND** the atlas resolution is 512×512 or 1024×1024 (configurable)

#### Scenario: Glyph metrics are correct
- **WHEN** the glyph metrics table is generated for codepoint 65 ('A')
- **THEN** `advance_width` matches the font's horizontal advance for 'A' at the atlas size
- **AND` `bearing_x` and `bearing_y` match the font's glyph bearing
- **AND** `uv_rect` is normalized to [0, 1] atlas coordinates

### Requirement: MSDF fragment shader computes correct coverage
The fragment shader SHALL sample the MSDF atlas and compute per-pixel
coverage that remains pixel-perfect at any zoom level.

#### Scenario: MSDF median computation
- **WHEN** the shader samples an MSDF texel with value `(0.8, 0.6, 0.4)`
- **THEN** `median(r, g, b)` returns `0.6` (the middle value)
- **AND** `px_dist = median - 0.5` yields `0.1` (positive = inside glyph)

#### Scenario: Coverage is smooth at edges
- **WHEN** `px_dist` ranges from `-0.3` (outside) to `+0.3` (inside)
- **THEN** `coverage = clamp(px_dist + 0.5, 0.0, 1.0)` produces a smooth gradient
- **AND** at `px_dist = -0.5` (far outside), coverage = 0.0
- **AND** at `px_dist = +0.5` (far inside), coverage = 1.0

#### Scenario: Text color is applied
- **WHEN** an instance has `color = [1.0, 0.0, 0.0, 1.0]` (red)
- **THEN** the output fragment color is `vec4(1.0, 0.0, 0.0, coverage)`
- **AND** the RGB channels match the instance color exactly
- **AND** the alpha channel equals the MSDF coverage

#### Scenario: Text respects clip rect
- **WHEN** a glyph fragment's world position is outside the instance's `clip_rect`
- **THEN** the fragment is discarded (no color write)
- **AND** no MSDF sampling occurs for clipped fragments (early discard in shader)

#### Scenario: Text scales without re-rasterization
- **WHEN** the camera zoom changes from 1.0× to 8.0×
- **THEN** the same atlas texture is sampled at higher fragment density
- **AND** glyph edges remain smooth (MSDF interpolation, not nearest-neighbor)
- **AND** no atlas regeneration or texture re-upload occurs

### Requirement: Text scene generator produces positioned instances
`valoric-core` SHALL provide a function that converts a text string into
a `Vec<NodeInstance>` with correct glyph positions and atlas UVs.

#### Scenario: Single-line text positioning
- **WHEN** `text_scene("Hello", 100.0, 200.0, 16.0, [1,1,1,1])` is called
- **THEN** 5 instances are produced with monotonically increasing `bounds.x` values
- **AND** the first instance's `bounds.x` is approximately `100.0 + bearing_x`
- **AND** all instances have `bounds.y` centered around `200.0 - ascent`
- **AND** `bounds.z` (width) and `bounds.w` (height) match each glyph's atlas cell size

#### Scenario: Space glyph advances without rendering
- **WHEN** `text_scene("A B", ...)` is called
- **THEN** 3 instances are produced (A, space, B)
- **AND** the space instance has `flags & 1 == 0` (invisible) OR zero-size bounds
- **AND** the B instance's x position reflects the space's advance width

#### Scenario: Unknown codepoints produce replacement glyph
- **WHEN** `text_scene("Hello\x01World", ...)` is called (codepoint 1 not in atlas)
- **THEN** the function does not panic
- **AND** the unknown codepoint is rendered as the replacement character (U+FFFD) or tofu box
- **AND** the remaining glyphs are positioned correctly

#### Scenario: Empty text produces zero instances
- **WHEN** `text_scene("", 0.0, 0.0, 16.0, [1,1,1,1])` is called
- **THEN** an empty `Vec<NodeInstance>` is returned
- **AND** no GPU buffer upload occurs for this text node

### Requirement: Atlas texture is bound to the render pipeline
The renderer SHALL bind the MSDF atlas texture and sampler as a separate
bind group (group 1) accessible to the fragment shader.

#### Scenario: Atlas texture is created at init
- **WHEN** `Renderer::new()` is called
- **THEN** a `wgpu::Texture` of size 512×512×4 (RGBA8Unorm) is created
- **AND** the embedded atlas data is uploaded via `queue.write_texture`
- **AND** a `wgpu::Sampler` with linear filtering is created

#### Scenario: Atlas bind group is bound per frame
- **WHEN** `render()` is called
- **THEN** `bind_group_layout_1` (texture + sampler) is bound as group 1
- **AND** the fragment shader can access `@group(1) @binding(0) var atlas_tex`
- **AND** no rebinding occurs between geometry and text draw calls

#### Scenario: Atlas is optional (graceful fallback)
- **WHEN** the renderer is initialized without the `default-font` feature
- **THEN** the atlas texture is `None`
- **AND** instances with `primitive_type == 2` are skipped in the fragment shader
- **AND** the engine does not panic when text instances are present but no atlas is bound

### Requirement: Binary footprint remains bounded
Adding MSDF text SHALL NOT push the binary beyond the 10MB limit.

#### Scenario: Atlas data is compressed
- **WHEN** the atlas is embedded
- **THEN** it is stored as a compressed PNG or LZ4-compressed raw data
- **AND** the embedded data is ≤ 256KB (512×512×4 = 1MB uncompressed, ~100-200KB PNG)
- **AND** decompression occurs once at init, not per frame

#### Scenario: Glyph metrics table is compact
- **WHEN** the glyph metrics table is compiled
- **THEN** it occupies ≤ 95 entries × 24 bytes = 2.28KB (ASCII printable range)
- **AND** each entry is a `#[repr(C)] struct { advance: f32, bearing_x: f32, bearing_y: f32, uv: [f32; 4] }`

### Requirement: Text rendering performance is within budget
10,000 glyph instances SHALL render within the 8.3ms frame budget.

#### Scenario: 10K glyphs at 60 FPS
- **WHEN** a scene contains 10,000 glyph instances mixed with 5,000 geometric nodes
- **THEN** the frame time (CPU prepare + GPU draw + present) is ≤ 8.3ms p95
- **AND** the single draw call renders all 15,000 instances

#### Scenario: Text-only scene performance
- **WHEN** a scene contains 50,000 glyph instances (e.g., a large data table)
- **THEN** the frame time is ≤ 8.3ms p95
- **AND** the instance buffer upload is ≤ 0.5ms (50,000 × 64 bytes = 3.2MB)
