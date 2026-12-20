# Logical Constraints Anomaly Detection Benchmark

## 1. Project Overview

The **Logical Constraints Anomaly Detection Benchmark** is a Computer Vision and Deep Learning project focused on detecting both structural and logical anomalies in industrial products.

Traditional anomaly detection systems primarily identify visible defects such as scratches, dents, and contamination. However, industrial products can also contain logical errors, such as missing components, incorrect object placement, or unexpected arrangements.

This project explores anomaly detection techniques that identify both visual defects and violations of logical constraints using primarily normal training images.

<img width="1377" height="921" alt="image" src="https://github.com/user-attachments/assets/04c86dea-3ec2-4542-ab2d-b43ec379fe54" />


## 2. Project Objectives

- Detect structural anomalies in industrial products.
- Identify missing or misplaced components.
- Understand spatial relationships between objects.
- Detect violations of predefined logical constraints.
- Explore unsupervised anomaly detection techniques.
- Evaluate anomaly detection models using benchmark metrics.
- Generate anomaly localization maps.
- Improve automated industrial quality inspection.

## 3. Dataset Information

This project uses the **MVTec LOCO AD (Logical Constraints Anomaly Detection)** dataset.

Dataset characteristics:

- Total images: 3,644
- Training images: 1,772
- Validation images: 304
- Testing images: 1,568
- Categories: 5
- Pixel-level anomaly annotations available.

### Dataset Categories

| Category | Description |
|---|---|
| Breakfast Box | Arrangement of breakfast items |
| Screw Bag | Correct arrangement of screws |
| Pushpins | Object placement and arrangement |
| Splicing Connectors | Connector arrangement |
| Juice Bottle | Bottle and packaging inspection |

## 4. Types of Anomalies

### A. Structural Anomalies

Physical defects affecting the appearance of an object.

Examples:
- Scratches
- Dents
- Contamination
- Damaged components
- Surface irregularities

### B. Logical Anomalies

Violations of expected object arrangements or relationships.

Examples:
- Missing components
- Incorrect object placement
- Unexpected object quantities
- Incorrect object arrangements
- Invalid spatial relationships

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| NumPy | Numerical operations |
| Pandas | Data handling |
| OpenCV | Image processing |
| Matplotlib | Visualization |
| Seaborn | Data visualization |
| PyTorch | Deep Learning |
| Torchvision | Computer Vision |
| Scikit-learn | Evaluation metrics |
| Jupyter Notebook | Experimentation |

## 6. Project Workflow

1. Dataset Collection
2. Dataset Exploration
3. Image Preprocessing
4. Exploratory Data Analysis
5. Normal Image Feature Extraction
6. Structural Anomaly Detection
7. Logical Anomaly Detection
8. Model Training
9. Anomaly Localization
10. Model Evaluation
11. Result Visualization

## 7. Expected Outputs

- Normal and anomalous image classification.
- Structural defect detection.
- Logical constraint violation detection.
- Anomaly heatmaps.
- Pixel-level anomaly localization.
- Model performance evaluation.
- Comparison of anomaly detection approaches.

## 8. Evaluation Metrics

The following metrics can be explored:

- Image-level AUROC
- Pixel-level AUROC
- Average Precision (AP)
- PRO (Per-Region Overlap)
- Precision
- Recall
- F1-Score

## 9. Applications

- Industrial quality inspection
- Automated manufacturing
- Assembly verification
- Product packaging inspection
- Component placement verification
- Smart factory automation
- Computer Vision-based quality control

## 10. Repository Structure

```text
Logical-Constraints-Anomaly-Detection/
│
├── dataset/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_dataset_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_structural_anomaly_detection.ipynb
│   ├── 04_logical_anomaly_detection.ipynb
│   └── 05_model_evaluation.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── feature_extraction.py
│   ├── anomaly_detection.py
│   ├── localization.py
│   └── evaluation.py
│
├── models/
│
├── results/
│   ├── predictions/
│   └── visualizations/
│
├── requirements.txt
├── .gitignore
└── README.md
```

## 11. Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project:

```bash
cd Logical-Constraints-Anomaly-Detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 12. Future Improvements

- Implement PatchCore for structural anomaly detection.
- Explore feature-based anomaly detection.
- Implement object detection for component verification.
- Develop spatial relationship analysis.
- Explore graph-based logical anomaly detection.
- Build a real-time industrial inspection application.
- Develop a web-based anomaly detection dashboard.

## 13. Dataset and References

Official Dataset:

https://www.mvtec.com/research-teaching/datasets/mvtec-loco-ad

Research Paper:

Beyond Dents and Scratches: Logical Constraints in Unsupervised Anomaly Detection and Localization (2022).

DOI: 10.1007/s11263-022-01578-9

## 14. License

The MVTec LOCO AD dataset is distributed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0).

Please review the dataset license before redistribution or commercial use.

## 15. Author

**SEELAM ANIL REDDY**

B.Tech – Computer Science and Engineering

Areas of Interest:
- Data Science
- Machine Learning
- Deep Learning
- Computer Vision
- Artificial Intelligence
- Industrial Anomaly Detection

GitHub: https://github.com/anilreddy-043

LinkedIn: https://www.linkedin.com/in/anil-reddy-seelam/

---

⭐ If you find this project useful, consider giving the repository a star!
