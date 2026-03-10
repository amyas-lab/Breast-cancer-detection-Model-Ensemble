# Breast Cancer Detection: Model Ensemble

## Project Overview
This project focuses on predicting breast cancer diagnoses (Malignant or Benign) based on physical dimensions and characteristics of tumor cell nuclei. The repository contains a comprehensive Jupyter Notebook detailing the data preprocessing, exploratory data analysis, and the implementation of various machine learning models.

## Dataset Description
The dataset contains features derived from a digitized image of a fine needle aspirate (FNA) of a breast mass, including:
- **diagnosis:** The label for the tissue (M = malignant, B = benign)
- **radius:** Distances from the center to points on the perimeter
- **texture:** Standard deviation of gray-scale values
- **perimeter & area**
- **smoothness, compactness, concavity, symmetry, and fractal dimension**

## Machine Learning Models Investigated
The notebook explores and evaluates several algorithms:
- **Support Vector Machine (SVM)**
- **Logistic Regression**
- **Decision Tree Classifier**
- **Random Forest Classifier**
- **Gradient Boosting Classifier**
- **Gaussian Naive Bayes**
- **Stacking Classifier** (An ensemble model combining multiple base learners)

Hyperparameter tuning (e.g., using GridSearchCV) is actively utilized to enhance model performance.

## Prerequisites
To run the project, ensure you have Python installed along with the required libraries. 

## Getting Started
1. Clone the repository:
   ```bash
   git clone <repository_url>
   ```
2. Install the necessary dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the Jupyter notebook to view the pipeline:
   ```bash
   jupyter notebook ML4DS_240166_Assignment4_notebook-2.ipynb
   ```
   
## Results
The project provides insights into different model performances through accuracy, precision, recall, and F1-score evaluation metrics, emphasizing model ensembling strategies for robust predictions.
