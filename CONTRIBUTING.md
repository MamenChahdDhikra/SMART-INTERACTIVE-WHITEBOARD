# Contributing

Thank you for contributing to the SMART INTERACTIVE WHITEBOARD project.

## Workflow

1. Fork the repository and create a feature branch:
   ```bash
   git checkout -b feature/your-feature
   ```
2. Keep changes scoped to one module (`Calibration/`, `Detection/`, `Fonctionalite/`, or the main app files).
3. Test locally — the app requires a webcam for full testing:
   ```bash
   pip install -r requirements.txt
   python Demo_design_calibration_integrated.py
   ```
4. Commit with clear messages and open a Pull Request describing what changed and why.

## Conventions

- Python 3.9+, PEP 8 style.
- UI code uses PyQt6; image processing uses OpenCV/NumPy.
- Coordinate conventions matter: camera pixels → canvas pixels via the homography in `Calibration/calibration.py`. Do not bypass `camera_to_canvas` / `load_calibration`.
- Document public functions with docstrings (the codebase mixes English and French — match the surrounding file).
- Never commit secrets, API keys, or personal calibration data you don't want to share.

## Reporting issues

Open an issue with:

- Python version and OS
- Steps to reproduce
- Relevant logs / screenshots
- Which module is affected
