# Brand and design system

[Documentation index](README.md) · [Read on atomcut.net](https://atomcut.net/docs/brand)

How AtomCut looks, moves and talks, and why.

## The idea

One point of light. An electron travels the orbits of the logo, and the same light marks the page you are on, circles the button you should press and tracks your scrub. It is the only decoration we use, so wherever it appears, it means something.

## Logo

An atom, cut. The mark stands alone wherever there is room for it to be large. Hover it and the electrons speed up; press it and they fire.

[Download the SVG](https://atomcut.net/atomcut-logo.svg). Keep the gradient, and don't recolour, outline or rotate the mark at rest.

## Colour

A cool graphite ground, with the brand gradient rationed so it keeps its force. The accent is drawn from the gradient's rose and means the same thing in the editor and on this site.

- Brand gradient · #FF8732 → #FF2885 · The mark, the primary button, the electron
- Accent · #FF4E6A · Active states, in the app and here
- Ground · #0A0A0D · The page
- Panel · #121216 · Editor panels and raised surfaces
- Ink · #ECECF1 · Headings and primary text
- Reading ink · #C9C9D2 · Long passages
- Quiet ink · #A0A0AB · Secondary text

## Type

Three faces, one job each. Mono appears only where the content is code or a timecode, never as decoration.

Instrument Sans

Headings. Medium weight, tight tracking, large steps between sizes.

Inter carries everything you read, and every label in the editor.

Body at 17px on a 1.75 line, about 68 characters wide.

JetBrains Mono · 00:24 · keyframes_set()

Code and timecode.

## Corners

Radii are concentric. An inner corner equals the outer corner minus the gap between them, so nested shapes stay parallel. That is why the header is 18px around an 8px button.

- Control · 8pxButtons and inputs
- Panel · 16pxTiles, images, cards
- Bar · 18pxHeader: 8px button + 10px inset
- Stage · 28pxLarge floating surfaces

## Press assets

- [Official AtomCut app icon (PNG)](../logo.png)
- [AtomCut social card (PNG)](../assets/atomcut-social-preview.png)
- [AtomCut Studio screenshot (WebP)](../assets/studio-black-hole.webp)

## Material

Liquid glass is for what floats over content: the header, players, the main stages. Blur, a slight lift in saturation and a light on the top edge. Content itself sits directly on the ground, and we don't put boxes inside boxes.

## Motion

Everything responds to touch immediately, then settles. Movement carries information: it shows where something came from or what changed. All of it stops for people who ask for reduced motion.

| Token | Value | Used for |
| --- | --- | --- |
| Standard | `cubic-bezier(.22, 1, .36, 1)` | Most transitions |
| Emphasis | `cubic-bezier(.16, 1, .3, 1)` | Images, entrances |
| Spring | `stiffness 480, damping 38` | Objects that travel, like the nav electron |
| Press | `1px down, 75ms` | Every button |

## Voice

Say what it does, in the words people search for. Be plain and confident. A sentence earns its place by telling you something, so we cut slogans, poetic headlines and anything that needs a second read.

| We write | Not |
| --- | --- |
| Motion design and video editing, in your browser | Everything flows |
| Start free | Start moving |
| Any layer falls and collides on its real outline | Physics, reimagined |

## What we value

**Editable, always**

Whatever makes a result, a person or an agent, leaves keys, layers and clips you can change.

**Your machine first**

It runs in the browser, saves locally and works offline. No account stands between you and the work.

**One engine**

Web and desktop share the same engine, so a project opens the same in either.

**Open to agents**

The agent and your scripts use one set of commands, and any MCP client can drive the editor.

**A typed document**

Projects are a typed, versioned format with migrations, and plugins build on the same document.

---

[Previous · Keyboard shortcuts](shortcuts.md) · [Next · Plugins](plugins.md)
