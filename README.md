# People Flow Detection — Object Tracking & Heatmap Visualization


- `output_people_flow.mp4` — boxes, IDs, lines, live IN/OUT counters
- `heatmap.png` / `heatmap_overlay.png` — presence heatmap

## Detection
YOLOv8n (`yolov8n.pt`), filtered to the `person` class, conf ≥ 0.35.

## Tracking
`supervision.ByteTrack` assigns a stable `tracker_id` per person across frames.

## Line coordinates
Two full-width horizontal lines, defined as a fraction of frame height so they scale to any resolution:
- Upper ("IN" line): `y = height * 0.35` (green)
- Lower ("OUT" line): `y = height * 0.65` (red)

## IN/OUT logic
Per tracked ID we store `start_y` (where they first appeared), `prev_y` (last frame's position), and `cy` (current position):
- **IN**: started above the upper line, moving down, crosses it (`prev_y < line1_y <= cy`).
- **OUT**: started below the lower line, moving up, crosses it (`prev_y > line2_y >= cy`).

Each ID is flagged after counting once, so it can't be double-counted.

## Heatmap
Every frame, each person's box-center stamps a filled circle onto a float accumulator. At the end it's Gaussian-blurred, normalized, and colorized (`COLORMAP_JET`) — brighter = more presence/traffic.
