# Automated Image-Based Plant Disease Severity Phenotyping Using OpenCV in Python

## Overview
Visual estimation of foliar disease severity in plant pathology is prone to human subjectivity and inter-rater bias. **High-throughput image-based phenotyping** provides objective, reproducible quantification of necrotic and chlorotic leaf lesions to support disease resistance screening and **Integrated Pest Management (IPM)**.

This repository implements an automated computer vision pipeline in **Python (`OpenCV`, `NumPy`, `Matplotlib`)** using **HSV color-space segmentation** to partition healthy chlorophyll tissue from necrotic lesions and compute quantitative **Disease Severity (%)**.

## Methodology
* **Color-Space Transformation:** Converted RGB foliar imagery into **HSV (Hue, Saturation, Value)** color space to isolate green photosynthetic tissue (`Hue: 35–85`) from brown/yellow necrotic lesions (`Hue: 5–30`).
* **Pixel-Level Area Quantification:** Calculated pixel counts for healthy vs. diseased regions to determine exact foliar infection percentages across healthy, moderate, and severe disease phenotypes.

## Key Outputs
![Plant Disease Phenotyping Segmentation](Plant_Disease_Phenotyping_Segmentation.png)

* **`Plant_Disease_Severity_Phenotyping.ipynb`**: Complete reproducible Google Colab / Jupyter Notebook pipeline.
* **`Plant_Disease_Phenotyping_Segmentation.png`**: Multi-panel segmentation visualization comparing original leaves, healthy chlorophyll masks, and necrotic lesion masks.
* **`Plant_Disease_Severity_Metrics.csv`**: Quantitative pixel-area and disease severity (%) dataset.
