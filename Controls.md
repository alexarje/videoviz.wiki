# Controls

## Duration
Duration is currently **fixed** (no slider).

- **Fixed value**: **400** frames (to match the square videogram canvases).

## Mirror
Mirrors the camera (and motion) view only. Videograms keep a fixed orientation so they remain comparable over time.

## Frame Differencing (motion view)
When enabled, VideoViz computes a per-pixel grayscale difference between the current and previous frame.

- The camera view switches to a **motion/difference canvas** once a diff frame is available.
- The videograms are driven by the difference data (so they emphasize motion).

### Threshold
Suppresses small differences:

- Default: **0** (no suppression).
- Higher values: remove sensor noise / small changes, keep only stronger motion.

### Normalize
If enabled, the current diff frame is scaled so the brightest motion becomes 255.

- Useful to make subtle motion visible.
- With a non-zero threshold, normalization happens after thresholding.

## Self-similarity
The self-similarity matrix is computed over recent frames:

- With **Frame Differencing off**: similarity is computed from the **raw** video.
- With **Frame Differencing on**: similarity is computed from the **motion/diff** image.

