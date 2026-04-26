# Development

## Run locally
Serve the folder over HTTP (recommended for camera permissions):

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Tips
- Use a good light source to reduce camera noise (especially if you use a low threshold).
- If performance is slow, reduce **Duration**.
- For clearer motion, enable **Frame Differencing** and consider a small **Threshold** (e.g. 10–30).

## Deploy
This repo deploys to GitHub Pages via GitHub Actions on pushes to `main`.

