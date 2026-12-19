# Emblem Editor

A single-file, touch-first logo and emblem designer. Build circular emblems from editable curve shapes and typographic labels, then export them as clean SVG or high-resolution PNG. No build step, no dependencies beyond web fonts.

​AI & LLM assistance: Large language models assisted with drafting, refining, and testing the single-file interactive editor, including Bézier shape editing, snapping logic, and SVG/PNG export. All design decisions, testing, and final reviews were conducted by the author.

## Features

- **Shapes:** add preset shapes, then reshape them with Bézier handles (move points, split curves, smooth corners, remove points).
- **Type:** add font labels (Latin and Arabic-script faces included), with scale, rotation, fill and outline.
- **Emblem ring:** drag or pinch the outer ring to resize it. Shapes can be clipped to the inner disc or left free.
- **Precise selection:** the topmost shape under your finger is selected, with a small tolerance for thin strokes. A dashed outline shows what is selected, and tapping empty canvas deselects.
- **Centre snapping:** moving a shape snaps it to the emblem's centre with a guide line, and releases when you keep dragging.
- **Layers:** bring forward, send backward, copy, delete, undo.
- **Export:** SVG (clean, editor overlays excluded) and PNG at 2000 × 2000.

## Touch and mouse controls

| Action | Gesture |
| --- | --- |
| Select and move | Touch and drag a shape |
| Scale and rotate | Two-finger pinch and twist on the selected shape |
| Edit handles | Double-tap a shape, or use **Edit Handles** |
| Resize ring | Drag the ring, or pinch while the ring is selected |
| Deselect | Tap empty canvas |

## Run it

It is one HTML file: open `emblem_editor_v17.html` in a browser.

To use it from your phone through a tunnel (for example from Termux):

```sh
cd ~/emblem-editor
python3 -m http.server 8080
cloudflared tunnel --url http://localhost:8080
```

Open the `https://….trycloudflare.com/emblem_editor_v17.html` address that cloudflared prints. Fonts load from Google Fonts, so the first load needs a connection.

## Files

- `emblem_editor_v17.html`: the editor (markup, styles and script in one file)

## Known limits

- Snapping targets the emblem centre only, with a fixed 6-unit threshold.
- Designs are not saved between sessions yet; export before closing the page.
- PNG export has a solid background.

## Ideas for next steps

Alignment guides between shapes, a transparent-background PNG option, saving and reopening designs, and a toggle for snapping.
