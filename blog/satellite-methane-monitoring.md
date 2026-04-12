---
title: "Satellite-Based AI Emulators for Monitoring Agricultural Methane Emissions"
date: 2024-09-06
authors:
  - name: Cristhian C. Delgado F.
description: Using satellite data and AI emulators to enable scalable monitoring of agricultural methane emissions.
tags:
  - Remote Sensing
  - Machine Learning
  - Climate Science
  - Environmental Monitoring
keywords:
  - Methane Emissions
  - Satellite Data
  - AI Emulators
  - Atmospheric Transport Models
  - Deep Learning
---

Monitoring methane (CH₄) emissions at scale is a major challenge in climate science, particularly in agricultural systems. In this project, I developed **AI-based emulators** to accelerate methane emission estimation using satellite observations and atmospheric models.

The goal: replace **computationally expensive physical simulations** with **fast, scalable, and data-driven models**.

---

## 🌍 The Problem

In New Zealand, methane emissions are primarily driven by livestock:

- 🐄 ~89% of emissions come from agriculture  
- 🌫️ Methane is a potent greenhouse gas with high short-term impact  
- 📉 Accurate monitoring is essential for mitigation strategies  

Current measurement techniques include:

- GreenFeed systems  
- SF₆ tracer methods  
- Eddy covariance towers  
- Aircraft-based measurements  

While effective, these approaches are:

- Expensive  
- Limited in spatial coverage  
- Difficult to scale  

---

## 🛰️ A Satellite-Based Approach

Satellites like TROPOMI provide global methane concentration data.

However, there is a key challenge:

> Satellites measure **concentration**, not **emissions (fluxes)**.

<img src="../img/xch4.gif" alt="Methane concentration" width="600">

This represents what satellites observe: a **column-integrated concentration field** of methane in the atmosphere. It is a blended signal and does not directly reveal emission locations.

<img src="../img/ch4f.gif" alt="Methane emissions" width="600">

In contrast, methane emissions originate from **localized surface sources**, which then disperse and evolve through atmospheric transport before being observed from space.

---

### This introduces complexity:

- Atmospheric transport distorts observed signals  
- Wind patterns spread and reshape methane plumes  
- Each satellite pixel mixes **background methane + local emissions**

---

## ⚙️ From concentrations to emissions (the inverse problem)

To overcome these limitations, we use an **inverse modeling approach** that combines models with satellite observations:

<img src="../img/inversion.png" alt="Prior to posterior inversion workflow" width="600">

The idea is to move from **what we observe** back to **what causes it**:

- **Prior**  
  Initial estimate of emissions based on inventories or previous knowledge.

- **Forward model (e.g. GEOSCHEM)**  
  Converts emissions into expected atmospheric methane concentrations using Atmospheric Transport Models (ATMs), driven by meteorological fields.

- **Observations (e.g. TROPOMI)**  
  What satellites actually measure in the atmosphere.

- **Residual (model - observation)**  
  The mismatch between simulation and reality.

- **Posterior**  
  The updated emissions estimate after correcting the prior using observations.

This framework allows us to infer emissions indirectly, even though satellites only measure atmospheric concentrations, not fluxes. However, ATMs require considerable time and high computational cost to run.

---

## ⚡ The AI Emulator Approach

We propose using **deep learning models as emulators** of atmospheric simulations.

<img src="../img/U_net.png" alt="U-net" width="600">

Instead of running expensive simulations repeatedly, we train a model that learns to approximate them:

- **Encode satellite data** into compact spatial features (downsampling path)  
- **Capture multi-scale patterns** such as plume structure and background signals  
- **Decode to high-resolution outputs** via upsampling and skip connections  
- **Preserve fine spatial details** by merging low- and high-level features  
- **Predict methane emission fields** directly from observations  

Once trained, the model enables **fast, near real-time inference** without rerunning simulations.

---

## 🔄 The Processing Pipeline

We use a **hierarchical training strategy** to capture both global dynamics and local precision.

<img src="../img/ai_pipeline.gif" alt="AI emulator pipeline" width="600">

- **Global pre-training (CAMS, 100 km resolution):**  
  Learn large-scale atmospheric transport and background methane signals from global datasets.

- **Regional transfer learning (IMI, 25 km resolution):**  
  Fine-tune the model to capture localized plume structures and regional emission patterns.

- **Real-time inference:**  
  Deploy the trained model on the AI platform to process satellite data and stream results to Earth Engine for immediate visualization.

---

## 🖥️ Demo

<img src="../img/demo.gif" alt="Demo" width="600">

---

## 📊 Results

The AI emulator achieved strong performance:

- 📈 **R² > 0.95** (high agreement with physical models)  
- ⚡ **Massive speed-up** compared to ATMs  
- 🔁 Successful **transfer learning** between datasets  

This demonstrates that AI models can potentially approximate complex atmospheric simulations while enabling real-time scalability.

---

## 🙏 Acknowledgments

This work was developed as part of a PhD research project at the **University of Otago**, with guidance from:

- Dr. Pascal Sirguey (Remote Sensing)  
- Dr. Peter Whigham (Spatial Modelling)  
- Dr. Grant Dick (Artificial Intelligence)  

We acknowledge collaboration from:

- **NIWA (National Institute of Water and Atmospheric Research)**  
  - Dr. Alex Geddes (Atmospheric Modelling)  
  - Dr. Beata Bucosa (Atmospheric Modelling)  

- **Harvard University**  
  - Lucas Estrada (Atmospheric Modelling)   

This work has been further supported and recognized through:

- [Space for Planet Earth Challenge (2024) — Grand Prize](https://spacebase.co/news-and-events/university-of-otago-and-methane-mavericks-win-grand-prizes-at-space-for-planet-earth-challenge/): Awarded for advancing satellite-based methane monitoring.  
- [Google PhD Fellowship (2023)](https://research.google/programs-and-events/phd-fellowship/recipients/?filtertab=2023): Awarded for research in machine learning.  
- [PhD Scholarship (2021)](https://minciencias.gov.co/convocatorias/formacion-y-vinculacion-capital-humano-alto-nivel/convocatoria-doctorados-en-el/): Colombian Ministry of Science, Technology and Innovation.  

---

## 🔗 More Information

- [SpaceBase Challenge Presentation](https://www.youtube.com/watch?v=y2kKrq-dO-k) 

---