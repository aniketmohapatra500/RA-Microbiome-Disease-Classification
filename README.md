# Rheumatoid Arthritis Classification Using Microbiome Data

## Project Overview

This project explores the use of machine-learning approaches for the classification of Rheumatoid Arthritis (RA) using microbiome data.

The objective is to investigate whether microbial abundance profiles can help distinguish between individuals with Rheumatoid Arthritis (Case) and healthy individuals (Control).

The project involves data preprocessing, exploratory analysis, implementation of multiple machine-learning algorithms, model evaluation, and comparison of classification performance.

## Dataset Overview

The dataset used in this project contains:

- **Total samples:** 52
- **Case samples:** 26
- **Control samples:** 26
- **Microbial features:** 126

The dataset contains microbial abundance information and corresponding condition labels.

## Methodology

The following steps were performed:

1. **Data Loading:** Imported the dataset using Pandas.
2. **Data Preprocessing:** Examined dataset dimensions, missing values, duplicate entries, and sample information.
3. **Feature and Target Selection:** Used microbial abundance features as input variables and disease condition (Case/Control) as the target variable.
4. **Train-Test Split:** Divided the dataset into training and testing sets using an 80:20 stratified split.
5. **Model Development:** Implemented multiple machine-learning algorithms.
6. **Model Evaluation:** Compared model performance using classification metrics and visualisations.
7. **Feature Importance:** Examined the importance of microbial features using the Random Forest model.
8. **Hyperparameter Optimisation:** Applied RandomizedSearchCV to optimise the Random Forest classifier.

## Machine-Learning Models

The following algorithms were implemented:

- Logistic Regression
- Random Forest Classifier
- Support Vector Machine (SVM)
- Ensemble Stacking Classifier
- XGBoost Classifier

Random Forest hyperparameter optimisation was also performed using RandomizedSearchCV.

## Model Performance

The following table presents the classification accuracy obtained on the held-out test dataset.

| Model | Accuracy |
|---|---:|
| Logistic Regression | 72.73% |
| Ensemble Stacking | 81.82% |
| Random Forest | 90.91% |
| XGBoost | 72.73% |
| Support Vector Machine | 45.45% |
| Tuned Random Forest | 81.82% |

The baseline Random Forest classifier achieved the highest test accuracy of 90.91%.

The notebook also evaluates precision, recall, F1-score, confusion matrices, and feature importance.


### Model Performance Visualisations

**1. Classification Model Performance Comparison**

![Model Performance Comparison](model_performance_comparison.png)

**2. Baseline Random Forest Confusion Matrix**

![Random Forest Confusion Matrix](random_forest_confusion_matrix.png)

**3. Top 15 Microbial Features**

![Top 15 Microbial Features](top_15_microbial_features.png)

**4. Comparison of Classification Performance Metrics**

![Performance Metrics Comparison](performance_metrics_comparison.png)

**5. Detailed Model Performance Table**

![Model Performance Table](model_performance_table.png)


## Tools and Technologies

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

## Repository Contents

- `RA_disease_classification.ipynb` – Jupyter Notebook containing the data preprocessing, machine-learning implementation, model evaluation, and visualisations.

## Limitations

- The dataset contains only 52 samples, with 126 microbial features.
- Model evaluation is based on a small held-out test set of 11 samples.
- The reported performance should be considered exploratory and requires further validation using larger and independent datasets.
- The results do not establish clinical diagnostic performance or causality between microbial abundance and Rheumatoid Arthritis.

## Future Scope

- Validation using larger and independent microbiome datasets.
- Further investigation of microbial features associated with Rheumatoid Arthritis.
- Exploration of additional machine-learning and feature-selection approaches.
- Further evaluation of model generalisability.

## Data Source and Processing

The microbiome dataset used in this project was obtained from the NCBI BioProject database.

The sample metadata was processed using the BV-BRC (Bacterial and Viral Bioinformatics Resource Center) platform to obtain microbial abundance information.

The samples were categorised into two groups:

- **Case:** Individuals with Rheumatoid Arthritis (RA)
- **Control:** Healthy individuals

The resulting microbial abundance dataset was used for subsequent preprocessing, exploratory analysis, and machine-learning-based classification.

## Disclaimer

This project was conducted as an academic machine-learning mini-project. The findings are exploratory and are not intended for clinical diagnosis or medical decision-making.
