# @xprite/lighter

[![npm](https://img.shields.io/npm/v/@xprite/lighter)](https://www.npmjs.com/package/@xprite/lighter)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Generate normal maps, light masks, and relighted renders from pixel art sprites. Runs in browsers
and Node, no runtime dependencies. Adapted from
[Pixel Art Lighter v3.5.22](https://www.moonfell-rpg.com/Pixel-Art-Lighter-v3.5.22.html) by Red
Hat Sprite (MIT), extended with Lab-aware clustering, sprite-scale-adaptive faceting, painted-light
estimation, and an invertY option. It is the normal-map engine of the
[Xprite](https://xprite.cc) pixel editor.

> **Live demo & write-up:** [3D Lighting on 2D Pixels](https://outtascope.com/writing/pixel-art-lighting/) | [Open Xprite Editor](https://xprite.cc) | [All Xprite projects](#xprite-ecosystem)

## Compared with other tools

Same input, same light. "GT" on bench cases is the interpolated mesh normal;
"authored" on OGA sprites is the pack's own procedural normal (CC-BY Antifarea).
+auto runs `estimatePaintedLight`; +manual uses the labelled angle.

| | Input | GT / authored | Xprite +auto | Xprite +manual | Sprite Fusion | SpriteLab | Bump It | PAL upstream | Laigter |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| mage-b-64 | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/mage-b-64-input.png" width="96" alt="i" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/mage-b-64-gt.png" width="96" alt="gt" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-xprite-auto-mage-b-64.png" width="96" alt="a" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-xprite-manual-mage-b-64.png" width="96" alt="m" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-spritefusion-mage-b-64.png" width="96" alt="sf" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-spritelab-mage-b-64.png" width="96" alt="sl" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-bumpit-mage-b-64.png" width="96" alt="b" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-pal-upstream-mage-b-64.png" width="96" alt="p" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-laigter-mage-b-64.png" width="96" alt="l" /> |
| watermill-a-64 | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/watermill-a-64-input.png" width="96" alt="i" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/watermill-a-64-gt.png" width="96" alt="gt" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-xprite-auto-watermill-a-64.png" width="96" alt="a" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-xprite-manual-watermill-a-64.png" width="96" alt="m" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-spritefusion-watermill-a-64.png" width="96" alt="sf" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-spritelab-watermill-a-64.png" width="96" alt="sl" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-bumpit-watermill-a-64.png" width="96" alt="b" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-pal-upstream-watermill-a-64.png" width="96" alt="p" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-laigter-watermill-a-64.png" width="96" alt="l" /> |
| rabbit | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/rabbit-input.png" width="96" alt="i" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/rabbit-authored.png" width="96" alt="gt" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/rabbit-auto.png" width="96" alt="a" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/rabbit-manual.png" width="96" alt="m" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-spritefusion-rabbit.png" width="96" alt="sf" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-spritelab-rabbit.png" width="96" alt="sl" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-bumpit-rabbit.png" width="96" alt="b" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-pal-upstream-rabbit.png" width="96" alt="p" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-laigter-rabbit.png" width="96" alt="l" /> |
| captain | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/captain-input.png" width="96" alt="i" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/captain-authored.png" width="96" alt="gt" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/captain-auto.png" width="96" alt="a" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/captain-manual.png" width="96" alt="m" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-spritefusion-captain.png" width="96" alt="sf" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-spritelab-captain.png" width="96" alt="sl" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-bumpit-captain.png" width="96" alt="b" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-pal-upstream-captain.png" width="96" alt="p" /> | <img src="https://raw.githubusercontent.com/rhinoc/xprite-lighter/main/docs/images/comp-laigter-captain.png" width="96" alt="l" /> |

OGA sprites ship authored normals made by Sprite DLight — procedural, not a
ground truth — so these rows are for visual comparison only, no scores.

## Install

```bash
npm install @xprite/lighter
```

## Usage

```ts
import {
  createLightMaskGenerator,
  createNormalMapGenerator,
  defaultLightMaskOptions,
  defaultNormalMapLightOptions,
  defaultNormalMapOptions,
  estimatePaintedLight,
  generateNormalMap,
  prepareNormalMapLighting,
  removePaintedLight,
  renderNormalMapLighting,
  renderPreparedNormalMapLighting,
} from "@xprite/lighter";
```

Images are `{ width, height, data: Uint8ClampedArray }`, straight-alpha RGBA.

### Generate a normal map

```ts
const normal = generateNormalMap(sprite, { preset: "object" });
// or with cached segmentation when the same source is edited interactively:
const generator = createNormalMapGenerator(sprite, shadingSource);
const hint = generator.suggestPaintedLightAngle();
const normal = generator.generate({ preset: "character", facets: 40 });
```

Presets `architecture | character | object | terrain` change silhouette shape and facet density.
`generateNormalMap(input, options)`:

| Option | Description |
| --- | --- |
| `preset` | `architecture`, `character`, `object` (default), `terrain`. |
| `shapeStrength` | Overall height-field gain, 0–100. |
| `normalStrength` | Final normal tilt gain, 0–100. |
| `smoothing` | Box-blur passes on the height field, 0–6. |
| `facets` | Facet quantization density, 0–100. 0 = smooth normals. |
| `mergeOutlines` | Propagate normals into thin outline clusters. |
| `invertY` | Flip the green channel (DirectX convention). |
| `paintedLightAngle` | Direction the sprite was painted with, in degrees (0 = right, 90 = up). Omit it to auto-estimate with `estimatePaintedLight`; low-confidence estimates (fit 0.3–0.45) apply proportionally less influence, and when no estimate exists painted-light handling turns off. |
| `paintedLightInfluence` | 0–100, default 60; how much of the sprite's shading to treat as painted light instead of geometry. 0 disables it. |

`createNormalMapGenerator(albedo, shading?)` caches the segmentation and lets you call
`suggestPaintedLightAngle()` once, then `generate(options)` cheaply per slider change. The
painted-light estimate is computed once per source and reused by every `generate` call.

### Generate a light mask

```ts
const mask = createLightMaskGenerator(albedo).generate(defaultLightMaskOptions());
```

A grayscale map of how much each cluster's interior should receive light. Used by
`prepareNormalMapLighting` to dim occluded regions.

### Relight

```ts
const prepared = prepareNormalMapLighting(albedo, normal, mask);
const lit = renderPreparedNormalMapLighting(prepared, {
  ...defaultNormalMapLightOptions(width, height),
  position: { x: width * 0.25, y: height * 0.1 },
  height: 40,
  brightness: 400,
  ambient: 30,
});
```

`prepareNormalMapLighting(albedo, normals, lightMask?)` precomputes linear colors, unit
normals and mask factors once; `renderPreparedNormalMapLighting(prepared, options)` re-renders
cheaply as the light moves.

`defaultNormalMapLightOptions(w, h)` returns `{ position, height, brightness, ambient, maskStrength, color, invertY }`.

### Remove painted light

Most sprites already have a light painted in, so relighting them adds a second light on top.
Pass the estimated direction to divide it out first:

```ts
const estimate = estimatePaintedLight(albedo);
const delight = estimate ? { angle: estimate.angle, influence: 100 } : undefined;
const lit = renderPreparedNormalMapLighting(prepared, { ...lightOptions, delight });
// or keep the flattened colors: removePaintedLight(prepared, delight)
```

The painted light is modeled as ambient 0.15 + Lambert from 45° elevation, using the generated
normals. It works best on clean cel-shaded art; soft hand-painted lighting or ambient occlusion
can over-brighten.

## How it works

1. **Cluster.** Foreground pixels are grouped into 4-connected regions — exact RGB by default,
   or Lab ΔE growth (`LightingMapRegionMode.Perceptual`) when antialiasing breaks exact colors.
2. **Height field.** Silhouette distance (BFS from edges) plus normalized luminance; outline
   clusters marked thin and propagated last. `paintedLightSignal` estimates how much of the
   input's shading was painted, and `paintedLightAngle` tilts normals toward the estimated light.
3. **Facet.** Cluster means are quantized into 8 azimuth buckets × 4 tilt levels; large clusters
   split by direction support. Small sprites keep the concave √distance ramp; larger ones switch
   to a linear ramp that preserves fold direction better.
4. **Clean up.** ≤2 px same-direction fragments take their cluster's normal; `mergeOutlines`
   propagates into the thin ring; `invertY` optionally flips green.

[`src/`](src) documents each stage. The editor side of this pipeline lives in
[xprite](https://github.com/rhinoc/xprite) under
`apps/editor/src/managers/normal-maps/` and `components/normal-maps/`.

## Benchmark

`bench/` scores every method on the same 64 cases (8 KayKit CC0 models × 2 views × 4 sizes).
GT is the smooth interpolated mesh normal; relit targets are 5-band cel renders at 4 unseen
directions. Macro means below, at 30° boundary threshold.

| Method | AP ↑ | aligned recall ↑ | false edge ↓ | mean angle ° ↓ | relit MAE ↓ |
|---|---:|---:|---:|---:|---:|
| Xprite +auto hint | 0.520 | 14.67 | 1.19 | 37.99 | 29.81 |
| Xprite +auto hint +delight | 0.520 | 14.67 | 1.19 | 37.99 | **24.98** |
| Xprite +manual hint (160°) | **0.522** | **15.51** | 1.20 | 37.74 | 29.54 |
| Sprite Fusion | 0.317 | 3.65 | 2.76 | **37.57** | 30.37 |
| SpriteLab | 0.290 | 0.05 | 0.04 | 38.74 | 29.71 |
| Bump It | 0.311 | 0.08 | **0.01** | 41.38 | 29.68 |
| Pixel Art Lighter upstream | 0.287 | 4.75 | 4.42 | 40.03 | 29.95 |
| Laigter | 0.276 | 0.43 | 0.95 | 47.10 | 33.24 |

AP and aligned recall measure whether the *folds* land where the GT's facets
break — our quantized facets win these despite a higher smooth-GT angle error.
Relit MAE barely separates methods until the painted light is removed: every row
without `+delight` lights an already-lit input a second time.
See [`bench/README.md`](bench/README.md) for metric definitions, per-case CSVs,
and the light-mask variant results.

## Demo & bench

- `pnpm run demo` serves a live browser demo (`demo/index.html`) comparing authored and generated
  normals on an OpenGameArt monster sheet (CC-BY 3.0, Antifarea) and the mesh-GT corpus.
- `pnpm run bench` scores `generateNormalMap` against 64 mesh-GT cases (8 KayKit CC0 models ×
  2 views × 4 sizes) and the competitors above. Metrics: mean/median angular error, acc@11.25°,
  boundary AP, aligned recall, false edge, relit cel MAE.

<!-- xprite-ecosystem:start -->
## Xprite Ecosystem

| Project | Description | Links |
| :--- | :--- | :--- |
| [Xprite](https://github.com/rhinoc/xprite) | Browser-based pixel art & animation editor | [Open Editor](https://xprite.cc) |
| [@xprite/pixelate](https://github.com/rhinoc/xprite-pixelate) | Recover pixel grids from AI/upscaled art and pixelate images | [npm](https://www.npmjs.com/package/@xprite/pixelate), [Demo & Write-up](https://outtascope.com/writing/pixel-art-restoration/) ([Pixelation](https://outtascope.com/writing/image-to-pixel-art/)) |
| **@xprite/lighter** *(this repo)* | Generate normal maps, light masks, and relighted renders for pixel art | [npm](https://www.npmjs.com/package/@xprite/lighter), [Demo & Write-up](https://outtascope.com/writing/pixel-art-lighting/) |
| [@xprite/phase](https://github.com/rhinoc/xprite-phase) | 2.5D layered geometry, phase-field weathering, and particles for pixel art | [npm](https://www.npmjs.com/package/@xprite/phase), [Demo & Write-up](https://outtascope.com/writing/pixel-art-phase/) |
<!-- xprite-ecosystem:end -->

## License

MIT. Third-party notices in [`LICENSES/`](LICENSES/).
