# 🛰️ Satellite Image Processing Pipeline

An end-to-end Python pipeline for processing, enhancing, analyzing, and securing geographic and satellite imagery using advanced Digital Image Processing (DIP) techniques, machine learning, and cryptography.

---

## 📖 Project Overview

This project implements a complete **5-Unit Digital Image Processing (DIP) Pipeline** designed to ingest raw high-resolution imagery, perform restoration and enhancement, extract critical geological and structural features, segment terrains, and apply security mechanisms like watermarking and steganography.

Additionally, the pipeline tracks the **Shannon Entropy** at every processing stage to mathematically assess information retention and loss.

---

## 🛠️ Pipeline Structure

The pipeline is organized into **5 core units** covering **22 distinct image operations**:

### 📦 Unit 1: Ingestion, Sampling & Quantization
1. **Sampling:** Lowering spatial resolution through spatial downsampling and resizing.
2. **Quantization:** Reducing gray-level depth (amplitude quantization) to simulate low-bit sensors.
3. **Color Models:** Translating BGR source imagery into HSV (Hue, Saturation, Value) representations.
4. **Basic Operations:** Direct pixel value modifications (e.g., global brightness offsets).

### ⚡ Unit 2: Mathematical Transforms, Histograms & Spatial Filtering
5. **Image Negative:** Gray-level inversion to highlight details in low-intensity regions.
6. **Histogram Equalization:** Global contrast enhancement by linearizing cumulative distributions.
7. **Gaussian Smoothing:** Low-pass filtering to eliminate high-frequency background noise.
8. **Laplacian Sharpening:** High-pass filtering to enhance boundaries and fine geological details.
9. **Fourier Transform (FFT):** Transitioning to the frequency domain to compute 2D magnitude spectrums.

### 📐 Unit 3: Multi-resolution Analysis, Restoration & Compression
10. **Image Pyramids:** Gaussian down-sampling to support multi-scale object detection.
11. **Median Restoration:** Non-linear spatial filtering to clean Salt & Pepper sensor noise.
12. **Wavelet Transform:** 2D Discrete Wavelet Transform (Haar) to extract approximation (LL) sub-bands.
13. **JPEG Compression:** Frequency-based lossy compression leveraging discrete cosine transforms.

### 🔍 Unit 4: Segmentation, Morphological Operations & Dimensionality Reduction
14. **Canny Edge Detection:** Multi-stage edge detection for structural layout mapping.
15. **Otsu Thresholding:** Global optimal bimodal binarization.
16. **Distance Transform:** Pixel-to-boundary distance mapping for region isolation.
17. **Region Segmentation:** Morphological closing operations to cluster neighboring segments.
18. **Principal Component Analysis (PCA):** Reducing image channel dimensionality to capture maximum variance.

### 🔐 Unit 5: Machine Learning, Security & Compositing
19. **K-Means Clustering:** Unsupervised terrain segmentation based on color signatures.
20. **Digital Watermarking:** Injecting visible text overlays for intellectual property protection.
21. **LSB Steganography:** Encoding secret payloads into the Least Significant Bits of pixel arrays.
22. **Compositing:** Blending raw imagery with thermal/density heatmaps using weighted overlays.

---

## 📊 Analytical Outputs & Metrics

### 📈 Entropy Analysis
Every step is evaluated for **Shannon Entropy ($H$)** to track information density:
$$H = -\sum_{i} P(x_i) \log_2 P(x_i)$$

For a sample image, the entropy progression is logged dynamically:
* Ingestion/Sampling: High information preservation.
* Quantization/Binarization: Drastic reduction in information redundancy.
* Steganography/Watermarking: Minimal modification to overall statistical properties.

The full results are written automatically to [Report_Analysis.txt](file:///Report_Analysis.txt).

### 📁 Output Structure
Running the pipeline generates:
* **`Report_Comparisons/`**: Visual side-by-side comparisons of each step (Input vs. Processed Output).
* **`Report_Matrices/`**: Text-based $10 \times 10$ downsampled pixel matrices representing raw values at each pipeline step.
* **`Report_Analysis.txt`**: Consolidated log of the pipeline execution and entropy transitions.

---

## 🚀 Getting Started

### 📋 Prerequisites
Make sure you have python 3.8+ installed. Install the necessary libraries using `pip`:

```bash
pip install opencv-python numpy tifffile scikit-image scikit-learn scipy pywavelets matplotlib
```

### 🏃 Running the Pipeline

1. **Full Pipeline Execution (Generates Images & Matrices):**
   ```bash
   python main.py
   ```
   This will process `img3.jpg` and populate the `Report_Comparisons/` and `Report_Matrices/` directories.

2. **Statistical Analysis Execution:**
   ```bash
   python get_entropies.py
   ```
   This outputs the pipeline's entropy calculations directly to the console.