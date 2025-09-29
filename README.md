🐟 Detection of Floating Trout Farming Cages in Lake Titicaca using Sentinel-2 & YOLO
📌 Overview

This repository contains the workflow and experiments for the article:
"Detection of Floating Trout Farming Cages in the Bays of Juli and Pomata, Lake Titicaca (Peru), Using Sentinel-2 Imagery".

The goal is to detect floating aquaculture cages in high-Andean ecosystems using Sentinel-2 imagery (10 m) and YOLO deep learning models.

🚀 Key Features

Preprocessing pipeline for Sentinel-2 imagery (Google Earth Engine).

Collaborative annotation with Label Studio (YOLO format).

Dataset tiling, augmentation, and Bayesian optimization with Optuna.

Experiments with YOLOv8, YOLO11, and YOLO12.

Reproducible results with precision, recall, and mAP metrics.

📊 Main Results

Best model: YOLOv8m (300 epochs, batch=24)

Validation mAP50 ≈ 0.5453

Balanced precision (0.61) and recall (0.53)

Limitation: Sentinel-2 spatial resolution (10 m/pixel)
📂 Repository Structure
data/          # Sentinel-2 ROIs, processed mosaics, and labels
notebooks/     # Jupyter notebooks for preprocessing, training, evaluation
results/       # Figures, tables, and experimental outputs
README.md      # Project documentation
