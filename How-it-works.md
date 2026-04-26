# How it works

VideoViz processes each video frame by drawing it to an offscreen canvas, reading pixels, and then updating several outputs:

- A **camera / motion** view (video element or diff canvas)
- A **horizontal videogram** (row-averaged over time)
- A **vertical videogram** (column-averaged over time)
- A **self-similarity matrix** (similarity over recent frames)

## Horizontal videogram (row-averaged)
For each incoming frame, compute the average color for every column \(x\) by averaging over all rows \(y\).

This produces a 1-pixel-tall strip of width = video width.
Each new strip is inserted at the top of the canvas and the history scrolls down.

## Vertical videogram (column-averaged)
For each incoming frame, compute the average color for every row \(y\) by averaging over all columns \(x\).

This produces a 1-pixel-wide strip of height = video height.
Each new strip is inserted at the left of the canvas and the history scrolls right.

## Frame differencing (motion)
When enabled, the app computes a grayscale per-pixel difference between consecutive frames:

\[
\text{diff}(x,y) = \frac{|R_t - R_{t-1}| + |G_t - G_{t-1}| + |B_t - B_{t-1}|}{3}
\]

Then it optionally:

- Applies **threshold** (set values below the threshold to 0)
- Applies **normalization** (stretch current max to 255)
- Uses a short temporal average to reduce flicker

The motion/difference data is displayed in the motion canvas and also used to generate the videograms.

## Self-similarity matrix (SSM)
The self-similarity matrix is a compact “time vs time” image. Each pixel \((i, j)\) encodes how similar frame \(i\) is to frame \(j\) for the most recent history window.

How to read it:

- The main diagonal is highest similarity (each frame compared to itself).
- Repeating/periodic motion produces parallel diagonal stripes.
- Abrupt changes (cuts, occlusions, big movement changes) show up as block boundaries.

What VideoViz uses as input:

- With **Frame Differencing off**: features are extracted from the **raw** cropped video frames.
- With **Frame Differencing on**: features are extracted from the **motion/diff** image.

