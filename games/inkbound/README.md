# Inkbound — draw your own map

A tiny 3D game in a single HTML file (Three.js).

You play a little explorer seen from behind, **holding a map in hand**. Wander a small
island world (house, lake, forest, rocks) and collect the 8 golden gems. Your map shows
the terrain, a live marker of your position, and **any ink you draw on it**.

## Run

Open `index.html` in a browser (needs internet once, to load Three.js from a CDN),
or serve the folder:

```bash
npx serve .
# or
python3 -m http.server
```

## Controls

| Input | Action |
|---|---|
| Mouse click | Lock the mouse / look around |
| `W A S D` | Move |
| `Shift` | Run |
| `M` or `Esc` | Raise / lower the map |
| Mouse on map | Draw ink (ink, red, blue, eraser, clear) |

Everything you draw appears immediately on the map in the character's hand, so you can
navigate by your own marks.
