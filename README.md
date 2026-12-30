# Ames House Price Prediction

A machine learning regression project that predicts residential house prices using the Ames Housing dataset.

## Project Overview

The goal of this project is to build a house price prediction model and evaluate how preprocessing, feature engineering, and hyperparameter tuning affect model performance.

## Dataset

- Dataset: Kaggle House Prices – Advanced Regression Techniques
- Training samples: 1,460
- Original features: 79 predictors, plus ID and target
- Target variable: `SalePrice`

## Project Workflow

1. **Baseline Model:** Trained a Random Forest Regressor using numerical features and median imputation.
2. **Exploratory Data Analysis:** Investigated missing values, feature distributions, skewness, and correlations.
3. **Feature Engineering:** Created:
   - TotalBathrooms
   - TotalArea
   - HouseAge
   - YearSinceRemodel
4. **Improved Model:** Used numerical and categorical features with preprocessing and one-hot encoding.
5. **Hyperparameter Tuning:** Used RandomizedSearchCV to optimize the Random Forest Regressor.
6. **Model Evaluation:** Compared all three experiments using RMSE and R².

## Model Performance

| Model | RMSE | R² |
|---|---:|---:|
| Baseline Random Forest | 29,417.52 | 0.8872 |
| Improved Random Forest | 30,143.22 | 0.8815 |
| Tuned Random Forest | **29,298.37** | **0.8881** |

The tuned model achieved the best validation performance, reducing RMSE by approximately 0.41% compared with the baseline.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

## Project Structure

```text
Ames-House-Price-Prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_Baseline_Without_EDA.ipynb
│   ├── 02_EDA.ipynb
│   ├── 03_Feature_Engineering.ipynb
│   ├── 04_Model_Tuning.ipynb
│   └── 05_Model_Comparison.ipynb
│
├── src/
├── images/
├── models/
│   └── best_random_forest.pkl
│
└── README.md
```

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter joblib
```

3. Download the dataset from Kaggle and place the CSV files in `data/raw/`.
4. Open the notebooks in Jupyter and run them in sequence.

## Conclusion

This project demonstrates a complete regression workflow, from baseline modelling and exploratory analysis to feature engineering, hyperparameter tuning, and model evaluation.

The experiments show that adding more features does not necessarily improve model performance, while appropriate model tuning can provide measurable improvements.