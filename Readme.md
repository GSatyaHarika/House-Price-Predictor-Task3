# 🏡 House Price Prediction | Model Validation & Hyperparameter Tuning

### Artificial Intelligence & Machine Learning Internship | Task 3

A Machine Learning project focused on improving house price prediction through **model validation, overfitting analysis, cross-validation, and hyperparameter optimization**.

This project explores multiple regression models and applies GridSearchCV to optimize a Decision Tree Regressor, ultimately improving its ability to generalize to unseen data.

---

## 🚀 Project Highlights

- Implemented and evaluated Linear Regression, Ridge Regression, and Decision Tree Regression.
- Identified severe overfitting in the original Decision Tree model.
- Applied 5-Fold Cross-Validation for model reliability assessment.
- Used GridSearchCV to optimize Decision Tree hyperparameters.
- Compared training and testing performance using RMSE and R².
- Saved and verified the optimized model using Joblib.

## 🎯 Project Objectives

1. Identify overfitting and underfitting in regression models.
2. Compare training and testing performance.
3. Implement 5-Fold Cross-Validation.
4. Optimize model parameters using GridSearchCV.
5. Evaluate the optimized model using RMSE and R².
6. Select the final model based on generalization performance.

## 📊 Dataset

**California Housing Dataset**

Loaded using Scikit-learn's `fetch_california_housing()` function.

| Dataset Property | Details |
|---|---|
| Total Records | 20,640 |
| Input Features | 8 |
| Target Variable | MedHouseVal |
| Training Samples | 16,512 |
| Testing Samples | 4,128 |
| Missing Values | None |

The target variable represents median house values in units of $100,000.

## 🧠 Machine Learning Models

Three regression approaches were evaluated:

- Linear Regression
- Ridge Regression
- Decision Tree Regressor

The original Decision Tree demonstrated severe overfitting, motivating the use of hyperparameter tuning.

## ⚙️ Model Optimization

GridSearchCV was applied to the Decision Tree Regressor.

**Parameters optimized:**
- `max_depth`: [5, 10, 15, 20, None]
- `min_samples_split`: [2, 5, 10, 20]

**Best Parameters:**
- `max_depth = 10`
- `min_samples_split = 20`

**Best GridSearchCV RMSE:** 0.6409

The search evaluated 20 parameter combinations using 5-fold cross-validation.

## 🏆 Final Model Performance

| Model | Training RMSE | Testing RMSE | Training R² | Testing R² |
|---|---:|---:|---:|---:|
| Linear Regression | 0.7197 | 0.7456 | 0.6126 | 0.5758 |
| Ridge Regression | 0.7197 | 0.7456 | 0.6126 | 0.5758 |
| Original Decision Tree | 0.0000 | 0.7030 | 1.0000 | 0.6228 |
| **Optimized Decision Tree** | **0.4929** | **0.6349** | **0.8183** | **0.6924** |

### Key Achievement

The optimized Decision Tree achieved:

- Approximately **9.68% lower test RMSE** compared with the original Decision Tree.
- Improved test R² from **0.6228 to 0.6924**.
- A substantially smaller training-testing performance gap.

The optimized Decision Tree was selected as the final model because it achieved the strongest testing performance among the evaluated models.

## 📈 Project Visualizations

The project includes five visualizations to communicate model performance and optimization results.

### 1. Overfitting Analysis
![Overfitting Analysis](plots/overfitting_analysis.png)

### 2. Cross-Validation Results
![Cross Validation Results](plots/cross_validation_results.png)

### 3. Hyperparameter Comparison
![Hyperparameter Comparison](plots/hyperparameter_comparison.png)

### 4. Final Model Comparison
![Final Model Comparison](plots/final_model_comparison.png)

### 5. Actual vs Predicted Values
![Actual vs Predicted](plots/actual_vs_predicted.png)

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## 📁 Project Structure

```text
House_Price_Predictor_Task3/
│
├── AI_ML_Task3_Model_Validation_Tuning.ipynb
│
├── model/
│   └── best_house_price_model.joblib
│
├── plots/
│   ├── overfitting_analysis.png
│   ├── cross_validation_results.png
│   ├── hyperparameter_comparison.png
│   ├── final_model_comparison.png
│   └── actual_vs_predicted.png
│
├── reports/
│   ├── Task 3 Technical Report - House Price Prediction .pdf
│  
└── README.md
```

## 💻 Installation & Execution

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd House_Price_Predictor_Task3
```

**3. Install dependencies**

```bash
pip install numpy pandas matplotlib seaborn scikit-learn joblib jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open `AI_ML_Task3_Model_Validation_Tuning.ipynb` and execute the notebook cells.

The California Housing dataset is downloaded through Scikit-learn when first accessed, so an internet connection may be required.

## 📦 Loading the Saved Model

The optimized model is stored using Joblib.

```python
import joblib

model = joblib.load("model/best_house_price_model.joblib")

print(model)
```

## 💡 Key Learning Outcomes

- Understanding the difference between overfitting and generalization.
- Evaluating models using training and testing metrics.
- Applying cross-validation to assess model stability.
- Optimizing machine learning models using GridSearchCV.
- Selecting models based on measurable performance.

---

⭐ If you find this project interesting, feel free to explore the notebook and visualizations.