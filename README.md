# 🎄 christmas-tree · v17.6

A single-file, dependency-free particle Christmas tree. Pure Canvas 2D, no build step, no CDN — one `index.html` and it runs.

## Live demo

👉 https://2314897.github.io/christmas-tree/

## Demo

Open `index.html` in any modern browser, or serve it locally:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Features

- **~2,500 particles** arranged as a tiered conifer, with a gold light ribbon spiralling around the trunk
- **Real-time 3D projection** — every particle lives in 3D space and rotates around the tree's axis, with depth-based size, brightness and additive glow
- **Snowfall** in two parallax layers, plus a drifting star field background
- **Twinkling star topper** with pulsing halo and rotating rays
- **Interaction**: drag to orbit, wheel / pinch to zoom, double-click to burst fireworks
- **Responsive** and HiDPI-aware; no external fonts, images or scripts

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole thing — markup, styles and animation inline |

## Notes

Version `v17.6` is the naming of this iteration. If you fork it, the greeting text lives in the `.outro` block and the palette in the `TYPES` array near the top of the script — both are easy to customise.

## License

MIT
