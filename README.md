**🩸 Menstrual Cup Comfort Score Prediction 🧠**

This project uses Machine Learning algorithms to predict the Comfort Score of a menstrual cup based on its design specifications and user attributes. The goal is to identify which physical characteristics (like size, material, and firmness) and user-specific factors are the most significant predictors of user comfort.

⚙️ Project Structure

The core of the project is contained within a single Jupyter Notebook:

Comfort Score Prediction.ipynb: The main notebook containing all data loading, preprocessing, model training, evaluation, and analysis.

Cup Designs.csv: The dataset used for training and testing the models (assumed to be in the same directory as the notebook).

🚀 Key Features

Data Analysis: Initial exploration and cleaning of the menstrual cup design dataset, including handling missing values in columns like stem_type and birth_type.

Data Preprocessing: Implementation of a ColumnTransformer pipeline for feature scaling and encoding:

Numerical Features: Scaled using MinMaxScaler() (e.g., rim_diameter_mm, cup_length_mm, firmness_score, leakage_frequency).

Categorical Features: Encoded using OneHotEncoder(handle_unknown='ignore') (e.g., material, flow_level, pelvic_tone).

Model Implementation: Training and evaluating various regression models:

Linear Regression

K-Nearest Neighbors Regressor (KNeighborsRegressor).

XGBoost Regressor (XGBRegressor).

Hyperparameter Tuning: Use of GridSearchCV to find the optimal parameters for the XGBoost model, which was noted to perform "very well on the dataset".

Feature Importance: Analysis of model coefficients and SHAP values to interpret feature influence on the predicted Comfort Score.

📊 Results and Insights

Top Predictive Features (from Linear Model/SHAP Analysis)
Based on the analysis, the following features showed a strong influence on the predicted comfort_score:

categorical__material_Medical-grade Silicone

categorical__vent_holes_Yes

numeric__rim_diameter_mm

categorical__pelvic_tone_Strong

numeric__firmness_score

Best Performing Model
The XGBoost Regressor, after hyperparameter tuning, was identified as the best-performing model.

🛠️ Installation and Setup
Prerequisites
Python (3.x recommended)

Required Libraries
You can install the necessary libraries using pip:

Bash

pip install pandas numpy seaborn matplotlib scikit-learn xgboost shap
Running the Notebook
Clone this repository (or download the files).

Ensure both Comfort Score Prediction.ipynb and Cup Designs.csv are in the same directory.

Open the Jupyter Notebook:

Bash

jupyter notebook Comfort Score Prediction.ipynb
Run all cells sequentially to reproduce the data analysis, modeling, and results.

🧪 Technologies Used

Python

Pandas & NumPy (Data manipulation).

Matplotlib & Seaborn (Visualization).

Scikit-learn (Preprocessing, Pipelines, Modeling, Hyperparameter Tuning).

XGBoost (Gradient Boosting Regression).

SHAP (Model Interpretability).
