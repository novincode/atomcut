# Effects

[Documentation index](README.md) · [Read on atomcut.net](https://atomcut.net/docs/effects)

Shadows, blur, color grading, chroma key, tracking-driven mattes, and audio processing all live on the same per-layer effect stack — and every field on every one of them is keyframeable.

## One stack, every layer

Text, image, video, shape, path, nested comps, captions — any visual layer carries the same effect stack. Add an effect from the inspector, drag to reorder the card list, and each one processes the output of the card below it. See [Layer effects](effects/layer-effects.md) for how the stack itself works.

## Where effects live

Thirty-six layer effects sit on one stack, catalogued in full under [Layer effects](effects/layer-effects.md). Two of them are deep enough to have their own page; the rest of this table is the effect surfaces that are not cards on that stack.

| Effect | Category | What it does |
| --- | --- | --- |
| [The layer-effect catalog](effects/layer-effects.md) | 36 cards | Shadow, glow, blur and motion blur, colour and grading, gradient map, fills, light rays, flares, lightning, shine, bulge, wave, twirl, lens distortion, roughen edges, glitch, halftone, pixelate, bevel, liquid glass, film grain, damage, scanlines and noise — each with presets, each field keyframeable. |
| [Color grading](effects/color-grading.md) | Layer effect | A DaVinci-style grading node — lift/gamma/gain wheels, temperature, exposure, saturation. Stack as many as you like. |
| [The Color page](effects/color-page.md) | Workspace | Grade node graphs, colour qualifiers, trackable power windows, and waveform, parade and vectorscope readouts. |
| [Chroma key](effects/chroma-key.md) | Layer effect | Removes a key color from image, video or GIF sources before compositing. |
| [Tracking &amp; depth](effects/tracking.md) | Data source | Tracks anything you outline, solves the camera into a 3D scene, and finds depth for fog, lens blur and Behind. |
| [Frame effects](effects/adjustment-layers.md) | Whole frame | The frame's own effect stack — grain, a grade or a vignette over the finished picture, from the inspector with nothing selected. |
| [Adjustment layers](effects/adjustment-layers.md) | Compositing | Re-runs the effect stack over everything below it, or the whole frame — scoped to chosen layers. |
| [Text effects](text-animation.md) | Per-glyph | Shadow, glow, stroke, inner shadow and long shadow applied per character — they ride each glyph as it animates, not the text box. |
| [Audio effects](effects/audio.md) | Audio | Gain, fades, a parametric EQ, and time-stretch &amp; pitch. |

## Materials

The Surface card turns flat art into a material. Every colour becomes its own piece, lit by one light: felt rounds into a pillow, clay into a dome, chrome mirrors a studio, neon becomes a glowing tube, stained glass lets the light through its panes, ferrofluid spikes when you raise Edge. Body, Sheen, Glow and Flow scale how a material behaves, and Into with Morph turns one material into the next without a cut. The 35 Texture looks are this card, tuned; the Material library in Community shows each one on the same scene.

## Everything here is keyframeable

Every field on every effect above is an animatable property, not a static setting — blur radius, key tolerance, grain rate, glass refraction, a grading wheel’s lift. Key them directly, or bind one to a [variable](variables.md), a [tracker](effects/tracking.md), or a node graph expression and drive it from something else in the document.

Feather, crop and border radius clip and soften a layer at the same seam these effects render through — see [Compositing &amp; clipping](compositing.md).

---

[Previous · Scripts](scripts.md) · [Next · Layer effects](effects/layer-effects.md)
