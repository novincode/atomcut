<p align="center">
  <img src="assets/atomcut-masthead.webp" alt="The official AtomCut mark and wordmark on graphite with orange and pink acrylic arcs" width="1000">
</p>

# AtomCut Studio

AtomCut is a motion design and video editor for the browser, macOS, Windows, and Linux. Draw on an infinite canvas, edit footage and sound on a multitrack timeline, and animate the same layers with keyframes and Bézier curves. Projects save on your machine, and you can start without an account.

<p>
  <a href="https://app.atomcut.net"><img src="assets/open-studio.png" alt="Open Studio in your browser" width="204" height="52"></a>
  <a href="docs/README.md"><img src="assets/read-the-docs.png" alt="Read the AtomCut documentation" width="164" height="52"></a>
</p>

[Download AtomCut](https://atomcut.net/download) · [Watch on YouTube](https://www.youtube.com/@atomcut) · [Release notes](https://atomcut.net/changelog)

<a href="assets/studio-black-hole.webp"><img src="assets/studio-black-hole.webp" alt="AtomCut Studio editing a black hole animation, with the Agents panel on the left, canvas in the center, Properties on the right, and keyframes in the timeline below" width="1000"></a>

*The black hole film open in AtomCut Studio. The agent, composition, animated properties, and timeline are visible in the same workspace. [Watch the film and read the production breakdown.](https://atomcut.net/blog/claude-black-hole-atomcut-mcp)*

## Animate, edit, and finish in one project

### Motion graphics and kinetic typography

Animate position, color, effects, gradients, or individual points on a vector path. Adjust timing in the dope sheet and shape acceleration in the curve editor. Reveal text by letter or word and give each reveal a synchronized sound. Use nested compositions and synced components to reuse a title, scene, or graphic across a project.

[Keyframes](docs/keyframes.md) · [Motion paths and curves](docs/motion-paths.md) · [Text animation](docs/text-animation.md) · [Components](docs/components.md)

### Video editing, tracking, and audio

Trim, split, ripple edit, retime, and arrange footage across multiple tracks. Attach a graphic to tracked footage, isolate a subject, or use a chroma key. Grade a clip on the Color page, apply effects across layers with an adjustment layer, and mix audio with waveforms, keyframeable gain, fades, and EQ. Pro can generate word-timed captions from speech.

[Timeline](docs/timeline.md) · [Motion tracking](docs/effects/tracking.md) · [Color page](docs/effects/color-page.md) · [Audio effects](docs/effects/audio.md)

### Vector drawing, flipbook, and static design

Draw Bézier paths, paint with pressure-sensitive brushes, and animate stroke reveals. Morph a path into another shape or draw frame by frame with onion skinning. Set a frame to static, timeline, or flipbook mode within the same project.

[Drawing and brush](docs/drawing.md) · [Shape morphing](docs/morphing.md) · [Flipbook](docs/flipbook.md) · [Frame modes](docs/frame-modes.md)

### 3D worlds, character animation, and physics

Put text, images, video, and vector layers into 3D worlds with meshes, materials, lights, and cameras. Rig characters with bones and pose controls, then drive mouth shapes from audio. Let layers fall and collide on their outlines, add forces or particle emitters, and scrub a simulation on the timeline.

[3D worlds](docs/3d.md) · [Character rigging](docs/rigging.md) · [Lip sync](docs/characters.md) · [Physics](docs/physics.md)

<table>
  <tr>
    <td width="50%"><a href="docs/motion-paths.md"><img src="assets/studio-curves.webp" alt="AtomCut curve editor showing colored Bézier curves and editable control points"></a></td>
    <td width="50%"><a href="docs/physics.md"><img src="assets/studio-physics.webp" alt="AtomCut physics scene with the timeline and inspector visible"></a></td>
  </tr>
  <tr>
    <td><a href="docs/motion-paths.md">Shape the motion with curves</a></td>
    <td><a href="docs/physics.md">Build a physics scene</a></td>
  </tr>
</table>

### AI on the canvas, or from your own agent

Ask the built-in AI agent to assemble an edit or animate a graphic. It works with editable layers, clips, and keyframes and can inspect its own renders as it goes. Connect your own model provider or use a local model with Ollama or LM Studio. An external agent such as Claude Code, Codex, or Cursor can drive your open editor through the AtomCut Model Context Protocol (MCP) bridge. Agent features require AtomCut Pro.

[AI agents](docs/ai.md) · [Connect a model](docs/ai/connect.md) · [MCP setup and examples](docs/ai/claude-code.md)

### Export and extend

Export MP4, WebM, GIF, PNG sequences, PDF, SVG, or Lottie. Use the Lottie fidelity report to check which layers and effects carry over. Build repeatable workflows with expressions, project scripts, or plugins that request access to specific editor capabilities.

[Export formats](docs/exporting.md) · [Expressions](docs/expressions.md) · [Project scripts](docs/scripts.md) · [Plugin API](docs/plugins/api.md)

## Make your first animation

1. [Open AtomCut Studio](https://app.atomcut.net) and choose **New project**.
2. Press **T** to add text, or drag a video or image onto the canvas.
3. Select a layer, set two position keyframes at different times, and press **Space** to play.
4. Open **Export** and choose a format.

The free editor supports video export up to 720p without a watermark. Pro adds full-resolution export, AI agents, AI media generation, and auto-captions. [Compare Free and Pro.](https://atomcut.net/upgrade)

[Follow the quick start](docs/quick-start.md) · [Browse all documentation](docs/README.md) · [See the full feature reference](docs/features.md)

## Put AtomCut on your timeline

<p>
  <a href="https://github.com/novincode/atomcut"><img src="assets/star-atomcut.png" alt="Star AtomCut on GitHub" width="181" height="52"></a>
</p>

Find yourself reaching for AtomCut again? Tap **Star** at the top of this repository. It gives you a place to find the project again and tells us it belongs in your toolkit.

Post a clip you made with **#MadeWithAtomCut**. A screen recording of your timeline is welcome too. We’d love to see how you built it.

[Share AtomCut on X](https://twitter.com/intent/tweet?text=AtomCut%20Studio%20for%20motion%20design%20and%20video%20editing%20%23MadeWithAtomCut&url=https%3A%2F%2Fatomcut.net) · [Watch projects on YouTube](https://www.youtube.com/@atomcut) · [Report a bug or send feedback](https://atomcut.net/contact)

This is the public home for AtomCut releases and documentation. Grab a build for macOS, Windows, or Linux from [GitHub Releases](https://github.com/novincode/atomcut/releases), or use the [browser studio](https://app.atomcut.net).
