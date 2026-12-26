# Patience Parlour

Klondike solitaire on green baize, with hand-drawn court cards, a proper undo and deals that are known to be winnable.

**Live site:** https://vadym-rogynskyi.github.io/patience-parlour/

![Screenshot of Patience Parlour](cover.jpg)

## What it does

- Drag, tap or double-tap to play
- Winnable deals checked by an automatic player
- Unlimited undo, hints and auto-finish
- Draw one or draw three
- Win streaks and best times

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
