# QSRX — Quad Stack Rendering + Reconstruction

Unreal Engine 5.x plugin for 2.9D rendering with a custom AI-free temporal upscaler.

- Zero 3D meshes in the scene — every object is a flat quad
- Normal / Height / AO maps create the illusion of depth
- Renders at half resolution, reconstructs to full resolution
- Temporal accumulation quality comparable to DLSS without neural networks

---

## File Structure

```
Source/
  QSRX2D/
    QuadStackActor.h/.cpp       → places quad objects in the scene, billboard rotation
    QuadStackComponent.h/.cpp   → per-layer textures and parallax parameters
  QSRXRenderer/
    QSRXPostProcess.h/.cpp      → 3-pass upscaler pipeline
  QSRX.Build.cs                 → Unreal build config

Shaders/
  QuadStack.usf                 → parallax occlusion mapping + per-pixel lighting + silhouette clip
  QSRXEdgeDetect.usf            → normal + depth edge detection (Sobel)
  QSRXTemporalAccum.usf         → temporal blend + YCoCg variance clipping + jitter compensation
  QSRXReconstruct.usf           → bicubic Catmull-Rom edge-aware upscale + AO restoration
```

---

## Installation

1. Copy this folder to your project's `Plugins/QSRX/` directory
2. Enable the plugin in the Unreal editor
3. Disable Nanite, Lumen, and TSR in your project settings
4. Add an `AQuadStackActor` to the scene
5. Assign `M_QSRXBase` as the material and connect your textures

---

## Pipeline

```
[ Quad Scene ]      half-resolution render
       ↓
[ Edge Detect ]     GBuffer normals + depth → edge mask
       ↓
[ Temporal Accum ]  Halton jitter + YCoCg neighbourhood clip → ghost-free accumulation
       ↓
[ Reconstruct ]     Bicubic Catmull-Rom upscale + AO restore → full resolution
       ↓
[ Screen output ]   3D quality at 2D cost
```

---

## Parameters

### `FQSRXPostProcess`

| Parameter | Default | Description |
|---|---|---|
| `RenderScale` | `0.5` | Internal render resolution multiplier (0.5 = half res) |
| `TemporalBlend` | `0.1` | Blend weight for current frame (lower = smoother, more ghosting risk) |
| `LightDirectionWS` | `(0.5, 0.8, 1.0)` | Scene light direction in world space — set every frame from CPU |
| `LightColorValue` | `(1.0, 0.97, 0.90)` | Scene light color — set every frame from CPU |
| `DepthEdgeScale` | `80.0` | Edge detection sensitivity for depth discontinuities — tune per scene |

### `UQuadStackComponent`

| Parameter | Default | Description |
|---|---|---|
| `ParallaxStrength` | `0.05` | Depth illusion intensity |
| `ParallaxSteps` | `16` | Ray march steps — higher = better quality, lower = faster |

### `AQuadStackActor`

| Parameter | Default | Description |
|---|---|---|
| `bFaceCamera` | `true` | Billboard rotation toward camera every tick |
| `LayerSpacing` | `0.1` | Distance between quad layers |

---

## Render Quality Features

**Silhouette clipping** — edge pixels with low height values are discarded via `clip()`, preventing the flat quad border from being visible at oblique angles.

**Angle-based parallax** — parallax strength scales down smoothly past ~65° camera angle using `smoothstep`, preventing illusion breakdown at grazing views.

**Halton jitter** — sub-pixel offsets follow a 16-frame Halton (base 2, base 3) sequence. Jitter is compensated in the history UV lookup so temporal accumulation samples new information every frame.

**YCoCg variance clipping** — neighbourhood AABB clamping is done in YCoCg colour space rather than RGB. Luminance and chrominance are clipped independently, which is significantly more aggressive at removing ghosting without sacrificing stability.

**Bicubic Catmull-Rom upscale** — edge pixels use a 4-tap Catmull-Rom filter instead of bilinear interpolation, producing sharper results at geometry boundaries.

**AO preservation** — ambient occlusion is stored in the alpha channel through the temporal accumulation pass so temporal blending cannot erode it. It is reapplied to the final colour in the reconstruction pass.

---

## Notes

- `ParallaxSteps` is passed to the shader as a float scalar (Unreal material system requirement) and cast to `int` once before the ray march loop.
- History ping-pong uses two `IPooledRenderTarget` slots. The write slot index advances with `1 - CurrentHistoryIndex` after each frame.
- `DepthEdgeScale` defaults to `80.0` which works well for interior scenes. Exterior scenes with large depth ranges may need values between `20.0` and `50.0`.
