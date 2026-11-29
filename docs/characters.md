# Talking characters

[Documentation index](README.md) · [Read on atomcut.net](https://atomcut.net/docs/characters)

Give a character a voice and it talks. It blinks and breathes before you animate anything — then you direct it.

## Make character

Select your character and choose **Make character** from the right-click menu, or open the **Character** tab. AtomCut reads the parts by their names — eyes, pupils, brows, mouth, hands, in any language and in the conventions of other character tools — and turns on **blink**, **breathe**, a **nod** and **talk**. It blinks once to say it worked. A flat picture with no names asks you to click the mouth and each eye. Every behaviour is a toggle in the **Behaviors** section; running it again changes nothing.

## Lip sync

Put a voice on the timeline and pick it in **Voice**, or type a line and press `Enter` — the built-in **Test Voice** speaks it offline. The mouth follows the audio live: move, trim or speed up the clip and it stays in sync, with nothing to regenerate. The engine is chosen for you: a voice that knows its own words (the Test Voice, or a speech service that reports timing) is exact; a script or a transcript is aligned to the audio; anything else is listened to. **Feel** and **Energy** tune how the mouth moves. Fix a shape by hand and the fix stays with that syllable; **Bake to keys** when you want every key yourself. Open the **Lip sync** card to see the **mouth map**: each of the nine mouth shapes with the drawing it shows, the one sounding at the playhead lit. Hover a shape to preview it; click it to use any pose instead.

## Behaviors

A character's life is a stack, like effects: **Lip sync**, **Blink**, **Glance**, **Breathe**, **Sway**, **Nod**, **Cycle** (an idle, a walk) and **State machine**. Add one from presets or search, drag to reorder, mute or delete it, and key any of its settings. Where two are active the lower one wins; where none is, your keys show.

## Edit the performance like clips

Open the character on the timeline and every lane's blocks are clips: click to pick one (`⇧` adds), drag to slide it, drag an edge to trim — the edge two blocks share rolls both, and `⌥` trims one alone. **Split** (`⌘B`, or whatever you bound it to) cuts the picked block at the playhead; `1`–`9` give it another pose. On a syllable or a blink each edit is an override the behavior keeps when it regenerates — solid, with a pin; right-click → **Back to automatic**.

## Right-click a character

Its menu has every pose set (pick one at the playhead), its behaviors (on, off), its rig (pose, set up, draw, reset) and its parts — each edited the way that part edits: a drawing in place, a nested comp opens. Right-click a bone for its own verbs at the top: pin, IK or FK, parent.

## Poses — mouths, eyes, brows, hands

The **Face pad** shows every part's poses as pictures of your character. Click one to key it at the playhead; hover to preview it on the stage. A pose can swap a drawing, morph a shape or move bones — or all three — and the blend between poses eases at the speed you set. Lip sync, blinks and state machines all choose poses the same way, so one mouth works with every source. Tiles frame the part they change; the pose that shows is marked, and marked _modified_ when you changed it by hand. A set can morph or swap between poses, with its own timing per pair — a blink shuts fast and opens slow.

## Edit a pose's drawing, add any part

Right-click a pose tile → **Edit drawing**: the character holds that pose on the canvas and you are inside its drawing, its shapes yours to edit. A drawing belongs to its pose everywhere it is used; to keep the original, choose **New drawing from this** first and redraw the copy. Picking a pose changes the selected blocks, or the one under the playhead — with Record on, from the playhead onward. **New set → From a layer** makes any part a part with states: a tail, ears, a cape.

## Shape keys, 2D and 3D

A path or a 3D mesh can morph between drawn shapes. Add a key in the **Shape keys** section, edit it on the canvas while _Editing key_ shows above the stage, and its weight becomes an ordinary animatable value. Import a 3D avatar with blendshapes (ARKit, VRM, Ready Player Me) and one click builds its mouth and eye poses — it talks like any other character.

## Two of the same character

Make the character a [component](components.md) and right-click any of its fields → **Expose as input**. Every copy keys its own inputs: two copies can wear different moods, speak different lines (an input can point at a voice in the scene) and blink out of step. A component made in a 3D world stays 3D: placed in a world it is real objects, lit by the world it stands in.

## State machines

A **state machine** decides which pose shows when — _Waving_, then _Talking_ while the voice speaks, _Idle_ when it stops. Add a **State machine** behavior and it starts with a state per pose; its card lists the states — rename them, pick each one's pose, watch the running one light up. On the board, states are cards, transitions are arrows with their conditions, and the current state lights up as you scrub. It is exact on every frame, so it exports the same as it plays. The **Code** tab shows the machine as a script; edit it and press **Run** to rebuild the board.

## Perform

Press `⇧P` to perform. Drag a control while it plays and the motion becomes clean keys; press `1`–`9` to trigger poses. With `R` off it is a rehearsal and nothing is written; each take is one undo.

## Rigs that look and mirror

Pupils can **look** at a target and heads **track** one. Name bones with a side (`Arm.L`, `left arm`, `L_hand`) and **Symmetrize** builds the other side, **Mirror pose** flips it. IK keeps every joint inside its limits. See [rigging](rigging.md) for bones, weights and controls.

---

[Previous · Morphing](morphing.md) · [Next · Characters & rigging](rigging.md)
