# Inkdrift

A hand-drawn style infinite whiteboard that runs in the browser, in the spirit of [Excalidraw](https://excalidraw.com/). It is built with React and ships as a single HTML file, so there is nothing to install or compile.

## Features

- **Tools:** select and move, pan, rectangle, diamond, ellipse, arrow, line, freehand pen, text and eraser
- **Hand-drawn look:** every shape is drawn with a slight wobble and a doubled stroke
- **Styling:** stroke color, fill color and thickness, applied to new shapes or to the selected shape
- **Text fonts:** Kalam (default), Caveat, Patrick Hand and Architects Daughter
- **Infinite canvas:** pan with Space + drag or the hand tool, zoom with Ctrl/Cmd + scroll or the zoom buttons
- **Undo and redo:** up to 100 steps
- **Export:** copy the whole drawing to the clipboard as a PNG, or download it as `inkdrift-drawing.png`
- **Themes:** light and dark, remembered between visits
- **Autosave:** your drawing is stored in the browser's `localStorage`

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `V` | Select |
| `H` | Hand (pan) |
| `R` | Rectangle |
| `D` | Diamond |
| `O` | Ellipse |
| `A` | Arrow |
| `L` | Line |
| `P` | Pen |
| `T` | Text |
| `E` | Eraser |
| `Space` + drag | Pan temporarily |
| `Ctrl/Cmd` + scroll | Zoom at the cursor |
| `Ctrl/Cmd` + `Z` | Undo |
| `Ctrl/Cmd` + `Shift` + `Z` or `Ctrl/Cmd` + `Y` | Redo |
| `Delete` / `Backspace` | Delete the selected shape |
| `Esc` | Deselect and return to the select tool |

## Run locally

There is no build step. Either open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8000
```

You need an internet connection, because React, `htm` and the fonts load from CDNs.

## Deploy to GitHub Pages

1. Name the file `index.html` and put it at the root of your repository.
2. Push to GitHub.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and the `/ (root)` folder, then save.
5. After a minute your app is live at `https://<your-username>.github.io/<repo-name>/`.

## How it works

Everything lives in one file, split into a few layers.

### Stack

- **React 18.3.1** (UMD build from cdnjs) for UI and state
- **[htm](https://github.com/developit/htm) 3.1.1** for JSX-like templates written as plain JavaScript, which is why no Babel or bundler is needed
- **HTML canvas** for drawing
- **Google Fonts** for Caveat, Kalam, Patrick Hand and Architects Daughter

### Data model

The drawing is a flat array of elements, drawn in order, so later elements sit on top:

```js
{
  id, type,          // 'rect' | 'diamond' | 'ellipse' | 'arrow' | 'line' | 'pen' | 'text'
  x, y, w, h,        // origin and size; for lines and arrows, w and h are the end point's offset
  stroke, fill, sw,  // stroke color, fill color, stroke width
  seed,              // random seed that keeps the wobble stable between redraws
  pts,               // pen only: points relative to (x, y)
  text, fs, font     // text only: content, font size, font family
}
```

Width and height can be negative while you drag, so `norm()` turns them into a normal box when needed.

### Rendering

A single `useEffect` redraws the whole canvas whenever the elements, view, selection, theme or canvas size change.

1. The canvas is sized to `clientSize × devicePixelRatio` so lines stay sharp on high-DPI screens.
2. The view transform `{x, y, z}` (pan offset and zoom) is applied with `setTransform`.
3. Each element is passed to `drawEl`.
4. A dashed outline is drawn around the selected element.

**The hand-drawn effect** comes from `drawEl`. Each element gets its own seeded random generator (a small mulberry32-style function using `seed`), so the wobble does not flicker when the canvas redraws. Straight edges are drawn as slightly offset curves, twice. Ellipses are drawn twice with small random offsets, radius changes and rotation. Pen strokes are smoothed with quadratic curves through the sampled points. Arrowheads are two short lines at the end of the shaft.

### Coordinates

Pointer events arrive in screen pixels and are converted to world coordinates:

```
world = (screen − view.offset) / view.zoom
```

Zooming with the wheel adjusts the offset so the point under the cursor stays still. Panning only changes the offset.

### Interaction

Pointer handling is a small state machine stored in a ref (`drag`), with these modes:

| Mode | Behavior |
| --- | --- |
| `draw` | Creates an element on pointer down, then resizes it (or appends pen points) on move. Shapes smaller than 3px are discarded, and after drawing a shape the tool switches back to select. |
| `move` | Moves the element picked by the select tool. |
| `erase` | Removes any element under the pointer while dragging. |
| `pan` | Moves the view offset. Used by the hand tool, the middle mouse button and Space + drag. |

**Hit testing** (`hit`) uses distance to the line segment for lines, arrows and pen strokes. For shapes with no fill it tests the area near the border, so you can click through the empty middle. For filled shapes and text it tests the bounding box.

**Text** is typed into a `<textarea>` placed over the canvas at the click position. When it loses focus, the text is measured with an offscreen canvas and saved as an element.

### History

Before each change, a snapshot of the elements array is pushed onto an undo stack (capped at 100). Undo and redo move snapshots between two stacks. Because elements are replaced instead of changed in place, each snapshot is cheap to keep.

### Persistence

The elements array is saved to `localStorage` under `sketchboard`, and the theme under `sketchboard-theme`. All reads and writes are wrapped in `try/catch`, so the app still works if storage is blocked.

### Export

`makePng` works out the bounding box of all elements, adds 30px of padding, and draws everything onto an offscreen canvas at 2× scale with a solid background that matches the theme. The result is either written to the clipboard with `navigator.clipboard.write`, or saved by clicking a temporary link with a `download` attribute.

## Project structure

```
.
├── index.html   # the whole app: styles, React code and drawing logic
└── README.md
```

Inside `index.html`, the main pieces are:

| Piece | Role |
| --- | --- |
| `rng`, `seg` | Seeded randomness and wobbly line segments |
| `drawEl` | Draws any element type |
| `bbox`, `norm`, `hit` | Geometry and picking |
| `App` | State, pointer and keyboard handling, and the toolbar UI |

## Known limits

- No resize handles, rotation or multi-select
- No image import
- No save or open of drawing files
- No real-time collaboration
- Pinch-to-zoom on touch screens is not supported, though you can pan with the hand tool and zoom with the buttons

## Ideas for next steps

- Resize and rotate handles
- Export and import the scene as JSON
- Grouping and layer ordering
- Snap to grid and alignment guides
- Split into a Vite project with separate components

## License

Add the license of your choice, for example MIT.
