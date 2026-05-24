# Dataset

This project uses two datasets:

## 1. EMNIST Balanced

The isolated character recognition experiments use the EMNIST Balanced dataset. The dataset is loaded directly in the notebook using `fetch_openml`.

## 2. Vietnamese Handwritten Text-Line Dataset

The CRNN-CTC model uses a Vietnamese handwritten address-line dataset.

Expected structure:

```text
data/
└── vn_handwritten_images/
    ├── data/
    │   ├── image_1.png
    │   ├── image_2.png
    │   └── ...
    └── labels.json
```

The dataset is not included in this repository due to file size and distribution constraints.