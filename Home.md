VideoViz is a lightweight browser app that captures live camera video and renders two rolling videograms, with an optional motion (frame differencing) view.

- A **horizontal (row-averaged)** videogram below the video
- A **vertical (column-averaged)** videogram to the right of the video
- Optional **Frame Differencing** mode to visualize motion and drive the videograms from difference data

## Features
- Live webcam capture using `getUserMedia`
- Real-time rolling videogram rendering on `<canvas>`
- Responsive UI for desktop and mobile browsers
- Optional motion/difference view (threshold + normalization)

## Demo (GIFs)
Regular view:

![VideoViz regular view](videoviz_regular.gif)

Motion view (Frame Differencing):

![VideoViz motion view](videoviz_motion.gif)

## Project Structure
- `index.html`: App layout (controls, video preview, videogram canvases)
- `style.css`: Responsive visual design
- `app.js`: Camera handling and videogram generation loop

## Run Locally
No build step is required.

1. Clone the repository.
2. Open the project folder.
3. Serve files over a local HTTP server (recommended for camera permissions), for example:
   ```bash
   python3 -m http.server 8080
   ```
4. Open `http://localhost:8080` in a modern browser.

You can also open `index.html` directly, but some browsers are stricter about camera access from `file://` URLs.

## Usage
1. Click **Start Camera**.
2. Allow camera permission when prompted.
3. Watch both videograms update in real time.
4. Optionally enable **Frame Differencing** to visualize motion.
5. Click **Stop Camera** to end capture.

## Controls (current defaults)
- **Duration**: number of frames kept in the rolling buffers (**default: 320**)
- **Mirror**: mirrors only the camera/motion view (videograms keep a fixed orientation)
- **Frame Differencing**: toggles motion/difference processing (**default: off**)
- **Threshold**: suppress small differences (**default: 0**)
- **Normalize**: stretches motion intensity to full 0–255 (enabled by default)

## How the Videograms Work
- **Horizontal (row-averaged):** For each frame, average pixel values across all rows for every column, producing a 1-pixel-high strip. This strip is appended to the bottom of the canvas, shifting older strips up.
- **Vertical (column-averaged):** For each frame, average pixel values across all columns for every row, producing a 1-pixel-wide strip. This strip is appended to the right of the canvas, shifting older strips left.

## Browser Notes
- Requires a browser with camera and canvas support.
- Camera access requires user permission.
- If permission is denied, the app will not start streaming.

## Development
- Start a local server as above
- Open DevTools to watch console errors
- Verify both videograms update and layout is responsive
 
## More docs
- [Controls](Controls)
- [How it works](How-it-works)
- [Development](Development)

## Deploy to GitHub Pages
This repository is configured to deploy automatically with GitHub Actions whenever `main` is updated.

- Workflow file: `.github/workflows/deploy-pages.yml`
- Trigger: push to `main` (or manual run from Actions tab)
- Publish target: GitHub Pages environment
- Site URL: `https://alexarje.github.io/videoviz/`

## License
See `LICENSE`.
