# 📷 Image Processing & Computer Vision — APU Assignments

Two computer vision projects built for the **Image Processing & Computer Vision (IPCV)** module at Asia Pacific University.

**Lecturer:** Assoc. Prof. Dr. V. Sivakumar | **Intake:** APUMP2504AI

---

## 📁 Repository Structure

```
image-processing-cv/
├── Barcode_QR_Detection_System.ipynb   # Assignment 2 — main notebook
├── data/
│   └── OCR_Preprocessing.mat           # Assignment 1 — MATLAB dataset
└── reports/
    ├── Assignment1_OCR_Preprocessing.pdf
    └── Assignment2_Barcode_QR_Detection.pdf
```

---

## 🔍 Assignment 1 — OCR Preprocessing

**Objective:** Design and evaluate a preprocessing pipeline to improve OCR accuracy on noisy, skewed, or low-contrast document images.

### Techniques Implemented (in MATLAB)
- Grayscale conversion
- Binarization (Otsu + Adaptive)
- Noise removal (Gaussian, Median filtering)
- Skew detection and correction
- Morphological operations (erosion, dilation, opening, closing)
- Edge detection (Canny, Sobel)
- Contrast enhancement (CLAHE)
- Top-Hat filtering for uneven illumination

### Data
The `.mat` file in `/data/` contains the processed image matrices used for evaluation.

---

## 📦 Assignment 2 — Barcode & QR Code Detection System

**Objective:** Build a real-time detection system for EAN-13 barcodes and QR codes using a multi-stage image preprocessing pipeline.

### Tech Stack
| Tool | Purpose |
|---|---|
| Python + OpenCV | Image preprocessing and detection |
| Pyzbar | Barcode/QR decoding |
| Gradio | Real-time interactive GUI |
| scikit-learn | Evaluation metrics |

### Preprocessing Pipeline
1. Grayscale conversion
2. Non-Local Means Denoising
3. Unsharp masking (edge sharpening)
4. Top-Hat filtering (uneven background removal)
5. Adaptive thresholding
6. Morphological operations

### Results

| Metric | Score |
|---|---|
| Precision | High |
| Recall | High |
| F1-Score | High |
| Delay Penalties | None |

The system detects and decodes EAN-13 barcodes and QR codes with visual overlay output, tested on diverse real-world datasets.

---

## 🚀 How to Run (Assignment 2)

### Google Colab (Recommended)
1. Upload `Barcode_QR_Detection_System.ipynb` to [Google Colab](https://colab.research.google.com/)
2. Run the first cell to install dependencies:
```bash
pip install pyzbar gradio
apt install -y libzbar0
```
3. Upload your barcode/QR code images when prompted
4. The Gradio interface launches for real-time testing

### Local
```bash
pip install opencv-python pyzbar gradio scikit-learn matplotlib numpy
jupyter notebook Barcode_QR_Detection_System.ipynb
```

---

## 📦 Dependencies

```
opencv-python
pyzbar
gradio
scikit-learn
matplotlib
numpy
```

---

## 👤 Author

**Saad Bin Eqbal** | TP082523  
MSc Artificial Intelligence — Asia Pacific University (APU), Malaysia
