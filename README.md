# Image Processing Labs

**Hands-on computer vision experiments using Python, OpenCV and Jupyter.**

Explore how basic operations change an image: grayscale conversion, histograms, equalization, blurring and thresholding.

<div align="center">
<table><tr><th>Sample input</th><th>Grayscale output</th></tr><tr><td><img src="Lab1/pic.jpg" width="300" alt="Sample input"></td><td><img src="Lab1/pic_gray_output.jpg" width="300" alt="Grayscale output"></td></tr></table>
</div>

## Start the lab

```bash
python -m venv venv
pip install jupyter numpy matplotlib opencv-python pillow scikit-image
jupyter lab
```

Activate the virtual environment before installing the packages (`source venv/bin/activate` on macOS/Linux or `venv\Scripts\Activate.ps1` on PowerShell).

Open [Lab 2.ipynb](Lab1/Lab%202.ipynb) and run its cells. The notebook reads the local images and saves generated outputs in the lab folder.

## Explore the materials

- [Lab instructions](Lab1/README.md)
- [Notebook and sample images](Lab1/)
- [MIT License](LICENSE)

A collection of educational exercises and lab reports maintained by Binhhere.