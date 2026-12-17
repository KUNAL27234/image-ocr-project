[README.md](https://github.com/user-attachments/files/36481720/README.md)
# Handwritten Character OCR (EMNIST + CNN)

A small end-to-end OCR demo: preprocessing, character segmentation and CNN
classification of a simulated scanned handwritten line.

## Pipeline
1. Load EMNIST *byclass* labels (62 classes: `0-9`, `A-Z`, `a-z`).
2. Generate synthetic 28x28 character images from those labels.
3. Build a noisy "scanned" line of characters.
4. Gaussian blur -> Otsu binarization -> contour-based segmentation.
5. Train a 2-conv-layer PyTorch CNN.
6. Classify each segmented character and draw the result.

## Project structure
```
image-ocr-project/
├── Image-project.ipynb   # notebook version (step-by-step with plots)
├── src/ocr_pipeline.py   # same pipeline as a runnable script
├── data/                 # put the EMNIST label file here (git-ignored)
├── models/               # saved weights (git-ignored)
├── outputs/              # generated images (git-ignored)
├── requirements.txt
└── .gitignore
```

## Setup
```bash
python -m venv .venv
.venv\Scripts\activate        # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
```

Download `emnist-byclass-train-labels-idx1-ubyte.gz` and place it in `data/`.

## Run
```bash
python src/ocr_pipeline.py
```
or open `Image-project.ipynb` in VS Code and run all cells.

## Note
Only labels are used from EMNIST; the character images are synthesized with
OpenCV, so accuracy numbers reflect the synthetic data, not real handwriting.
