# Everything AtomCut does

[Documentation index](README.md) · [Read on atomcut.net](https://atomcut.net/docs/features)

Explore the features available in AtomCut on the web and desktop.

## AI agents

- An agent that designs, animates and edits on the canvas
- Any model: Claude, GPT, Gemini, Grok, DeepSeek, Mistral, open and local models
- Sees its own renders and motion; steer it mid-task
- One undo per request, rewindable from the chat
- Draw and edit images, shoot and edit video
- Voiceovers, sound effects, music, voice clean-up
- Cut out subjects (image and video), upscale
- Remove pauses, word-synced captions, lyrics timed to audio
- Right-click AI actions and Generate with AI
- Drive it from Claude Code or any MCP agent
- Agents track footage, solve cameras and find depth
- Skills, design systems and instructions you can add

## 3D worlds

- Worlds as comps: meshes, cameras, lights — every layer keyed like 2D
- Any 2D layer in 3D: text, shapes, images, video, comps
- [3D camera tracking](effects/tracking.md#3d-camera-tracking-and-matchmoving) turns moving footage into a 3D scene where you can place titles and models
- Relief: a photo stood up in 3D by its own depth
- Thickness with bevels; exact outlines or fast slabs
- Materials: gold, chrome, glass, neon, toon and more
- Line art on any object
- Modifiers: subdivision, mirror, array, bevel, bend, twist, wave, displace…
- Curve, shrinkwrap, hook and lattice deforms
- Edit mode: extrude, inset, loop cut, knife, bridge, spin, proportional editing
- Sculpt mode: draw, clay, inflate, crease, smooth, flatten, pinch, grab
- Draw mode: strokes in space or on surfaces, fill, erase; paint straight onto objects
- Pen-tool point editing for 3D drawings: smooth/corner, handles, extrude, merge, join
- Scatter copies over any surface
- Motion paths through space
- Character rigs bending meshes and pictures; Child Of, IK with poles, look-at and follow
- Physics in 3D: meshes and picture planes as bodies, fields as objects, joints
- Bloom, depth of field, contact shadows, mirror floors, motion blur
- Export glTF/GLB with motion, USDZ, OBJ, STL, PLY
- Blender keymap by default

## Canvas &amp; vector

- Infinite canvas, pages and artboards
- Every frame a timeline, a flipbook or a static design, switchable without loss
- Static designs: thumbnails, posters, carousels, e-book pages
- Bézier pen with per-node corner rounding
- 43 vector brushes, pressure-sensitive
- Simulated watercolour: wet bleed, granulation, drying
- Procedural brush tips and paper grain
- Strokes as a pipeline: trim, dash, wave, taper, markers
- Icons: 208 open-source sets, 337,000 icons, dropped as vector layers
- Draw On: strokes ink themselves in, together, one by one or staggered
- Every icon's layers remember their set and licence; export lists the credits
- Parametric shape tools
- Vector pieces separate into their own layers
- Segment-level path editing
- Boolean composite groups with their own fill, stroke and effects
- Auto layout: infer a row, column or grid from a selection, gap and all
- Masks, track mattes and layer feather
- Crop and border radius on anything
- Rulers, guides and smart snapping
- Align, distribute and isolation mode

## Timeline &amp; editing

- Multi-track NLE timeline
- Trim, roll and ripple edits
- Cut transitions with audio crossfades
- Groups are clips: their own rows, trim to show or hide, drag in and out freely
- Nested compositions and precompose
- Components with synced instances
- Adjustment layers with scoped reach
- Markers, work ranges and looping
- Speed ramping, reverse and time-stretch
- Per-comp frame rates that nest correctly
- Preview cache that keeps layers or whole frames, with a ready-to-play bar
- Preview quality from Full to ⅛, with an Auto that plays in time
- Real-time or every-frame playback
- Several projects open in one workspace

## Animation

- Keyframe any property, including on/off
- Record mode keys every edit you make
- Any size in comp or screen units (fw, %, spx, vw) with clamp() limits, steady through any zoom
- Curve editor and dope sheet
- Motion paths with spatial tangents
- Easing presets, custom cubic-béziers and hold keys
- Simplify keys baked on every frame into a few eased ones
- Layer in and out animations
- Shape morphing
- Character rigs: bones that bend art, IK, controls with limits, weight painting
- Switches for eyes, mouths and hands; living blinks
- Behaviors: lip sync, blink, glance, breathe, sway, nod, cycles and state machines as an editable stack
- Every pose block on the timeline is a clip: trim, roll, split, slide and override
- Physics on any layer: real-outline colliders, stackable wind / vortex / attract / turbulence / drag forces, pins, ropes, springs
- Physics through the bones: rigged pieces swing from their joints, spring bones that follow the pose, ragdolls, joint limits as stops
- Particles in the simulation: sparks, smoke, rain, snow, confetti, fireworks with sub-emitters, sparks on every hit
- Collision sounds and sound sets: hits that play a melody and build to a keyable climax
- Sound kits from your own recordings: takes in turn, tuned to a scale, soft and hard layers
- Physics exact on every frame — scrub, loop and export with nothing to bake
- Frame-by-frame flipbook with onion skinning
- Node graphs and expression drivers
- Modulators, typed variables, cross-layer refs
- Scripts: JavaScript on every command, saved with the project, re-run to rebuild

## Text

- Per-character styling
- Text on a path: bind text to a shape's outline, slide it in laps
- Kinetic type looks, previewed as the real animation
- One colour dial recolours a whole look
- Scoped range and caption-focus overrides
- Per-glyph shadow, glow and extrude
- Per-glyph typing sound
- Captions with timed words
- RTL, bidirectional text and Arabic shaping
- Text to editable vector outlines

## Effects, colour &amp; sound

- [Stackable, keyframeable visual effects](effects.md#visual-layer-effects)
- The same stack on the whole frame, as a final pass
- Shadow, glow, blur, motion blur, RGB split
- Light rays, lens flares, travelling shine, live lightning
- Bulge, wave, twirl, lens distortion, roughen edges, glitch
- Halftone, pixelate, bevel, posterize, gradient map
- Liquid glass that refracts the real backdrop
- Materials on flat art: felt, clay, chrome, neon, stained glass, foil and 21 more, morphing one into the next
- 35 Texture looks in one click, from Riso print to CRT phosphor
- Film grain, damage, scanlines, vignette, sharpen
- Lift / gamma / gain colour wheels
- Color page: grade node graphs, colour qualifiers, trackable power windows
- Waveform, parade, RGB histogram and vectorscope
- Chroma key and one-click background removal
- Tracking: outline anything and it tracks both ways; fix one frame and its neighbours follow
- Stick layers and text to a track, stabilize, or blur and grade a moving region
- Depth on any video or photo: fog, lens blur and rack focus, titles behind the subject
- Grade by distance with depth windows
- 4,555 CC0 sound effects, searchable in the studio
- [Audio effects](effects.md#audio-effects) including EQ, compressor, reverb, echo, and modulation
- Keyframed gain, fades, pitch and keep-pitch
- Pattern fills, gradients and linked styles that inherit
- Glass-loupe eyedropper and blend modes

## Ship &amp; extend

- MP4, WebM, GIF and PNG sequence
- PDF: vector where it can be, pixel-exact where it can't
- Links on any layer or run of text — to a website, a frame, a page, a layer or a plugin — that click through in the PDF, with bookmarks per frame
- Several frames at once, in the order you pick them
- Transparent and per-layer exports
- SVG, and Lottie with fidelity reports
- Audio-only bounce
- Asset library with live previews
- Plugin SDK — the document is the API
- A branded cursor set, with resize and rotate at the real on-screen angle
- Full touch and tablet support
- Long-press menus and two-finger gestures
- One workspace at every screen size
- Typed, versioned document format
- Works offline, saves locally
- Crash-resistant runtime: cancellable background work, and an error console

---

[Previous · Quick start](quick-start.md) · [Next · Projects & Community](projects.md)
