# EDGE

A deterministic biomechanics engine that scores breaking footage against a beat grid.

**Reviewed 2026-11-27** · 2026-05-29 → 2026-05-29 · 2 commits

- **What it is** — Python pipeline over BRACE COCO keypoints, Librosa beats and a Skia HUD
- **Focus** — replacing subjective judging with physics-based, camera-agnostic scores
- **Learning outcome** — watch three orthogonal scores track execution, timing and vocabulary per frame
- **Innovation** — spine length normalizes every coordinate, so velocity reads in spine-lengths per second, not pixels
- **Build** — one-day build, 2 commits

## Screenshots / evidence

No captured visual surface — rendered frames sit in the gitignored `output/` directory

## Run

```bash
pip install -r requirements.txt
python main.py
python main.py --brace N5Qu7t4Mb4I
python main.py --matrix
python main.py --generate-only
python render_video.py
bash repro.sh
```

## Details

- `time.monotonic()` drives the loop; frame-index timing would drift on variable frame rates
- Mock mode synthesizes a 15-second clip and a 114 BPM grid when BRACE is absent
