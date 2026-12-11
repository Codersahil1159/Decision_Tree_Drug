# Decision Tree – Drug Prediction

## Project Overview

This project uses Machine Learning (Decision Tree Classification) to predict the most suitable drug category for a patient based on their medical attributes.

The objective is to build a classification model that learns from patient data and predicts the drug category.

## Dataset Information

The dataset used in this project is `drug medicine.csv`.

### Features

| Feature | Description |
|---|---|
| Age | Patient's age |
| Gender | Patient's gender |
| BP | Blood pressure level |
| Cholesterol | Cholesterol level |
| Na_to_K | Sodium-to-potassium ratio |
| Drug | Target variable |

## Project Workflow

1. Import required libraries.
2. Load the dataset using Pandas.
3. Understand the dataset.
4. Check missing values and duplicate records.
5. Perform Exploratory Data Analysis (EDA).
6. Analyze drug, age and gender distributions.
7. Perform categorical feature encoding.
8. Separate independent and dependent variables.
9. Split the dataset into training and testing sets.
10. Build a Decision Tree Classification model.
11. Make predictions.
12. Evaluate model performance.
13. Visualize the Decision Tree.
14. Predict the drug category for a new patient.

## Data Preprocessing

The following encoding techniques are used:

- Gender: Binary Encoding
- BP: Ordinal Encoding
- Cholesterol: Binary Encoding
- Drug: Label Encoding

## Machine Learning Algorithm

**Decision Tree Classifier**

Model Parameters:

- Criterion: Gini
- Splitter: Best
- Max Depth: 5
- Min Samples Split: 2
- Min Samples Leaf: 1

## Model Training

The dataset is divided into:

- 80% Training Data
- 20% Testing Data

The Decision Tree model is trained using the training dataset.

## Model Evaluation

The model performance is evaluated using:

- Confusion Matrix
- Accuracy Score
- Precision Score
- Recall Score
- F1 Score
- Classification Report

## New Patient Prediction

The trained model is used to predict the drug category for a new patient using their medical attributes.

The predicted numerical label is converted back into its original drug category using Label Encoder.

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Structure

Decision-Tree-Drug/
│
├── README.md
├── Decision-Tree-Drug.ipynb
└── drug medicine.csv

## Conclusion

This project demonstrates how Decision Tree Classification can be used to classify drug categories based on patient attributes.

It covers data preprocessing, exploratory data analysis, feature encoding, model building, evaluation and prediction.

## Disclaimer

This project is created for educational purposes only.
It is not intended for actual medical diagnosis or medication recommendations.

## Author

Sahil Tambe
