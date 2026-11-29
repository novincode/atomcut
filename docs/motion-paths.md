# Motion paths &amp; curves

[Documentation index](README.md) · [Read on atomcut.net](https://atomcut.net/docs/motion-paths)

Two related but distinct things live here: motion paths shape where a layer travels on stage, curves shape how fast it gets there. Both build on the keyframe engine covered in [Keyframe anything](keyframes.md).

![Bézier easing curves with editable handles in AtomCut](../assets/studio-curves.webp)

## Motion paths

A position keyframe can carry spatial tangents — an `in` and an `out` handle, the same tangent-in /tangent-out model Lottie uses for bezier motion paths. Either side can be `null`, which means linear (no curve, no handle) on that side.

The tangent offsets are relative to the keyframe's own position, in frame pixels, so dragging the anchor point carries its handles along with it — they don't need separate re-adjustment afterward.

In practice: give a layer two or more position keyframes and its literal path appears on the canvas as a Bézier curve. Grab and reshape it directly, exactly like editing a vector path with the [pen tool](canvas.md).

## Curves &amp; easing

![An S-shaped easing curve with a shallow start, steep middle, and shallow finish](../assets/easing-curve.webp)

_The rate of change is slower at the beginning and end and faster through the middle._

The curves panel shapes _how fast_ a property moves between keyframes, not where it goes. Drag a keyframe's tangent handles to bend real Bézier eased curves; hold `⇧` while dragging to lock the handle's time, which constrains the drag to change only the easing steepness rather than retiming the keyframe. Easing presets can be applied to a whole selection of keyframes at once.

Properties that aren't numeric — text content, discrete values — show as a dope sheet instead of a curve: blocks you can retime, since there's nothing to interpolate smoothly.

Motion paths move a layer through space; a related but separate idea, [morphing](morphing.md), reshapes a layer's own geometry over time. Neither is the same as [text on a path](text-on-a-path.md), which binds a text to a shape's outline rather than keyframing a trajectory across the stage.

---

[Previous · Text on a path](text-on-a-path.md) · [Next · Morphing](morphing.md)
