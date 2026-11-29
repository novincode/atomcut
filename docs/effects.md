# AtomCut Effects Catalog

[Documentation index](README.md) · [Read on atomcut.net](https://atomcut.net/docs/effects)

Browse every built-in visual and audio effect in AtomCut. Select a layer and open **Effects** in the inspector to add, reorder, or animate effects. Some cards require a compatible layer or depth data.

[Visual layer effects](#visual-layer-effects) · [Audio effects](#audio-effects) · [Motion tracking and 3D camera tracking](#motion-tracking-and-3d-camera-tracking)

## Visual layer effects

### Material

| Effect | What it does |
| --- | --- |
| Liquid glass | Refracts what is behind the layer — a real glass material. |

### Film & Video

| Effect | What it does |
| --- | --- |
| Film grain | Emulsion noise on a seeded clock — it re-rolls, and it exports the same. |
| Film damage | Dust, scratches, hairs, flicker and gate weave — a worn print. |
| Scanlines | A CRT mask: lines, dot triads, phosphor bleed, tube curve. |
| Noise | A procedural field — overlay it, or let it warp the layer. |

### Shadow & Glow

| Effect | What it does |
| --- | --- |
| Drop shadow | A shadow that follows the real silhouette — a star casts a star. |
| Inner shadow | A shadow cast inside the shape — recessed, letterpress. |
| Glow | Light leaving the layer — in its own colours by default. |
| Long shadow | A solid trail cast off the silhouette, flat-poster style. |

### Light & Optics

| Effect | What it does |
| --- | --- |
| Shine | A band of light that travels across the layer. |
| Light rays | Volumetric shafts thrown off the layer's own bright areas. |
| Lens flare | The camera's own answer to a bright point — streak, halo, ghosts. |
| Lightning | A live electric arc — between two points, along a path, or across a shape. |
| Fog | Haze that thickens with distance, from the footage's depth. |

### Blur & Sharpen

| Effect | What it does |
| --- | --- |
| Layer blur | Softens the whole layer, evenly. |
| Sharpen | Unsharp mask — brings detail back after a scale or a blur. |
| Directional blur | Smears the layer along one angle — speed and motion. |
| Zoom blur | Radial streaks out of a point — a dolly-in, a punch. |
| Spin blur | Smears around a centre instead of out from it. |
| Lens blur | Focus at a depth: what is nearer or farther goes soft, as a real lens would. |

### Color

| Effect | What it does |
| --- | --- |
| Adjust | The quick filter block: brightness, contrast, saturation, hue. |
| Vignette | Darkens the corners — the photographic edge falloff. |
| Grade | A colour node graph — correctors, qualifiers, windows, tracked mattes. |
| Color grade | A full grading node: wheels, balance, exposure, looks. |
| Gradient map | Remaps brightness onto a three-colour ramp — duotone, any look. |
| Posterize | Quantises the layer to a few levels, with a dither that saves it. |
| Fill & gradient | Paints a colour, a ramp or a picture inside the layer's own shape. |

### Stylize

| Effect | What it does |
| --- | --- |
| Stroke | An outline traced around the layer's silhouette. |
| Chroma key | Cuts one colour out of the footage — green screen, per card. |
| Halftone | Redraws the layer as ink on a grid — and lets the ink scatter. |
| Pixelate | Resamples onto a coarse grid — mosaic, or an LED sign. |
| Bevel & emboss | Lights the layer's own edge as a slope — chisel, pillow, stamp. |
| Behind | Puts this layer behind what stands in front of it in the footage. |

### Distort

| Effect | What it does |
| --- | --- |
| RGB split | Pulls the red and blue channels apart — lens fringe, glitch. |
| Bulge | A lens you can move over the layer — magnify or pinch. |
| Wave warp | A travelling wave folded into the layer — flags, jelly, heat. |
| Twirl | Spins the middle and leaves the edge alone. |
| Lens distortion | Barrel and pincushion, with the fringing that comes with them. |
| Goo | Shapes swell toward each other and fuse where they meet. |
| Line boil | Hand-drawn life — lines redraw themselves on their own frame rate, like cel animation. |
| Roughen edges | Chews the layer's outline — torn, burnt, chalky, rusted. |
| Glitch | The signal failing — bands tear, channels split, blocks swap. |

### Space

| Effect | What it does |
| --- | --- |
| Gravitational lens | Bends what is behind it like a black hole — a shadow, a photon ring, an Einstein ring. |
| Shockwave | A travelling ring that bends what is behind it — a blast, a supernova, a gravitational wave. Key its radius. |
| Star | A boiling photosphere with a corona, coloured by its temperature. Put it on a circle. |
| Starfield | A real night sky — thousands of stars, a few bright ones with spikes, twinkling. Put it on a full-frame rectangle. |
| Nebula | Glowing clouds of gas with dark dust lanes. Put it on a full-frame rectangle. |

### Texture

| Effect | What it does |
| --- | --- |
| Surface | Makes the picture out of a real material — paper, felt, clay, foil, chrome, neon, glass — and morphs between them. |

Use [layer effects](effects/layer-effects.md) on individual layers and [adjustment layers](effects/adjustment-layers.md) to apply a stack across a group of layers or a whole frame. Save a stack as a **Look** to reuse its cards and blend the result with one Mix control. See [Color grading](effects/color-grading.md), [the Color page](effects/color-page.md), and [Chroma key](effects/chroma-key.md) for dedicated workflows.

## Audio effects

### EQ & Filter

| Effect | What it does |
| --- | --- |
| Equalizer | Shape the tone — cut rumble, lift presence, tame harshness. |
| Filter | One resonant filter to sweep — wah, wobble, through a wall, opening into the drop. |

### Dynamics

| Effect | What it does |
| --- | --- |
| Compressor | Hold the level steady — and the limiter that stops peaks dead. |

### Space

| Effect | What it does |
| --- | --- |
| Reverb | Put the sound in a room you can see and resize. |
| Echo | Distinct repeats that fade — slapback, tape, ping-pong. |
| Stereo | Width and position — mono to extra-wide, left to right. |

### Modulation

| Effect | What it does |
| --- | --- |
| Chorus | A drifting copy — chorus, flanger, vibrato, a wider double. |
| Phaser | Notches swirling through the sound — space-age, liquid. |
| Tremolo | The level or the position swung by a rhythm — tremolo, auto-pan, helicopter. |

### Character

| Effect | What it does |
| --- | --- |
| Saturator | Analogue warmth and drive — tape, tube, or outright fuzz. |
| Ring mod | The sound times a tone — robots, metal, aliens. |
| Bitcrush | Fewer levels, narrower band — 8-bit games, old radios, broken speakers. |

See [Audio effects](effects/audio.md) for gain, fades, independent pitch, and the parametric EQ.

## Motion tracking and 3D camera tracking

- **Point, object, surface, and outline tracking** follows image features so you can attach graphics, stabilize footage, or move a mask, blur, or color grade with the subject. [Motion tracking](effects/tracking.md)
- **3D camera tracking** estimates the camera move and focal length. Choose **Make 3D scene**, set the floor, origin, and scale, then place titles or models into the shot. [3D camera tracking and matchmoving](effects/tracking.md#3d-camera-tracking-and-matchmoving) · [3D worlds](3d.md)
- **Depth tracking** gives effects a depth map for fog, depth-based lens blur, foreground occlusion with Behind, or grading by distance. [Depth compositing](effects/tracking.md#depth)

---

[Previous · Scripts](scripts.md) · [Next · Layer effects](effects/layer-effects.md)
