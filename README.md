# Final Project: Vietnamese Handwriting Recognition

This repository contains a final project for a Pattern Recognition course. The project explores handwriting recognition from isolated character classification to Vietnamese handwritten text-line recognition.

This is a student project developed for learning and experimentation. The implementation focuses on building an end-to-end experimental pipeline rather than a fully optimized production system. Due to limited computational resources and dataset size, the models and hyperparameters have not been exhaustively optimized.

## Overview

The project contains two main parts:

1. Isolated character recognition on the EMNIST Balanced dataset using:
   - GSC + Linear SVM
   - Convolutional Neural Network (CNN)

2. Vietnamese handwritten text-line recognition using:
   - Convolutional Recurrent Neural Network (CRNN)
   - Bidirectional LSTM
   - Connectionist Temporal Classification (CTC) loss

## Dataset

### EMNIST Balanced

The isolated character recognition experiments use the EMNIST Balanced dataset:

- 131,600 grayscale images
- Image size: 28 × 28
- 47 classes
- Train/validation/test split: 70% / 15% / 15%

### Vietnamese Handwritten Text-Line Dataset

The sequence recognition experiment uses a Vietnamese handwritten address-line dataset:

- 1,838 text-line images
- Around 140 Vietnamese Unicode characters
- Labels stored in `labels.json`

The Vietnamese handwritten dataset is not included in this repository. To run the CRNN-CTC part, place the dataset under:

```text
data/
└── vn_handwritten_images/
    ├── data/
    └── labels.json
```

## Methods

### GSC + SVM

The traditional baseline extracts GSC features:

- Gradient features
- Structural features
- Concavity features

The final feature vector has 512 dimensions and is classified using a Linear SVM.

### CNN

The CNN model learns visual features directly from EMNIST images. The architecture uses convolutional layers, ReLU activation, max pooling, fully connected layers, dropout, and softmax classification.

### CRNN + CTC

The CRNN-CTC model recognizes Vietnamese handwritten text lines without manual character segmentation. The architecture includes:

- CNN backbone for spatial feature extraction
- BiLSTM layers for sequence modeling
- CTC loss for alignment-free training

## Results

### Isolated Character Recognition

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| GSC + SVM | 85.13% | 0.85 | 0.85 | 0.85 |
| CNN | 86.16% | 0.86 | 0.86 | 0.86 |

### Vietnamese Text-Line Recognition

| Metric | Result |
|---|---:|
| CER | 4.63% |
| WER | 16.13% |

## Limitations

This project is mainly an academic final project and an exploratory implementation. Some limitations remain:

- The Vietnamese handwritten text-line dataset is relatively small.
- The model training was constrained by limited computational resources.
- Hyperparameter tuning was not exhaustive.
- The CRNN-CTC model has not yet been combined with a Vietnamese language model for post-correction.
- The current implementation is intended for experimentation, not production deployment.

## Repository Structure

```text
final-project-vietnamese-handwriting-recognition/
├── notebooks/
│   └── vietnamese_handwriting_recognition.ipynb
├── data/
│   └── README.md
├── reports/
│   ├── Nhom4_BaoCaoCuoiKy_Report_NDM.pdf
│   └── Nhom4_BaoCaoCuoiKy_Slide_NDM.pdf
├── assets/
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/nhvunguyen02/final-project-vietnamese-handwriting-recognition.git
cd final-project-vietnamese-handwriting-recognition
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook notebooks/vietnamese_handwriting_recognition.ipynb
```

Or upload the notebook to Google Colab and run it there.

## Reports

The final report and presentation slides are available in the `reports/` directory.

## Authors

- Nguyen Hoang Vu Nguyen
- Vo Le The Bao
- Nguyen Ngoc Duc