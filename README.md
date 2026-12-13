# 🏠 House Price Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting residential house prices using supervised machine learning regression techniques. It uses property-related features such as living area, construction quality, location, garage facilities, and other housing characteristics to estimate the sale price of a house.

The main objective is to compare different regression algorithms, identify the best-performing model, and understand the important factors influencing house prices.

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA) on the housing dataset.
- Identify and handle missing values and outliers.
- Apply categorical encoding and numerical transformations.
- Create meaningful features to improve model performance.
- Train and compare multiple regression models.
- Perform hyperparameter tuning.
- Identify important features affecting house prices.

## 📂 Dataset Description

**Dataset:** Ames Housing Dataset (`train.csv`)

- Original records: 1,460
- Original columns: 81
- Target variable: `SalePrice`
- Problem type: Supervised Machine Learning – Regression

The dataset contains information about house size, quality, location, construction, basement, garage, and other property characteristics.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost

## 🔍 Project Workflow

### 1. Data Cleaning
- Checked missing values.
- Identified unusual observations and outliers.
- Removed two identified outlier records.
- Prepared the dataset for model training.

### 2. Exploratory Data Analysis
- Analyzed numerical and categorical features.
- Used histograms and box plots to understand distributions.
- Examined relationships between features and sale prices.
- Studied skewness using statistical methods and visualizations.

### 3. Feature Engineering

Created the following additional features:

| Feature | Description |
|---|---|
| `TotalSF` | Total basement, first-floor, and second-floor area |
| `HouseAge` | Age of the house at the time of sale |
| `RemodAge` | Years since the last remodeling |
| `HasGarage` | Indicates whether a garage is available |
| `HasPool` | Indicates whether a pool is available |

### 4. Data Preprocessing

- Ordinal encoding for quality-related categorical features.
- One-hot encoding for selected nominal categorical features.
- Label encoding for `Neighborhood`.
- Log transformation for selected skewed numerical features.
- StandardScaler for continuous numerical features.

### 5. Model Building

The following regression algorithms were implemented and compared:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression
4. Random Forest Regressor
5. XGBoost Regressor

### 6. Model Evaluation

Models were evaluated using:

- **RMSE:** Root Mean Squared Error
- **MAE:** Mean Absolute Error
- **R² Score:** Coefficient of Determination
- **Cross-validation:** To assess model performance across multiple folds.

### 7. Hyperparameter Tuning

RandomizedSearchCV was applied to optimize the XGBoost model.

The selected parameters were:

- `n_estimators = 700`
- `max_depth = 4`
- `learning_rate = 0.05`
- `subsample = 0.6`
- `colsample_bytree = 0.7`

## 📊 Model Comparison

According to the notebook's recorded evaluation results:

| Model | RMSE | MAE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 0.1484 | 0.0961 | 0.8694 |
| Ridge Regression | 0.1215 | 0.0842 | 0.9125 |
| Lasso Regression | 0.1219 | 0.0860 | 0.9119 |
| Random Forest | 0.1447 | 0.0962 | 0.8758 |
| XGBoost | 0.1277 | 0.0837 | 0.9033 |

**Best overall model in the recorded comparison: Ridge Regression**, based on its lowest reported RMSE and highest R² score.

**Important:** These metrics require revalidation. The notebook applies `log1p` to `SalePrice` twice, so the reported errors should not be interpreted as actual errors in Indian rupees or dollars. Correct the target transformation and rerun evaluation before using these figures as final performance results.

## ⭐ Important Features

The tuned XGBoost model identified these top three features:

1. `OverallQual` – Overall quality of the house.
2. `TotalSF` – Total usable floor area.
3. `ExterQual` – Quality of exterior materials and finishing.

These features indicate that construction quality and usable living space are important factors in house price prediction.

## 📁 Project Structure

```text
House-Price-Prediction/
│
├── final_project.ipynb
├── train.csv
├── README.md
└── requirements.txt
```

## ⚙️ Installation and Execution

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/your-repository-name.git
```

**Step 2: Navigate to the project folder**

```bash
cd House-Price-Prediction
```

**Step 3: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open `final_project.ipynb` and run the notebook cells in sequence.

Make sure `train.csv` is available in the expected project directory.

## 🚀 Future Improvements

- Correct the target transformation and validate all evaluation metrics.
- Use a preprocessing pipeline to prevent data leakage.
- Experiment with additional ensemble regression models.
- Apply more advanced hyperparameter optimization techniques.
- Include more recent housing data to improve predictions.
- Deploy the final model as a web application.

## 📝 Conclusion

This project demonstrates how machine learning regression techniques can be used to estimate residential property prices. Multiple algorithms were trained and evaluated, and Ridge Regression achieved the strongest results in the recorded model comparison. Feature-importance analysis also highlighted the role of overall house quality, total floor area, and exterior quality.

Further validation and improvements to the preprocessing workflow are necessary before deploying the model for real-world house price estimation.

## 👨‍💻 Author

**Harsh Joshi**

Machine Learning Project – House Price Prediction
