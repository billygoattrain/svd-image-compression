# How Much of a Photo Can You Throw Away? — SVD Image Compression

![Original camera image and three SVD approximations](figures/hero.png)

**A 512 × 512 camera image can be represented with 12.18× fewer SVD factor values at 9.88% relative error; turning simple stripes by only 5° increases the terms needed for 5% error from 1 to 69.**

## The question

How much visual detail can we preserve while storing fewer matrix values? Why do some patterns require far fewer singular components than others? We explored this using photographs, printed text, and artificially constructed image patterns.

## The idea

A grayscale image is a matrix of pixel intensities. Singular value decomposition writes it as a sum of rank-one pieces:

$$A = \sigma_1 u_1v_1^T + \sigma_2 u_2v_2^T + \cdots.$$

Keeping only the first `k` pieces gives a rank-`k` approximation, storing `k(m+n+1)` numerical values instead of `mn`. The Eckart–Young theorem guarantees the smallest Frobenius error among rank-`k` approximations. These are **value-count ratios**, not measured PNG/JPEG file-size ratios.

## Results

**1. Storage versus quality.** The sample camera image reached **9.88% relative error at k=21**, using **12.18× fewer theoretical factor values**. My 800 × 600 photograph reached the 10% error target at **k=17 (20.15× fewer values)**, but **k=34 (about 7.39% error, 10.08×)** is a clearer choice when facial and background detail matter.

![Camera and text reconstruction error versus rank and theoretical compression](figures/error_vs_ratio.png)

**2. Which images SVD likes.** For a 256 × 256 stripe pattern, a **5° tilt changed the rank needed for 5% relative error from 1 to 69**. Straight stripes and checkerboards have repeated row patterns and compress readily; tilted lines, circular edges, and random noise are harder to represent with only a few rank-one terms.

![Required rank versus stripe angle](figures/angles.png)

## Limitations

The theoretical ratio only counts stored numerical entries; actual file bytes depend on the numerical data type, metadata, and the format. A low Frobenius error does not guarantee readable text or preserved facial features, so visual comparisons are essential.

## How to run it

All five notebooks are in `notebooks/`. Open the links below in Google Colab and select **Runtime → Restart session and run all**. Each notebook loads this public repository without requiring an interactive upload.

| Notebook | Open in Colab |
|---|---|
| 01 — Images as matrices | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/billygoattrain/svd-image-compression/blob/main/notebooks/01_image_as_matrix.ipynb) |
| 02 — SVD approximation | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/billygoattrain/svd-image-compression/blob/main/notebooks/02_svd_approximation.ipynb) |
| 03 — Measuring compression | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/billygoattrain/svd-image-compression/blob/main/notebooks/03_measuring_compression.ipynb) |
| 04 — Which images compress well? | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/billygoattrain/svd-image-compression/blob/main/notebooks/04_which_images.ipynb) |
| 05 — Hero figure | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/billygoattrain/svd-image-compression/blob/main/notebooks/05_hero_figure.ipynb) |

For local use, install `pip install -r requirements.txt` from the repository root, then open the notebooks using Jupyter. The six reusable functions are in `src/compress.py`. Figures can be regenerated from the repository root with `python scripts/build_figures.py`.

## Data and references

- Camera, astronaut, and printed text images: `skimage.data` (scikit-image sample data; see project/package licensing).
- `data/my_photo.png`: personal photograph supplied by the student, converted to grayscale. The date was not specified; see `data/README.md`.
- Eckart, C., and Young, G. (1936), *The approximation of one matrix by another of lower rank*, *Psychometrika* 1, 211–218.
- MATH 344L, University of South Carolina, Fall 2026.

## Use of AI tools

ChatGPT assisted with developing initial notebooks, Python utilities, calculations, written explanation drafts, GitHub repository organization, and code reviews against the course handouts. The student ran and reviewed notebook outputs in Google Colab and is responsible for understanding, checking, and submitting the work.

## About

Izaiyah Gleaton — MATH 344L: Applied Linear Algebra Lab, University of South Carolina, Fall 2026.
