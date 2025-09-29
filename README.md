<h1 align="center">🐟 Detection of Floating Trout Farming Cages in Lake Titicaca</h1>
<h3 align="center">Using Sentinel-2 Imagery & YOLO Deep Learning Models</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue" alt="Python"/>
  <img src="https://img.shields.io/badge/YOLO-v8%20|%20v11%20|%20v12-green" alt="YOLO"/>
  <img src="https://img.shields.io/badge/Satellite-Sentinel--2-orange" alt="Sentinel-2"/>
  <img src="https://img.shields.io/badge/License-MIT-lightgrey" alt="License"/>
</p>

---

## 📌 Overview
This repository accompanies the article:  
**"Detection of Floating Trout Farming Cages in the Bays of Juli and Pomata, Lake Titicaca (Peru), Using Sentinel-2 Imagery"**.  

The project explores the detection of **floating aquaculture cages** using **free satellite imagery (Sentinel-2)** and **YOLO object detection models**.

---

## 🚀 Key Features
- 🌍 Sentinel-2 preprocessing pipeline (Google Earth Engine).  
- 📝 Collaborative annotation with **Label Studio**.  
- 🔧 Dataset tiling, augmentation, and hyperparameter tuning with **Optuna**.  
- 🤖 Training with **YOLOv8, YOLO11, and YOLO12**.  
- 📊 Reproducible metrics (precision, recall, mAP).  

---

## 📊 Main Results

<p align="center">
  <img src="results/figures/example_predictions.png" alt="Predictions Example" width="70%"/>
</p>

| Model   | Images | Epochs | Batch | mAP50 (val) | Precision | Recall |
|---------|--------|--------|-------|-------------|-----------|--------|
| YOLOv8m | 233    | 300    | 24    | **0.5453**  | 0.61      | 0.53   |
| YOLO11L | 233    | 150    | 16    | 0.5373      | 0.59      | 0.51   |
| YOLO12L | 233    | 150    | 16    | 0.5268      | 0.59      | 0.49   |

---

## 📂 Repository Structure
```bash
data/          # Sentinel-2 mosaics & labels
notebooks/     # Preprocessing, training, evaluation
results/       # Figures, tables, metrics
README.md      # Project documentation
