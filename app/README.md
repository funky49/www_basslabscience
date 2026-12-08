# Oobleck Dance Generator 1.6g (refactored)

Refactored static site: ES modules, no inline `onclick`, shared `state`, and split modules under `js/`.

Upload this entire folder to a GitHub repository (drag-and-drop or “Add file”) and enable **Pages** if you want a public URL.

### Layout

| Path | Role |
|------|------|
| `index.html` | Markup only; loads `js/main.js` as `type="module"` |
| `style.css` | Same look as 1.6f |
| `js/main.js` | DOM wiring |
| `js/audio.js` | Web Audio + visualizer |
| `js/ui.js` | Header / readme overlay |
| `js/keyboard.js` | Piano keys |
| `js/songs-data.js` | `SONG_LIBRARY`, `NOTES` |
| `js/music.js` | Note labels |
| `js/constants.js` | Titles and Hz limits |
| `js/state.js` | Shared mutable state |

### Thanks

"Boomer" Hughes, "Spooky" Hamilton, Eric Wright aka "chozo", Glen Carter aka "Thee DJ Q"
