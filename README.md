# Breast Cancer Detection: Model Ensemble

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C6A8D?style=for-the-badge)

A professional Machine Learning project predicting breast cancer diagnoses (Malignant or Benign) based on the physical dimensions and characteristics of tumor cell nuclei, utilizing powerful model ensembling techniques.

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Dataset Details](#dataset-details)
- [Methodology](#methodology)
  - [Data Preprocessing](#data-preprocessing)
  - [Modeling & Classification](#modeling--classification)
  - [Evaluation Metrics](#evaluation-metrics)
- [Setup & Installation](#setup--installation)

## 📌 Project Overview
This project focuses on providing robust predictive models for breast cancer diagnoses. By analyzing detailed cellular patterns and dimensions, this project not only trains reliable base models but leverages **Ensemble Modeling** approaches (including Stacking) to provide a more accurate and robust cancer classification system.

## 📊 Dataset Details
The dataset contains features derived from a digitized image of a fine needle aspirate (FNA) of a breast mass, including:
*   **Target Variable**: `diagnosis` (M = malignant, B = benign).
*   **Dimensional Features**: `radius`, `perimeter`, and `area`.
*   **Textural Features**: `texture` (Standard deviation of gray-scale values) and `smoothness`.
*   **Shape & Contour Features**: `compactness`, `concavity`, `concave points`, `symmetry`, and `fractal dimension`.

## 🧠 Methodology

### Data Preprocessing
- **Exploratory Data Analysis**: Deep dives into the data through statistical summaries and visual correlations.
- **Outlier Normalization**: Analyzing dataset extremes to ensure models aren't heavily biased by single extreme measurements.
- **Feature Scaling**: Implementation of standard scaling across continuous variables to prepare them appropriately for distance-based and regularized models.

### Modeling & Classification
- **Base Models Trained**: Systematic implementation and validation of powerful independent classifiers:
    - `LogisticRegression`
    - `DecisionTreeClassifier`
    - `RandomForestClassifier`
    - `SVC` (Support Vector Machine)
    - `GradientBoostingClassifier`
    - `GaussianNB` (Naive Bayes)
- **Hyperparameter Tuning**: Parameters across multiple models were systematically searched and validated using `GridSearchCV` to locate optimal predictive setups.
- **Ensemble (Stacking) Classifier**: Combining the predictive strengths of the optimized base algorithms into a `StackingClassifier` meta-model to minimize individual bias and enhance the overall recall and precision.

### Evaluation Metrics
- **Performance Analysis**: Accuracy, Precision, Recall, and F1-Score metrics are evaluated thoroughly.
- **Focus on Recall**: In medical diagnoses contexts, classifying a malignant cell properly (minimizing False Negatives) is extremely critical, meaning metrics such as Recall are analyzed and prioritized effectively.

## ⚙️ Setup & Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/amyas-lab/Breast-cancer-detection-Model-Ensemble.git
   cd Breast-cancer-detection-Model-Ensemble
   ```

2. **Install all dependencies:**
   Make sure you have an active Python environment, then install the required packages.
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Notebook:**
   Load the Jupyter server to dive deep into the comprehensive analysis, EDA, and ensembling strategies.
   ```bash
   jupyter notebook breast_cancer_detection.ipynb
   ```
