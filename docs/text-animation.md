# Text animation

[Documentation index](README.md) · [Read on atomcut.net](https://atomcut.net/docs/text-animation)

Text isn't just another layer. Reveal it letter by letter or word by word, pick from built-in presets, and give every unit its own sound — a synthesized keyboard, or one you import yourself.

![Word-level caption timings beside a video preview in AtomCut](../assets/studio-captions.webp)

## Make a title with a sound on each word

1. Add a text layer and type **Make it move**. Select the layer and open **Animate → Text animate in**.
2. Choose **Pop in** and set **Per** to **Word**. Under **Timing**, set the duration per word to **200 ms** and the stagger between words to **150 ms**.
3. Open **Sound → Text animate in**, click **Add sound**, and choose a short click. The slot uses the same word timing as the animation.
4. Play from the start of the text clip. After each word appears, let the full title sit long enough to read. Export an MP4 or WebM with audio.

The three words start 0, 150, and 300 ms into the reveal when Delay and Jitter are both zero. The last word takes another 200 ms to finish. Keep the clip longer than half a second so it can hold after the entrance.

## Reveal by letter, word, or line

Every text-in preset animates in a unit — `letter`, `word`, or `line` — with its own duration and a stagger delay between one unit and the next, so “pop in each letter, 40ms apart” and “fade up each word, 120ms apart” are the same system with different numbers. Built-in presets: _typewriter, fade-up, blur-in, slide-down, pop-in, bounce-in, wave, flip-up, fade, slide-left, slide-right, zoom-out, spin-in, whip,_ and _drift_. Each keys in through the same [keyframe engine](keyframes.md) as everything else, with its own easing curve.

This per-unit reveal is separate from **Layer in/out** — a whole-layer entrance and exit any visual clip can have, which moves the layer as one and plays on top of the per-letter animation. Set both on the same text layer and they compose: the letters pop in while the layer itself slides on.

## Rhythm you can see, and humanize

Duration and stagger describe a pattern in time; the Animate tab draws it. One tick per unit at the instant it starts moving — dots for letters, bars for words — with a tail for how long it runs and rows that follow the lines of the text. Scrub it to move the playhead.

Two knobs sit beside it. _Jitter_ gives each unit up to a few extra milliseconds of hesitation, which is the difference between a typewriter and a person at one; _Scatter_ nudges each unit off its path while it is in motion and fades that nudge to nothing as it settles, so the resting layout stays exact. Both work with every preset, in either direction.

## Text that animates through its own edits

Keyframe a text layer's content and the change becomes a cut. The letters the edit removes play the out-animation and finish exactly on the keyframe; the letters it adds play the in-animation from it; the letters it leaves alone are never touched. Turn _A B C D_ into _A E F G_ and you get three words leaving, three arriving, and one sitting perfectly still — with the sound on every one of them.

## A sound for every letter or word

Turn on typing sound for a text layer and every revealed unit gets an audible hit, scheduled against the audio clock rather than the frame rate — so it stays sample-accurate at any playback speed. Pick a synthesized pack — _mechanical, soft, vintage, thock, digital,_ or _pop_ — or bring your own.

The **Text animate in** and **Text animate out** slots have their own sound stacks. Use a light click for the entrance and a low thud for the exit, or layer multiple sounds on the same event.

To use your own sound: drop in a file, see its real decoded waveform, and drag the hit-point marker onto the transient you want to land on each letter or word's appearance — AtomCut suggests the loudest peak automatically. Save it to the current project or to every project, so it's ready next time. Volume, pitch and a randomness amount are all adjustable, so repeated hits don't sound identical.

Select just a run of letters or words and give _that span_ its own animation or sound, independent of the rest of the layer — a highlighted word can pop in louder, or in a different preset, without splitting it into a separate text layer.

## Glyph effects vs. layer effects

Text also supports a lighter, glyph-level shadow, glow, stroke and blur that styles individual characters as they type in. That's a separate, smaller system from the full per-layer [effect stack](effects/layer-effects.md) every layer carries — use the layer effect stack for shadow/blur/color work on the text layer as a whole, and glyph effects for per-character styling during the reveal itself.

---

[Previous · Keyframe anything](keyframes.md) · [Next · Text on a path](text-on-a-path.md)
