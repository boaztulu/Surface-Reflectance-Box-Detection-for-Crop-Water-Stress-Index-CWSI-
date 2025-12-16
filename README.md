# Surface Reflectance Box Detection for CWSI Calculation

## 📌 Overview
This repository contains the source code for automating the detection of radiometric calibration panels (reference surfaces) in UAV-based RGB and thermal imagery. The extracted reflectance values are utilized to normalize image data for the calculation of the **Crop Water Stress Index (CWSI)** in agricultural fields.

This project is part of a PhD research initiative at the **Department of Agricultural and Biological Engineering, University of Florida**.

## 🚀 Features
* **Automated Detection:** Utilizes computer vision (YOLOv8 / OpenCV) to identify calibration boxes (white/black panels) in dense field plots.
* **Batch Processing:** Handles large datasets of plot-separated imagery (e.g., `Plot24_12-16-22.tif`).
* **Data Extraction:** Computes mean pixel intensity for the reference surfaces to establish baselines for wet (Twet) and dry (Tdry) temperatures.
* **CSV Export:** Exports structured data linking specific plots to their calibration values.

## 📂 Data Structure
The input data typically consists of plot-level imagery extracted from orthomosaics.
* **Input Format:** `.tif` or `.jpg`
* **Naming Convention:** `Plot{ID}_{Date}.tif` (e.g., `Plot24_12-16-22.tif`)

## 🛠️ Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/btulu/Reference-Surface-Detection-CWSI.git](https://github.com/btulu/Reference-Surface-Detection-CWSI.git)
   cd Reference-Surface-Detection-CWSI
