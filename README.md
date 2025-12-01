## 🏆 Comfort Score Prediction for Menstrual Cups

## Project Overview

This project utilizes a **Machine Learning Regression Algorithm** to predict the **Comfort Score** of a menstrual cup based on its design specifications and user-specific attributes.

The goal is to identify key design and user factors that correlate with a higher comfort rating, providing valuable insights for manufacturers and consumers.

## Data and Preprocessing

The model was trained on the **'Cup Designs.csv'** dataset.

### Key Features Used:

* **Design Attributes:** `rim_diameter_mm`, `cup_length_mm`, `stem_length_mm`, `cup_volume_ml`, `firmness_score`, `material`, `surface_finish`, `vent_holes`, `stem_type`
* **User/Experience Attributes:** `age_group`, `birth_type`, `flow_level`, `pelvic_tone`, `activity_level`, `experience_months`, `insertion_ease`, `removal_ease`, `leakage_frequency`

### Preprocessing Steps:

1.  **Missing Value Handling:** Missing values, particularly in `stem_type` and `birth_type`, were addressed (e.g., imputation or removal).
2.  **Scaling (Numeric Features):** Numerical features were scaled using **MinMaxScaler**.
3.  **Encoding (Categorical Features):** Categorical features were converted into a numerical format using **OneHotEncoder**.
4.  A **ColumnTransformer** was used to apply these different steps to the appropriate feature types within a unified preprocessing pipeline.

***

## Model Evaluation and Improvement

Several regression models were tested in a pipeline structure to determine the best predictor for the Comfort Score. The primary metric for comparison was the **R-squared ($R^2$) score**, which measures the proportion of the variance in the dependent variable that is predictable from the independent variables.

### Model Performance Comparison

The chart below illustrates the progressive improvement in the model's predictive power (R-squared score) as different machine learning algorithms and hyperparameter tuning methods were applied.

| Model | R-squared ($R^2$) Score on Test Data |
| :--- | :--- |
| **1. Linear Regression** | 0.703 |
| **2. K-Nearest Neighbors (KNN)** | 0.802 |
| **3. Initial XGBoost Regressor** | 0.875 |
| **4. Tuned XGBoost Regressor (Best Model)** | **0.893** |


<img width="860" height="616" alt="Code_Generated_Image" src="https://github.com/user-attachments/assets/05409232-ff0e-4560-825e-2932e5274a7b" />


*The **Tuned XGBoost Regressor** was selected as the final model due to its superior R-squared score of **0.893**, indicating it explains nearly **90%** of the variability in the Comfort Score. Hyperparameter tuning was performed using **GridSearchCV**.*

***

## Key Insights Gained from Training

Analyzing the features of the trained models provides specific insights into what factors most significantly influence a higher predicted Comfort Score.

### Top Predictors for High Comfort Score

Based on the model's coefficients (from the Linear Regression model, which offers clear feature-to-score influence), the following factors are the **strongest positive predictors** of the Comfort Score:

1.  **Ease of Removal (`removal_ease`):** This has the highest positive correlation with comfort.
2.  **Ease of Insertion (`insertion_ease`):** The second-highest positive correlation, suggesting the process of use is crucial.
3.  **Material (`Medical-grade Silicone`):** Cups made from Medical-grade Silicone are associated with higher comfort scores compared to other materials like TPE.
4.  **Vent Holes (`vent_holes_Yes`):** The presence of vent holes is a positive indicator for comfort.
5.  **Rim Diameter (`rim_diameter_mm`):** A slight positive correlation, though less influential than the ease factors.

The final model, **Tuned XGBoost**, used **SHAP (SHapley Additive exPlanations)** values to confirm these and other feature importance insights, offering a more robust understanding of complex feature interactions.
