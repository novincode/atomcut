# Physics

[Documentation index](README.md) · [Read on atomcut.net](https://atomcut.net/docs/physics)

Any layer can fall, collide, tumble, be blown about and be held — in a flat comp and in a 3D world alike. It is exact on every frame: scrub, loop and export freely, with nothing to bake.

![Physics scene with selected objects and inspector in AtomCut Studio](../assets/studio-physics.webp)

## Make something fall

Right-click a layer and choose **Physics › Falls**, or open its **Physics** tab (beside Design, Effects and Animate). It drops from where it is, lands on the comp's bottom edge and settles. **Fixed** makes a collider others land on — a shelf, a ramp, a frame. **Pushes** makes a layer move by its own keys and shove whatever is in its way.

## It collides on what it is

A rectangle is a box and a circle a circle — but a star lands on its points, a word on its letters, and a sticker on the edge of its picture. The selected body's collider is drawn dashed on the canvas, so you can see what it will land on. **Shape** picks something else: a box, a ball, the hull (the outline without its dents, fastest) or the exact outline — or **Edge**, the line alone, so balls bounce around inside a ring. A line drawn with the pen is already a wall: a ramp, a funnel, a deflector. A group is one body of everything in it.

## Throw it

A layer keyed moving when physics starts keeps that motion — key a throw, start physics at its end, and it flies on. **Push** and **Spin** add a start velocity and turn of their own. **Bounce**, **Friction** and **Air** make it rubber, wood or paper; **Mass** decides who moves whom. **Follow** pulls it back toward its own keys: a little is jiggle and overshoot, a lot is a firm hold that only sags.

## On the timeline

A body is there while its clip is. It enters where its keys put it when its clip starts, and leaves when the clip ends — so when a shelf's clip ends, whatever stands on it falls. Clips at different times never touch.

## Forces

**+ Clip › Force field** adds a null with a force on it. Forces are a stack, like effects: a **wind** blows along the layer's arrow (turn the layer to aim it), **attract** pulls things in (or pushes them out), a **vortex** swirls them around, **turbulence** gusts every way, **drag** slows what passes through. Stack as many as you like — two winds at different angles, a vortex inside a drag — reorder, mute and duplicate them, and key any number: a gust is two keys. Any layer can carry forces: make the fan picture itself the wind.

## Particles

Particles are a stack on any layer, like forces: start from a look — sparks, fountain, smoke, rain, snow, confetti, dust, fireworks — and change two or three things. They live in the same simulation: they fall, feel every force and bounce off every body and wall. On a falling ball they ride it (a comet trail, a smoking rocket); **On hit** sprays where it lands, harder hits throwing more. A particle can burst again as it dies — a firework shell's bloom and crackle — or splash where it lands. Particles keep their own opacity: fade the effect on its card.

## Gravity and black holes

A **Gravity well** pulls by inverse square, so things really orbit, slingshot and fall in. Give it a **horizon** and whatever crosses it is gone; give it **spin** and a disk spirals in. Emit from a ring and launch particles **in orbit**, and colour them by **temperature**: the inner edge burns white, the rim glows ember. **Tilt** the disk to see it from the side and turn on **lensing**: its back arches over the hole, a second image hangs underneath, and the side coming toward you burns brighter. Add the [Gravitational lens](effects/layer-effects.md) effect for the shadow and the bent sky behind it.

## Collision sounds

A body's **Collisions** sound plays on the exact frame of every hit, louder the harder it lands. Pick a **sound set** and a ring of balls plays one melody instead of one tick; set **Builds** to **With the hits** and it climbs — higher, brighter, heavier — to the busiest moment, or key **Climax** to peak exactly on the explosion. Many balls are mixed as one stream, so a dense ring never turns into a roar.

For a real instrument, build a **Kit** from your saved hit sounds: the takes play in turn, never the same one twice in a row. Give each take its note and one recording plays the whole scale; mark takes for soft or hard hits. Set **Climbs** to **In weight** and the build keeps its pitch: notes ring shorter, a low weight joins under the hits, and each ball sounds from where it struck.

Fast small bodies never slip through a wall: the simulation takes finer steps when something moves that fast (**Guard**, on for new comps).

## Joints

The **Joints** section holds a body to the comp or to another body: a **pin** swings (a hanging sign, a pendulum, a door), a **weld** makes one piece, a **rope** stays within its length, a **spring** pulls back and bounces. Joints show on the canvas as lines with their pins.

## Rigs

In a [rig](rigging.md), a body acts through its bone. A piece that falls swings from its joint — a clock hand let go, a hanging lamp, a tail — and whatever hangs off it rides along. Under a keyed arm, a dangling hand trails behind it with no keys of its own; add **Follow** and it springs back to the pose, like hair or ears. Make the rig itself fall and the whole character tumbles, limbs flopping. A bone's rotation limits are its hinge's stops: a door that opens so far, a head that nods but never spins.

## The simulation

Each comp has its own: **Gravity** (981 is Earth; 0 floats), when it **starts** (before that, layers are where their keys put them), a **Floor**, **Walls** that keep everything in frame, and **Speed** for slow motion. Edit anything and it re-runs from the start — the rest of the time, every frame reads a stored result.

## In 3D

The same tab in a [3D world](3d.md): meshes and the 2D layers standing in it fall onto the ground, forces ride objects you place and aim, joints hold in space, and a rigged figure's pieces swing from their bones.

## With AI

Agents have the same verbs — `physics_body`, `physics_force`, `physics_joint`, `physics_scene`, `physics_emit`, `physics_inspect` — so “drop the title in letter by letter and let the wind take the last word” is one request. See [AI agents](ai.md).

---

[Previous · Characters & rigging](rigging.md) · [Next · Sizes & units](units.md)
