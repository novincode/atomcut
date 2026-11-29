# Characters &amp; rigging

[Documentation index](README.md) · [Read on atomcut.net](https://atomcut.net/docs/rigging)

A rig is a group with bones. Everything in it follows the bones on its own — pieces ride them, one-piece art bends — and the bones animate like any other property.

## Make a rig

Select the character's layers and choose **Make rig** from the right-click menu, or press `J` for the **Bone tool** and start drawing. Draw bones through the art, joint to joint: shoulder to elbow, elbow to wrist. Drag from a bone's tip to chain the next one; drag a joint to move it; `⌫` deletes. While the Bone tool is on, the character shows at rest. To join two pieces, draw one bone from the first into the second: the second hangs from the first and turns about it, like a clock hand on its face.

## The art follows by itself

There is no bind step. A piece one bone runs through **rides** that bone whole and stays crisp — a cut-out arm, a hand, a hat. A piece several bones run through **bends**: a sleeve, a drawn body, a photo, even a line of text. Vectors bend as real vectors, sharp at any zoom. The sidebar's **Follows bones** says what each layer does, and changes it — ride a chosen bone, bend, or ignore the rig.

## Pose and Setup

The Rig section has two modes. In **Pose**, drag the art itself: a piece turns its bone about the joint and stays attached, and the piece the rig hangs from carries the whole character. In **Setup**, the character is at rest and bones and art move apart — drag a joint and the art stays, drag a piece and its bone stays. Setup shows in the bar above the canvas; `Esc` goes back to posing.

## Posing

Drag a bone to turn it, drag its tip to reach (the bone above turns too — the elbow keeps its side), or pick bones and use `G`, `R` and `S`, typing a value and `X`/`Y` to lock an axis. With Record on, every pose keys. Each bone's rotation, move, stretch and thickness is an ordinary property: key it, ease it, drive it with an [expression](expressions.md), wire it on the node board. Give a piece a body and its bone swings on its own — see [physics](physics.md).

## Controls

A **control** is a bone you grab rather than a bone that bends: the Bone panel's **Control…** menu makes one a **slider**, a **pad**, a **dial**, an **IK target** or a **mover**. Its shape draws on the canvas, its **limits** draw the track or box it can travel, and nothing — not a key, not an expression — can push it past them. Give a forearm **Reach** toward an IK-target control and animate the hand with one handle. Limits also keep a knee from bending backwards.

Wire a control to anything with `bone()`: on a mouth's _Show_, `map(bone("Face", "Mouth", "y"), 0, 40, 0, 3)` picks a shape as the control moves.

## Eyes, mouths and hands that swap

A **switch** is a group that shows one member at a time — an eye open, half and shut; a mouth's shapes; a hand's poses. Select the states and choose **Make switch**. Pick the one that shows in the sidebar, or with the dot beside it in the layers panel; with Record on it keys, so a blink is two keys. Turn on **Blink** and the eye blinks on its own, at a living, uneven rhythm that replays the same every time. Build a mouth set as a [component](components.md) with a variant per sound and it becomes a switch of all of them in one step — ready for lip sync.

## Weights

Automatic weights follow the art's silhouette, so two legs never pull on each other, and soften around joints by the rig's **Blend**. When a joint creases or a patch follows the wrong bone, **Paint weights** shows how much the chosen bone pulls — blue nothing, red all — and paints it: add, subtract, set or smooth. `⌥`-click picks the bone pulling hardest under the brush. Paint is kept as strokes, so it survives resizing the art.

## In 3D

The same rig works in a [3D world](3d.md): bones bend meshes through their points and 2D layers standing in the world as pictures. In the viewport, drag a bone to turn it about your line of sight, its tip to aim it, a control to move it. The **3D** button carries a flat character into a world exactly — bones, keys and limits included.

---

[Previous · Talking characters](characters.md) · [Next · Physics](physics.md)
