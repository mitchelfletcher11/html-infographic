# /html-infographic

A Claude Code skill that builds a single-screen, animation-rich HTML infographic explaining any technical concept visually.

The output is a fully self-contained `.html` file — one viewport, no scrolling, maximum illustration, minimum words. Powered by Anime.js and Inter font. Dark theme only.

## Install

```bash
mkdir -p ~/.claude/commands && \
curl -sf https://raw.githubusercontent.com/mitchelfletcher11/html-infographic/main/SKILL.md \
     -o ~/.claude/commands/html-infographic.md
```

Restart Claude Code, then run `/html-infographic` to verify.

## Usage

```
/html-infographic
```
Asks for the concept to explain and an accent color, then builds the infographic.

```
/html-infographic CSS selector
```
Pre-fills the concept — only asks for the accent color.

## What it produces

- Single `.html` file, fully self-contained
- One viewport, no scrolling — entire explanation fits on screen
- Central SVG illustration (not a diagram — a visual explanation)
- Three required animations: staggered entrance, animated flow paths, key component pulse
- Layout shape chosen to fit the concept: linear, hub-and-spoke, top-down hierarchy, nested boxes, before/after, or radial

## Technical stack

- **Anime.js 3.2.1** — all animations
- **Inter** (Google Fonts) — typography
- **Inline SVG** — all illustrations, no external image files
- Dark theme: `#06080C` background, accent color chosen at runtime

## Output examples

`css-selector.html`, `apache-server.html`, `dns-lookup.html`, `rest-api.html`

