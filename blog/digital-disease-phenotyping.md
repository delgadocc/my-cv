---
title: "Digital Disease Phenotyping with UAVs: Detecting Rice Hoja Blanca Virus"
date: 2019-08-02
authors:
  - name: Cristhian C. Delgado F.
description: Using UAV imagery and machine learning to accelerate disease detection in rice breeding programs.
tags:
  - Remote Sensing
  - Machine Learning
  - Agriculture
  - Phenotyping
keywords:
  - UAV
  - Vegetation Indices
  - Rice Hoja Blanca Virus
  - Precision Agriculture
---

# Digital Disease Phenotyping with UAVs

Monitoring plant diseases at scale is one of the biggest bottlenecks in modern agriculture. In this project, I worked on a **high-throughput phenotyping pipeline** to detect *Rice Hoja Blanca Virus (RHBV)* using UAV imagery and machine learning.

The goal: replace slow, subjective field evaluations with a **fast, scalable, and data-driven approach**.

---

## 🌾 The Problem

Rice Hoja Blanca Virus is a major threat to rice production, causing:

- Chlorotic streaks  
- Dwarfism  
- Grain discoloration  
- Yield losses up to **100%**

Traditional evaluation methods rely on human scoring:

- Slow (up to 1 month)
- Labor-intensive
- Subjective
- Static (no temporal dynamics)

In our dataset, even expert evaluations showed only about **80% agreement**, highlighting the variability of manual scoring.

---

## 🚁 A Remote Sensing Approach
We used UAV-based multispectral imaging to monitor crops at scale.

<img src="../img/uav_flight.gif" alt="UAV flight" width="600">

**Field setup:**
- 📍 CIAT experimental station (Colombia)
- 🌱 ~4,500 rice plots
- 📷 MicaSense RedEdge camera
- 🚁 UAV flights capturing ~860 images per flight
- 📡 GNSS RTK positioning with 12 Ground Control Points (GCPs)

This allowed us to move from manual inspection to **high-resolution spectral data**.

---

## 🔄 The Processing Pipeline

The pipeline transforms raw aerial images into disease predictions.

<img src="../img/rhbv_pipeline.png" alt="RHBV pipeline" width="600">

### 1. Pre-processing
- Radiometric corrections (sensor calibration, vignette correction)
- Alignment and normalization of images

### 2. Reflectance Map Generation
- Conversion from raw pixel values to physical reflectance

### 3. Radiometric Calibration
- Empirical Line Calibration (ELC) using spectrally calibrated reference panels

<img src="../img/elc_calibration.gif" alt="ELC calibration" width="350">

### 4. Crop Masking
- Segment vegetation from soil/background

<img src="../img/crop_masking.gif" alt="Crop Masking" width="500">

### 5. Vegetation Indices (VI)
-  We compute spectral indices such as NDVI to capture plant health signals.

<img src="../img/NDVI.png" alt="NDVI" width="500">

### 6. Feature Extraction
- Aggregate statistics per plot (mean, variance, etc.)

<img src="../img/features.png" alt="Features" width="250">

### 7. Machine Learning
- Models: Support Vector Machines (SVM), Random Forest (RF)
- Feature selection for optimal performance

<img src="../img/ml_pipeline.png" alt="ML pipeline" width="450">

---

## 📊 Results
<img src="../img/classification.png" alt="Classification" width="400">

The pipeline significantly improved efficiency:

- ⏱️ **Processing time reduced**: from ~1 month → **~5 hours**
- 🎯 **Model accuracy**: ~84% overall precision
- 📉 **Training data**: only ~8% of dataset (check varieties)

This demonstrates that **digital phenotyping can scale efficiently while maintaining strong predictive performance**.

---

## 🙏 Acknowledgments

This work was developed in collaboration with the International Center for Tropical Agriculture (CIAT) and partners from the Alliance of Bioversity International & CIAT.

Special thanks to:

- The rice breeding and plant pathology teams for field evaluations  
- The CIAT Phenomics Platform for UAV data acquisition  
- Researchers and collaborators involved in data processing and modeling  

Their contributions were essential to advancing high-throughput phenotyping for disease detection.

---

## 🔗 More Information

- Drone-assisted breeding story (CIAT):  
  https://alliancebioversityciat.org/stories/how-drone-assisted-breeding-can-help-stop-rice-hoja-blanca-disease  

- IEEE publication:  
  https://ieeexplore.ieee.org/document/8897854/  

---