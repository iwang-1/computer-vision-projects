# computer-vision-projects

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Six computer vision notebooks in Python (NumPy, OpenCV, PyTorch). Each one implements an algorithm
from scratch where it can and shows the results in the saved output.

| Notebook | What it does |
|---|---|
| `hybrid-images.ipynb` | Hybrid images from low-pass and high-pass filtered pairs; Gaussian and Laplacian pyramids; FFT views |
| `corner-detection-tracking.ipynb` | Harris corner detector and a Lucas-Kanade feature tracker with coarse-to-fine registration |
| `icp-alignment-and-sift-matching.ipynb` | Aligning shapes with ICP and an affine fit; matching SIFT features with a distance threshold and with a ratio test |
| `epipolar-geometry-homography.ipynb` | Fundamental matrix from the normalized 8-point algorithm with RANSAC; homography with RANSAC for image stitching |
| `structure-from-motion.ipynb` | Affine structure from motion: a 3D point cloud from tracked points |
| `segmentation-and-generation.ipynb` | Running the pre-trained Segment Anything (SAM) model from a point prompt and generating images from a text prompt with Stable Diffusion 2.1 |

The input images and data files are not included, so the notebooks will not run as they are.
The `segmentation-and-generation` notebook needs a GPU.
