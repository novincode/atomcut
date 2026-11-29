# Layer effects

[Documentation index](../README.md) · [Read on atomcut.net](https://atomcut.net/docs/effects/layer-effects)

Text, images, footage, shapes, paths, nested compositions, and captions all support visual effect stacks. The available cards depend on the selected layer. Animate effect settings in the timeline or drive them with expressions and trackers.

## Add, reorder, keyframe

Add an effect from the inspector's effect menu on a selected layer; it drops in as a card in a reorderable stack. Drag a card up or down to change the order it processes in — each effect runs on the output of the one below it, so a blur above a colour grade softens the graded result, not the source. Every field on every effect keys the same way as any other property, including whether the effect is on — see [Keyframe anything](../keyframes.md).

## Presets, not parameter archaeology

Every card opens on a default that already reads on screen, and ships with presets on the same picker the rest of the app uses — pick a look, then take it apart. Save your own from any configured card and it appears beside them.

## The catalog

[Browse every visual effect by category in the Effects catalog](../effects.md#visual-layer-effects). The same names appear in the editor's effect palette.

## You only download what you use

The everyday cards — shadows, blur, glow, stroke, the adjust block — are in the editor from the start. Every other family loads as its own chunk the first time a document actually uses one, so a project with no lightning in it never pays for the lightning engine.

## On the whole frame

With nothing selected, the frame's inspector carries the same stack — grain, a grade or a vignette over the finished picture. It is the same cards, on an [adjustment layer](adjustment-layers.md) that reaches everything, so it is a real clip you can trim, animate and scope rather than a hidden frame setting.

## Driven by a tracker

A tracked region can generate its own scoped effect: one click gives you a “Blur region” or “B&amp;W region” that follows the tracked object automatically, feather and all. See [Motion tracking](tracking.md) and [Adjustment layers](adjustment-layers.md).

## Feather, crop &amp; radius

Feather, crop and border radius clip and soften a layer at the same seam this effect stack renders through, so they compose with any effect above for free. See [Compositing &amp; clipping](../compositing.md).

---

[Previous · Overview](../effects.md) · [Next · Color grading](color-grading.md)
