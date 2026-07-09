# Lab 1 — Intro to Image Processing

This folder contains the materials for Lab 1: basic image processing using OpenCV and Matplotlib.

## Contents

- `Lab 2.ipynb` — Jupyter notebook demonstrating:
  - reading and writing images with OpenCV
  - displaying images inline (notebook-friendly `cv2.imshow` override)
  - grayscale conversion
  - plotting histograms (grayscale and per-channel)
  - histogram equalization
  - thresholding (binary)
  - flips and blurs (average, Gaussian, median)

- `CSW331_Lab_Practice_01_Report.pdf` — lab report (PDF)
- `CSW331_Lab_Practice_01_Report.docx` — lab report (Word)
- sample images: `pic.jpg`, `2472399.jpg`, `download.jfif`, `1200px-IEEE_logo.svg.png`
- derived output: `pic_gray_output.jpg`

## How to run

1. Make sure you have the Python environment ready (see repo README for setup).
2. Launch Jupyter and open `Lab 2.ipynb`.
3. Run cells sequentially. The notebook writes `pic_gray_output.jpg` when converting to grayscale.

## Notes & future TODOs

- Consider renaming the notebook to `lab1_intro_image_processing.ipynb` for clarity and versioning (e.g., `lab1_v1.ipynb`).
- Add a `requirements.txt` in the root to lock dependencies for reproducibility.
- Add a small Python script `scripts/run_lab1.py` to run the main transformations without Jupyter (useful for CI or headless execution).

