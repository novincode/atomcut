# Motion Tracking, 3D Camera Tracking & Depth

[Documentation index](../README.md) · [Read on atomcut.net](https://atomcut.net/docs/effects/tracking)

Put things in the shot. A tracker learns something about your footage once — where a thing goes, where the camera went, how far each pixel is — and anything in the project can use it.

![AtomCut’s tracking tools on a video clip](../../assets/studio-tracking.webp)

## Track something

Open the **Track** tab on a video or picture and draw around what you want to follow: a box, an oval, a polygon or a pen outline. It starts tracking both ways from the frame you drew on, and you watch the outline ride the footage. Pause, stop, carry on where it stopped. Switching tabs doesn’t stop it.

Pick what it follows by the job — **Point**, **Object**, **Surface** (a flat thing in perspective, like a screen or a sign) or **Outline** (a shape that bends) — and how hard it looks with one Speed dial. The method and every other setting are under Advanced.

A strip under the clip on the timeline shows what’s tracked, where it’s shaky and where you fixed it.

## Fix one frame

Where it drifts, drag the outline back onto the subject. The stretch around your fix re-tracks by itself and lands on it, and the fix is kept through every later re-track. If the subject leaves the frame, the track holds at the edge instead of running off.

## Use it

- **Text** or any layer stuck to it — the Follow section on any layer picks a tracker, and how much of its turn, size and perspective to take, with smoothing and an offset.
- **Stabilize** — the footage moves against the track, so the tracked thing holds still.
- **Blur or grade a moving region** — a face blur, or a [Color page](color-page.md) window that rides the subject.
- **Any field** — `track("Face").position`, `.rotation`, a surface’s corners, in an [expression](../expressions.md), or a Track node. Drag from a property’s key button onto a tracker to link it.
- **Bake to keys** when you want ordinary keyframes you can edit by hand.

Trackers belong to the footage. Split, trim or speed up the clip and they stay glued to it; drop the same footage again and it’s already tracked. The tab lists everything that reads each tracker.

## 3D camera tracking and matchmoving

Add a **Camera** track to moving footage and AtomCut works out where the camera went and what lens it used — Moving for a dolly or a handheld walk, Tripod for pans and tilts, or Auto.

**Make 3D scene** turns the solve into a [3D world](../3d.md) with your footage behind it, on the same clock. Click three points on the floor to level it, one for the origin, two to set real-world scale. Then stand a title on a wall or a table and it stays there as the camera moves.

The solve finds the focal length but assumes a normal lens: a fisheye or very wide shot solves with more error at the edges.

## Depth

Add a **Depth** track to any video or picture and every pixel knows how far it is from the lens. It runs on your own machine (on the GPU when there is one) and stays steady across a shot. The model downloads the first time you use it, once.

- **Fog** thickens with distance.
- **Lens blur** focuses at a depth. Key the focus to rack it.
- **Behind** tucks a title behind whatever stands in front of it.
- **Grade by distance** — a grade window can be a band of depth: cool the background, lift the subject, nothing to draw.
- **Relief** stands a photo up in 3D, shaped by its own depth, with near, far and curve.

Add any of these to footage with no depth yet and the card offers to find it.

## Agents

The agent tracks too. `track_create` draws a tracker of any kind, including `camera` and `depth`; `track_analyze`, `track_inspect`, `track_correct` and `track_follow` run, check, fix and use it. `track_scene` builds the 3D scene, sets floor, origin and scale, and stands text in the shot from points the agent picks on a rendered frame. See [AI agents](../ai.md).

---

[Previous · Chroma key](chroma-key.md) · [Next · Adjustment layers](adjustment-layers.md)
