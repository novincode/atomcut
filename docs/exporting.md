# Exporting

[Documentation index](README.md) · [Read on atomcut.net](https://atomcut.net/docs/exporting)

When it's ready, ship it. AtomCut renders frame-accurate video and can serialize vector compositions to SVG and Lottie.

## Video &amp; frames

- **MP4** — H.264 via WebCodecs, with AAC/Opus audio when your browser supports it.
- **PNG sequence** — every frame as a numbered image, zipped.
- **WebM** — a realtime fallback that works everywhere.
- **GIF** — for quick loops and previews.

Rendering is frame-accurate: each frame is drawn through the same pipeline as the preview, so what you see is what you get — including nested comps, media and audio mixed into the file.

## Vector formats

Because AtomCut's scene is vector-native, it can serialize to **SVG** and translate animations to **Lottie**, complete with a fidelity report telling you exactly what did and didn't translate. Text can be outlined to paths on the way out.

## PDF

Export any frame, or several at once, as a **PDF**, one page per frame at its own size (1px is 1pt, so a 595×842 frame is an A4 page). Choose **As shown** for each frame as it stands, or **Every frame** for a page per drawing of a flipbook or per frame of a timeline. Links come along: a link to a website stays clickable, a link to another frame jumps to its page, and every frame gets a bookmark under its page.

**Vector** keeps shapes and text sharp at any zoom. A page that uses effects or media is rendered as an exact image instead, and only that page, so the rest of the document stays vector. **Image** renders every page exactly as it looks on your canvas.

## Several frames at once

Select several frames on the canvas and open Export. They go out in the order you selected them: one PDF with a page each, or one file per frame (PNG, SVG, video, Lottie) in a zip.

## Audio

Gain, fades, EQ and pitch are baked into the exported mix — the bounce matches your timeline. See [the timeline](timeline.md) for the audio tools.

---

[Previous · Compositing & clipping](compositing.md) · [Next · Keyboard shortcuts](shortcuts.md)
