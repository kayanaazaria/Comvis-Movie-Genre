# Multi-Label Movie Genre Classification from Movie Poster Using Deep Convolutional Neural Networks

Final Project for Digital Image Processing and Computer Vision Course 2026

Multi-label image classification project comparing several deep learning models (DenseNet-169, ResNet-50, MobileNetV3Large) for automatic movie genre prediction from poster images.

## Files

- **`comvis.py`** – Main Python script. Run this directly to train all models and generate evaluation metrics.
- **`comvis.ipynb`** – Original Jupyter notebook in Google Colab. Kept for reference; use `comvis.py` for execution.
- **`comvis_dataset.zip`** – Dataset archive containing the Excel genre labels and train/test image folders. The script auto-extracts this.

## Quick Start

```bash
python comvis.py
```

The script will:
1. Extract the dataset from `comvis_dataset.zip`
2. Train DenseNet-169, ResNet-50, and MobileNetV3Large models
3. Evaluate on the test set and generate performance reports
4. Export results to `model_evaluation_summary.xlsx`

## Dependencies

- tensorflow
- scikit-learn
- opencv-python
- pandas
- seaborn
- matplotlib
- openpyxl

Install with: `pip install tensorflow scikit-learn opencv-python pandas seaborn matplotlib openpyxl`
