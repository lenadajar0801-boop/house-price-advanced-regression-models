# House Price Prediction using Advanced Regression Models

## Project Overview

This project focuses on improving house price prediction performance using advanced machine learning models such as Random Forest and Gradient Boosting.

Building on a baseline Linear Regression model, this project explores how ensemble methods better capture complex and non-linear relationships in real estate data.

The dataset is sourced from Kaggle’s House Prices competition and includes a mix of numerical and categorical features describing residential homes.

---

## Objective

To improve prediction accuracy of house prices by applying advanced regression models and comparing their performance against a baseline Linear Regression model.

---

## Dataset

Source: https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques  

Dataset Used:
- train.csv  

Dataset characteristics:

- Contains 1460 records  
- Includes numerical and categorical variables  
- Total columns: 81 (before preprocessing)  

- Target variable: SalePrice  

---

## Tools & Technologies

- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  
- Jupyter Notebook  

---

## Data Preprocessing

### Steps Performed

- Checked dataset structure using `shape`, `info()`, and `describe()`  
- Identified missing values  
- Dropped columns with excessive missing data:
  - PoolQC  
  - MiscFeature  
  - Alley  
  - Fence  
- Filled missing values:
  - Numerical → median  
  - Categorical → mode  
- Converted categorical variables using one-hot encoding (`get_dummies`)  
- Reduced multicollinearity using `drop_first=True`  
- Defined features (X) and target (y)  

### Explanation

Data preprocessing ensures the dataset is clean and suitable for machine learning. Handling missing values and encoding categorical variables improves model performance and stability.

---

## Model

### Models Used

- Linear Regression (Baseline)  
- Random Forest Regressor  
- Gradient Boosting Regressor  

### Steps Performed

- Split dataset into training (80%) and testing (20%) sets  
- Trained each model using training data  
- Generated predictions on test data  
- Evaluated models using MAE and R² score  

---

## Results

| Model | MAE | R² Score |
|------|------|--------|
| Linear Regression | ~20,434 | ~0.64 |
| Random Forest | ~17,453 | ~0.89 |
| Gradient Boosting | ~17,418 | ~0.897 |

---

## Visualization

### Actual vs Predicted (Gradient Boosting)

- Scatter plot comparing actual vs predicted house prices  
- A diagonal line represents perfect predictions  
- Most points align closely with the diagonal line  

### Interpretation of Visualization

- Points near the line → accurate predictions  
- Slight deviations indicate prediction errors  
- Outliers are still present but handled better by Gradient Boosting  

---

## Interpretation

Advanced models significantly improved performance compared to Linear Regression.

Gradient Boosting achieved the best result with an R² score of approximately 0.897, explaining about 89.7% of the variance in house prices.

The Mean Absolute Error decreased to around 17K, indicating more precise predictions.

---

## Insights

- Ensemble models perform better on complex datasets  
- Gradient Boosting slightly outperforms Random Forest  
- Models capture non-linear relationships effectively  
- Outliers are not removed but are better handled  
- Linear Regression is limited in handling complex patterns  

---

## Limitations

- The dataset does not include all real-world factors affecting house prices  
- Some important variables may be missing  
- Outliers still affect predictions  
- No hyperparameter tuning was applied  

---

## Future Improvements

- Apply hyperparameter tuning (GridSearchCV)  
- Use XGBoost for improved performance  
- Perform advanced feature engineering  
- Handle outliers more effectively  
- Apply cross-validation for better model validation  

---

## Conclusion

This project demonstrates how advanced regression models significantly improve prediction accuracy over traditional Linear Regression.

Gradient Boosting achieved the best performance, making it the most effective model for this dataset.

The project highlights the importance of model selection in solving real-world regression problems.

---

## Author

Allen Adajar  
Cost Accountant | Data Analyst | Aspiring Data Scientist  

GitHub: https://github.com/lenadajar0801-boop
