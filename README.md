# SMART INTERACTIVE WHITEBOARD

A real-time interactive whiteboard application that turns any camera + projected surface into a touch-free smart board. Control the board with **hand gestures** detected by MediaPipe, draw, navigate PDFs, and control the presentation with a **remote controller** — all rendered through a PyQt6 desktop interface.

> University group project — Computer Vision / Human-Computer Interaction.

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.8+-5C3EE1?logo=opencv&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-6.6+-41CD52?logo=qt&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-0097A7)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Features

- **Hand tracking pointer** — MediaPipe Hands detects the index fingertip and maps it from camera space to screen space in real time, with smoothing, jump rejection and lost-hand recovery.
- **Camera calibration** — 4-point homography calibration plus an independent 9-point accuracy test; chessboard calibration supported.
- **Interactive canvas** — draw on the board with the tracked pointer; pen/highlighter-style tools via image processing filters.
- **PDF presentation mode** — full-screen PDF viewer with page navigation and index/marker detection.
- **Remote controller** — keyboard-based remote (pynput) for next/previous page and actions, useful when the presenter is away from the PC.
- **Image processing toolkit** — color conversion, color-based segmentation, edge detection, image enhancement.
- **Real-time overlays** — hand-pointer overlay, calibration grid overlay, RGB histogram widget, camera preview with live status (tracking / holding / lost).

## Project structure

```
SMART-INTERACTIVE-WHITEBOARD/
├── Demo_design_calibration_integrated.py   # Main application entry point
├── Canvas.py                               # Drawing canvas widget
├── Design.py                               # Shared UI styles / design system
├── pdf_page.py                             # PDF viewer (PyMuPDF)
├── remote_controller.py                    # Keyboard remote control (pynput)
├── calibration_data.json                   # Saved homography calibration
├── requirements.txt
├── Calibration/
│   ├── calibration.py                      # Homography compute / save / load
│   ├── Config_mage.py                      # config.json reader / writer
│   ├── config.json                         # Camera & canvas settings
│   ├── 04-calibrate_four_points.py         # Interactive 4-point calibration
│   ├── 05-accuracy_test.py                 # 9-point accuracy test
│   ├── 06-calibrate_chessboard.py          # Chessboard calibration
│   ├── integration_example.py              # Teammate integration example
│   └── docs/                               # Calibration documentation
├── Detection/
│   ├── detection_hand.py                   # MediaPipe hand detection + stabilizer
│   ├── test_detection_hand.py              # Detection test script
│   └── docs/                               # Detection documentation
├── Fonctionalite/                          # Image-processing utilities
│   ├── color_conversion.py
│   ├── color_based_segmentation.py
│   ├── filtering_edge_detection.py
│   └── image_enhancement.py
├── docs/                                   # Project PDFs & instructions
└── test/                                   # Remote / segmentation tests
```

## Installation

Requires **Python 3.9+** (developed and tested on Python 3.12).

```bash
# 1. Create a virtual environment
py -3.12 -m venv vision_project
.\vision_project\Scripts\Activate.ps1      # Windows PowerShell
# source vision_project/bin/activate       # Linux / macOS

# 2. Install dependencies
pip install -r requirements.txt
```

## Usage

```bash
python Demo_design_calibration_integrated.py
```

### First run — calibration

1. Open `Calibration/config.json` and set:
   - `camera_index` — usually `0` for the default webcam.
   - `canvas_width` / `canvas_height` — the exact application canvas size.
   - `camera_width` / `camera_height` — desired capture resolution.
2. Run `Calibration/04-calibrate_four_points.py` and click the four projected-canvas corners.
3. Run `Calibration/05-accuracy_test.py` to measure mapping accuracy.
4. Calibration is saved to `calibration_data.json` and loaded automatically by the main app.

Detailed guides: [`Calibration/docs/`](Calibration/docs/) · [`Detection/docs/`](Detection/docs/)

## Team roles

| Member | Module |
|--------|--------|
| Member 1 | Camera calibration & homography mapping (`Calibration/`) |
| Member 2 | Hand detection & pointer tracking (`Detection/`) |
| Member 3 | Image processing utilities (`Fonctionalite/`) |
| Member 4 | Main application, canvas, PDF viewer, remote control |

## Documentation

- [`docs/`](docs/) — project specification (`Projet Vision 2026_2027.pdf`), course intro, instructions.
- [`Calibration/docs/README.md`](Calibration/docs/README.md) — calibration usage guide.
- [`Detection/docs/`](Detection/docs/) — detection module explanation.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Keep changes focused, test locally with a webcam, and update docs when behavior changes.

## License

[MIT](LICENSE) © 2026 SMART-INTERACTIVE-WHITEBOARD team
