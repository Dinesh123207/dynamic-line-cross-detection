<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="dynamic-line-cross-detection — Project Banner" />
</p>

# Dynamic Line Cross Detection

## Detailed Summary

Python computer-vision scripts for interactively drawing virtual tripwire lines (`draw_line.py`) and counting/detecting objects crossing dynamic lines in video feeds (`main.py`, `dynamic_line_cross.py`, `line_cross.py`), bundled with sample input and annotated output videos (`balcony.mp4`, `car_line_count1.mp4`, `output-*.mp4`).

## Architecture / Flow Diagram

```mermaid
flowchart LR
  VID["Video Feed (.mp4)"] --> DRAW["Line Calibration (draw_line.py)"]
  DRAW --> DET["Dynamic Line Cross Engine (dynamic_line_cross.py / main.py)"]
  DET --> CNT["Crossing Detection & Count"]
  CNT --> OUT["Annotated Output Video (output-*.mp4)"]
```

## Process Flow

```mermaid
flowchart TD
  A["1. Open video file & define tripwire coordinates via draw_line.py"] --> B["2. Track moving objects frame-by-frame"]
  B --> C["3. Test object centroid intersection with virtual line"]
  C --> D["4. Increment count & save annotated output video"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Python |
| **Media Assets** | MP4 input & output clips (`balcony.mp4`, `car_line_count1.mp4`) |

## Getting Started

Run `python main.py` or `python dynamic_line_cross.py` (with OpenCV/Python dependencies installed).
