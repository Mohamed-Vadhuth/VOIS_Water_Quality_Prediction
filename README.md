# Water Quality Prediction and Analysis

**VOIS AICTE Internship Major Project**  
**Domain:** Artificial Intelligence and Machine Learning  

## Project Overview

Access to safe drinking water is essential for public health. This project builds an end-to-end Machine Learning pipeline to predict whether a water sample is **potable (1)** or **non-potable (0)** based on 9 physicochemical water quality metrics.

## Dataset

- **Source:** `dataset/water_potability.csv`
- **Dimensions:** 3,276 rows × 10 columns (9 features + 1 target `Potability`)
- **Duplicates:** 0
- **Missing Values:**
  - `Sulfate`: 781 (23.84%)
  - `ph`: 491 (14.99%)
  - `Trihalomethanes`: 162 (4.95%)
- **Class Distribution:** 60.99% Non-Potable (`0`), 39.01% Potable (`1`)

## Project Structure

```text
VOIS_Water_Quality_Prediction/
├── dataset/
│   └── water_potability.csv
├── notebooks/
│   └── water_quality_prediction.ipynb
├── models/
│   ├── logistic_regression_model.pkl
│   ├── decision_tree_model.pkl
│   └── random_forest_model.pkl
├── results/
│   ├── missing_values.png
│   ├── potability_distribution.png
│   ├── feature_distributions.png
│   ├── correlation_heatmap.png
│   ├── confusion_matrices.png
│   ├── model_comparison.png
│   └── feature_importance.png
├── requirements.txt
└── README.md
```

## Methodology

1. **Data Exploration & Cleaning:** Inspected data types, summary statistics, missing values, and duplicates.
2. **Exploratory Data Analysis (EDA):** Visualized missing values, target class balance, feature distributions, and feature correlations using Matplotlib and Seaborn.
3. **Train-Test Split:** Stratified 80/20 split (`2,620` training samples, `656` testing samples, `random_state=42`).
4. **Leakage-Free Pipelines:** Built Scikit-learn `Pipeline`s using `SimpleImputer(strategy='median')` (and `StandardScaler()` for Logistic Regression) fit strictly on training data.
5. **Model Training & Evaluation:** Trained **Logistic Regression**, **Decision Tree**, and **Random Forest** classifiers and evaluated them on Accuracy, Precision, Recall, and F1-Score.
6. **Model Persistence:** Saved all three trained pipelines as `.pkl` files in `models/`.

## Results

| Model | Accuracy | Precision (Class 1) | Recall (Class 1) | F1-Score (Class 1) |
| :--- | :---: | :---: | :---: | :---: |
| **Random Forest** | **0.67** | **0.65** | 0.32 | 0.43 |
| **Logistic Regression** | 0.61 | 0.00 | 0.00 | 0.00 |
| **Decision Tree** | 0.60 | 0.48 | **0.45** | **0.47** |

- **Best Overall Accuracy:** Random Forest (`67%` accuracy on the test set).
- **Top 3 Most Important Features (Random Forest):** `ph` (`0.1293`), `Sulfate` (`0.1276`), `Hardness` (`0.1231`).

## How to Run

1. **Clone the repository** and navigate to the project folder:
   ```bash
   cd VOIS_Water_Quality_Prediction
   ```

2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate   # On Windows
   pip install -r requirements.txt
   ```

3. **Open and run the Jupyter Notebook:**
   ```bash
   jupyter notebook notebooks/water_quality_prediction.ipynb
   ```
