# Black Iris Point-Lines

![Preview](preview.jpg)

A single-file WebGL artwork rendering a black iris from roughly 350,000
colored points, in a dark plum / oxblood gothic palette.

## Run

No build step or dependencies — just open `lily.html` in a browser.

To serve the folder locally:

```sh
python3 -m http.server 8765
```

Then visit <http://localhost:8765/lily.html>.

## Controls

| Action | Control |
| --- | --- |
| Rotate | Move the pointer, or drag on touch |
| Zoom | Scroll / pinch, or `+` / `-` |
| Reset view | `0`, double-click, or double-tap |
| Pause | `Space` |

Touch input is supported: drag to rotate, pinch to zoom, double-tap to
reset. The canvas scales to the viewport and adapts to orientation
changes.

## Details

- Pure WebGL + Canvas 2D, no libraries
- Procedural geometry and palette defined at the top of the script
- Background uses a CSS radial gradient behind a transparent WebGL canvas
- `index.html` redirects to `lily.html`, so GitHub Pages can serve it directly
- Touch devices use a lighter point cloud, a capped render resolution, no MSAA,
  and a simplified vertex shader to keep the frame rate smooth

## License

No license has been added yet. Add one before distributing if you intend
others to reuse the work.
