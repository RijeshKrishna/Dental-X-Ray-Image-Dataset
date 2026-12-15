# Dental X-Ray Image Dataset

A binary-classification dataset containing dental X-ray images categorized into **Normal** and **Abnormal** classes.

## Dataset Overview

The dataset contains 800 images distributed equally across two categories.

| Category | Number of Images |
|---|---:|
| Normal | 400 |
| Abnormal | 400 |
| **Total** | **800** |

## Repository Structure

```text
Dental-Xray-Dataset/
│
├── Normal.zip
├── Abnormal.zip
└── README.md
```

## Dataset Classes

### 1. Normal
Contains 400 dental X-ray images categorized as normal.

### 2. Abnormal
Contains 400 dental X-ray images categorized as abnormal.

## Dataset Format

- File format: ZIP archives
- Image count: 800
- Number of classes: 2
- Class distribution: Balanced (400 images per class)

Extract the ZIP files into separate folders before using the dataset.

## Intended Use

This dataset is intended for educational and research purposes, including:

- Dental X-ray image classification
- Normal vs. abnormal image classification
- Deep learning model development
- Computer vision experiments
- Model training and evaluation

## Suggested Directory Structure After Extraction

```text
dataset/
│
├── Normal/
│   ├── image_001.jpg
│   ├── image_002.jpg
│   └── ...
│
└── Abnormal/
    ├── image_001.jpg
    ├── image_002.jpg
    └── ...
```

## Important Notes

- The dataset contains two classes with equal image counts.
- The labels represent the provided dataset categories and should not be interpreted as clinical diagnoses.
- Verify that images are de-identified and that you have permission to share them before redistribution.
- This repository is private. Access is restricted to authorized collaborators.

## License and Usage

No redistribution or commercial-use permission is implied by this repository. Use and sharing are subject to the original dataset's license and applicable permissions.

---

**Project:** Dental X-Ray AI  
**Dataset Version:** 1.0  
**Total Images:** 800  
**Classes:** Normal and Abnormal
