# Controls

## Duration
**Duration** controls how many frames are kept in the rolling videogram buffers.

- Larger values show a longer time history, but require more CPU/memory.
- Default: **320** frames.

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

