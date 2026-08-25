# Glow Sketch

Glow Sketch is an original canvas drawing study. It focuses on the satisfying part of a gesture-driven visual: immediate trail feedback. The implementation remains intentionally small, uses pointer events rather than a remote tracking model, and exports only the pixels the user created locally.

## Run locally

This is a dependency-light static project. Serve this directory over localhost with any static server, then open the displayed URL in a modern browser. For example:

```bash
python3 -m http.server 4173
```

Open http://127.0.0.1:4173 and try the controls described in the page.

## What to study

- Using pointer events for mouse, pen, and touch
- Drawing smooth trails on a canvas
- Managing a local palette and brush size
- Giving immediate visual feedback during input
- Exporting a user-created local canvas image

## Browser notes

The project uses ordinary HTML, CSS, and JavaScript with no build step or runtime package dependency. The visual system is drawn with Canvas 2D perspective primitives so it remains easy to clone and inspect.

## License

Released under the MIT License. See [LICENSE](LICENSE).
