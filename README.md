# Brain Tumor MRI Classification Using Machine Learning

This project implements a classical machine learning pipeline for classifying brain MRI images into four categories:

- Glioma tumor
- Meningioma tumor
- Pituitary tumor
- No tumor

The project explores whether handcrafted intensity and texture features can provide sufficient information for multi-class brain MRI classification using a Support Vector Machine (SVM).

## Project Overview

The workflow includes:

1. Dataset exploration
2. Image preprocessing
3. Intensity-based feature extraction
4. GLCM texture feature extraction
5. SVM classification
6. Hyperparameter tuning using GridSearchCV
7. Performance evaluation and error analysis

## Dataset

The dataset contains separate Training and Testing folders with four diagnostic classes:

- `glioma_tumor`
- `meningioma_tumor`
- `pituitary_tumor`
- `no_tumor`

The training set contains 2,870 images, while the testing set contains 394 images.

Expected directory structure:

```text
Brain_Tumor_ML_Classification/
├── brain_tumor_ml_classification.ipynb
└── dataset/
    ├── Training/
    └── Testing/
```

## Image Preprocessing

MRI images have different original dimensions. Each image is therefore resized while preserving its aspect ratio and padded to obtain a fixed 256 × 256 image.

Images are then converted to grayscale for feature extraction.

A binary mask is used to exclude the artificially added padding from the extracted features.

## Feature Extraction

Six handcrafted features are extracted from each MRI image.

### Intensity Features

- Mean intensity
- Standard deviation of intensity

### GLCM Texture Features

- Contrast
- Energy
- Homogeneity
- Correlation

GLCM features are calculated using four directions (0°, 45°, 90°, and 135°) and averaged to reduce directional dependence.

## Machine Learning Model

A Support Vector Machine (SVM) is used for classification.

The model is implemented using a Scikit-learn Pipeline containing:

- `StandardScaler`
- `SVC`

Standardization is performed within the pipeline to prevent data leakage between model training and evaluation.

## Hyperparameter Tuning

SVM hyperparameters `C` and `gamma` are optimized using GridSearchCV with 5-fold cross-validation on the training dataset.

Macro F1-score is used as the optimization metric so that all four classes receive equal importance despite differences in class size.

The best parameters were:

- C = 100
- gamma = 0.1

Best cross-validation Macro F1:

- 0.6644

## Results

| Model | Test Accuracy | Macro F1 |
|---|---:|---:|
| Baseline SVM | 39.85% | 0.3904 |
| Tuned SVM | 52.54% | 0.4844 |

Hyperparameter tuning substantially improved overall classification performance.

However, performance varied considerably between classes. In particular, the tuned model achieved only 16% recall for glioma images, indicating that the current handcrafted feature representation does not adequately distinguish this class.

## Limitations

- Only six global handcrafted features are used.
- The training dataset is imbalanced across classes.
- Classification performance varies substantially between tumor classes.
- Glioma recall remains particularly low.
- The dataset contains image-level diagnostic labels rather than tumor segmentation masks.
- The model is not intended or validated for clinical diagnosis.

## Conclusion

This project demonstrates a complete classical machine learning workflow for brain MRI classification, from image preprocessing and handcrafted feature extraction to SVM optimization and quantitative evaluation.

Although hyperparameter tuning improved test accuracy from approximately 39.85% to 52.54%, the results also demonstrate the limitations of using a small set of global handcrafted features for complex MRI classification.

Future work could investigate richer feature representations and deep learning approaches for learning more informative spatial and anatomical features directly from MRI images.

## Technologies

- Python
- OpenCV
- NumPy
- Matplotlib
- Scikit-image
- Scikit-learn
- Jupyter Notebook

## Disclaimer

This project is intended for educational and research purposes only and should not be used for medical diagnosis or clinical decision-making.
