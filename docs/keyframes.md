# Keyframe anything

[Documentation index](README.md) · [Read on atomcut.net](https://atomcut.net/docs/keyframes)

The keyframe engine is the heart of AtomCut. If a property has a value, you can animate it — numbers, colors, gradients, effects, geometry, even the text content.

![Keyframe curves in AtomCut’s curve editor](../assets/studio-curves.webp)

## Two ways to key

- **Manually** — click the ◆ diamond next to any property in the inspector to add a keyframe at the playhead.
- **Record mode** — arm it, then just edit. Every change you make plants a keyframe at the current time. This is how you animate things that have no obvious slider.

## Value types

Keyframes are value-typed: numbers interpolate, colors blend in RGBA, discrete values (like a font weight or the text itself) hold. So a gradient stop, a shadow's blur, or an EQ band can all animate the same way a position does.

## Easing &amp; curves

Open the **curves panel** to shape motion with real Bézier eased curves — drag tangent handles, lock time with `⇧`, or apply easing presets to a whole selection. Non-numeric tracks show as a dope sheet you can retime.

**Hold** is an easing too: the value waits for the next key, then cuts on that frame. One key per switch, for showing, hiding or stepping a drawing. Lottie export keeps it.

## Keys that stay editable

A key is a pose you can grab, so a move is two keys and a hop is one curved position key. Agents work the same way: they throw a hop as a single arc, key a camera as a pan and a zoom, and check a comp for tracks keyed on every frame. Tracks like that (from an old build or an import) can be simplified back into a few eased keys that play the same.

## Motion paths

Position keyframes carry spatial tangents, so a layer can follow a curved motion path on the canvas — drag the path handles like any Bézier. See [Motion paths &amp; curves](motion-paths.md) for the full picture, including the curves panel.

## Morphing

Path geometry is keyframeable too: key one shape, retime, reshape, and AtomCut morphs the anchors and handles between them — Rive-style shape morphing, built in. More at [Morphing](morphing.md).

New to this? Start from the [Quick start](quick-start.md).

---

[Previous · 3D worlds](3d.md) · [Next · Text animation](text-animation.md)
