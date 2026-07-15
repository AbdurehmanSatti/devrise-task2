# Iris Classification — ML Model Pipeline

DevRise Internship Program | Batch 1 (2026) | AI & ML Domain — Task 2

# Project Overview

This project builds a complete machine learning classification pipeline on the classic Iris dataset - 
150 flower samples across 3 species (setosa, versicolor, virginica), classified using 4 measurements: 
sepal length, sepal width, petal length, and petal width.

The pipeline covers:
- Data inspection and cleaning
- Feature exploration (distribution plots, pair grid)
- Preprocessing (feature scaling, train/test split)
- Training a Logistic Regression classifier
- Evaluation using Accuracy, Precision, Recall, F1-Score, and a Confusion Matrix
- A Decision Boundary visualization

# Dataset

- Source: The classic Iris dataset, loaded directly from Scikit-Learn (`sklearn.datasets.load_iris`)
- Size: 150 rows, 4 features, 3 balanced classes (50 samples each)

# Project Structure

devrise-task2/
 - README.md
 - requirements.txt
 - notebooks/
   - Task2_Iris_Classification.ipynb
 - visuals/
   - 01_feature_distributions.png
   - 02_pairplot.png
   - 03_correlation_heatmap.png
   - 04_confusion_matrix.png
   - 05_decision_boundary.png

# How to Run This

1. Download or clone this repo
2. Open a terminal inside the `devrise-task2` folder
3. Install the required libraries:

   pip install -r requirements.txt

4. Open the notebook:

   jupyter notebook notebooks/Task2_Iris_Classification.ipynb

5. Run all cells from top to bottom (Kernel > Restart & Run All).

# What's in the Notebook

- Loaded the Iris dataset directly through Scikit-Learn
- Checked the data for missing values and duplicates (found 1 duplicate row, kept it since it's biologically plausible for two flowers to share measurements)
- Explored the features with histograms and a pair grid — setosa turned out to be clearly separable from the other two species, especially on petal measurements
- Scaled the features and split the data 80/20 into training and test sets, fitting the scaler only on training data to avoid data leakage
- Trained a Logistic Regression classifier
- Evaluated it with accuracy, precision, recall, F1-score, and a confusion matrix
- Added a decision boundary plot using the two most useful features (petal length and petal width) to visually show how the model separates the species

# Results

- Accuracy: 100% on the test set
- Precision, Recall, and F1-Score: 1.00 across all three species
- This near-perfect result is a known characteristic of the Iris dataset — the species are highly separable, especially setosa — rather than an unusual or suspicious outcome

# Notes

This was done as Task 2 for the DevRise AI/ML internship (Batch 1, 2026).

— Abdur Rehman