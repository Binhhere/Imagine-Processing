# Imagine-Processing

Imagine-Processing is a small collection of image-processing lab materials and examples for learning and teaching basic computer vision techniques. It contains Jupyter notebooks, a lab report, and sample images used in exercises for the CSW331 lab.

## Repository contents

- README.md — project overview and instructions (this file).
- LICENSE — project license (MIT).
- Lab1/ — Lab 1 materials: notebook, report, and sample images.

## Highlights

- Lab1/Lab 2.ipynb — Jupyter notebook demonstrating common image-processing tasks with OpenCV and Matplotlib (reading images, converting to grayscale, histogram analysis, equalization, thresholding, blurring, flipping, and saving results).
- Lab1/CSW331_Lab_Practice_01_Report.pdf and .docx — Lab report in PDF and Word formats.
- Lab1/*jpg, *png, *jfif — sample images used by the notebook.

## Requirements

Recommended environment (Python 3.8+):

- jupyter
- numpy
- matplotlib
- opencv-python
- pillow
- scikit-image (optional)

You can create a virtual environment and install dependencies with:

```bash
python -m venv venv
# macOS / Linux
source venv/bin/activate
# Windows (PowerShell)
# .\venv\Scripts\Activate.ps1

pip install --upgrade pip
pip install jupyter numpy matplotlib opencv-python pillow scikit-image
```

If you'd like, I can add a `requirements.txt` or `environment.yml` to pin exact versions.

## How to run the notebook

1. Activate the virtual environment and install dependencies (see above).
2. Start Jupyter:

```bash
jupyter notebook
# or
jupyter lab
```

3. Open `Lab1/Lab 2.ipynb` in the Jupyter UI and run the cells. The notebook reads images from the `Lab1/` directory (for example `pic.jpg`) and writes intermediate outputs such as `pic_gray_output.jpg`.

Notes:
- The notebook overrides `cv2.imshow` to display images inline using Matplotlib, so it runs well inside Jupyter.
- If you open the notebook outside Jupyter and expect GUI windows, ensure OpenCV is built with the appropriate GUI backend for your platform.

## Suggested improvements

- Add `requirements.txt` to lock dependency versions.
- Rename `Lab 2.ipynb` to a more descriptive filename (e.g., `lab1_image_processing.ipynb`).
- Add a short README inside `Lab1/` describing each file in that folder.

## Contributing

Contributions are welcome. If you want me to:
- add a requirements file,
- rename notebooks,
- or improve the notebook documentation,
I can make those changes and open a pull request for you.

## License

This project is provided under the MIT License. See the `LICENSE` file for details.

## Contact

GitHub: @Binhhere
