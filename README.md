# 🖼️ Imagine-Processing — Image Processing Labs

A lightweight collection of image-processing lab materials for teaching and learning basic computer vision techniques using Python and OpenCV. This repository contains Jupyter notebooks, a lab report, and sample images used in exercises for CSW331-style labs.

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
</p>

---

## 📂 Repository structure

| Directory | Content |
|---|---|
| `Lab1/` | Notebook(s), lab report (PDF/DOCX) and sample images for the first lab (grayscale, histograms, filtering) |

> More labs will be added in the future; the repository is organized to make adding new lab folders straightforward.

---

## 🧪 Lab categories (current + planned)

- Lab1 — Intro to image processing (reading/saving images, grayscale conversion, histogram analysis, equalization, thresholding, blurring, flipping).
- Lab2 — (placeholder) Edge detection, filters, and morphological operations.
- Lab3 — (placeholder) Feature detection/descriptors (SIFT, ORB), matching.
- Lab4 — (placeholder) Image segmentation and contour analysis.

Folders follow the pattern `Lab<NUMBER>/` with an internal README and versioned notebooks `lab<N>_v1.ipynb`, `lab<N>_v2.ipynb` when updated.

---

## 🔧 Technologies & notable libraries

- Language: Python 3.8+
- Primary libs: OpenCV (cv2), NumPy, Matplotlib, Pillow
- Environment: Jupyter Notebook / Jupyter Lab

---

## 🚀 Quickstart — run the notebooks

1. Create and activate a virtual environment:

```bash
python -m venv venv
# macOS / Linux
source venv/bin/activate
# Windows (PowerShell)
# .\venv\Scripts\Activate.ps1

pip install --upgrade pip
pip install jupyter numpy matplotlib opencv-python pillow scikit-image
```

2. Start Jupyter and open the lab notebook:

```bash
jupyter notebook Lab1/Lab\ 2.ipynb
# or
jupyter lab
```

3. Run cells in the notebook. The notebook reads images from `Lab1/` and writes outputs like `pic_gray_output.jpg` in the same folder.

Notes:
- Notebook `Lab 2.ipynb` already includes an inline `cv2.imshow` override so images display in the notebook.

---

## 📁 Lab1 — Current contents (summary)

```
Lab1/
  Lab 2.ipynb                     # Notebook: basic image I/O, histograms, equalization, blurs, thresholding
  CSW331_Lab_Practice_01_Report.pdf
  CSW331_Lab_Practice_01_Report.docx
  pic.jpg                          # sample input image
  pic_gray_output.jpg              # output from notebook
  download.jfif
  2472399.jpg
  1200px-IEEE_logo.svg.png
```

For reproducibility, open `Lab1/README.md` (added) for step-by-step notes for this lab.

---

## ✅ Suggested improvements (I can help implement)

- Add `requirements.txt` or `environment.yml` to pin package versions.
- Normalize notebook filenames (`lab1_intro_image_processing.ipynb`) and include versioning in names.
- Add `Lab1/README.md` (done) describing files and how to reproduce results from the notebook.
- Add tests or small scripts (`scripts/`) to run key transformations headlessly (useful for CI).
- Add a short CONTRIBUTING.md and CODE_OF_CONDUCT if you plan to accept external contributions.

---

## Contributing

Contributions and improvements are welcome. Open an issue or submit a pull request. If you want, I can:
- create a `requirements.txt` from the notebook environment,
- rename the notebook(s) to a clearer naming convention,
- add a Lab1 README with step instructions (I already added one),
- prepare a template for future labs.

---

## License

This repository is licensed under the MIT License — see `LICENSE`.

---

## Author

**Binhhere** — Student / Instructor (CSW331-style labs)

