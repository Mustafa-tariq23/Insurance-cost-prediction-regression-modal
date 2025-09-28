# Medical Insurance Cost Prediction 🏥💰

A machine learning project that predicts medical insurance charges based on personal attributes using regression models.

## 📋 Project Overview

This project aims to predict medical insurance costs using personal features such as age, BMI, smoking status, number of children, and region. We implement and compare different regression models, starting with Linear Regression as a baseline and advancing to Random Forest Regressor for improved performance.

## 🎯 Objective

Predict medical insurance charges from personal details to help:
- Insurance companies assess risk and pricing
- Individuals estimate their potential insurance costs
- Healthcare analysts understand cost factors

## 📊 Dataset

The project uses the **Medical Cost Personal Dataset** with the following features:

### Input Features
| Feature | Type | Description | Possible Values |
|---------|------|-------------|-----------------|
| `age` | Numerical | Age of the insured person | 18-64 years |
| `sex` | Categorical | Gender | male, female |
| `bmi` | Numerical | Body Mass Index | 15.96-53.13 |
| `children` | Numerical | Number of dependents | 0-5 |
| `smoker` | Categorical | Smoking status | yes, no |
| `region` | Categorical | Residential region | northeast, northwest, southeast, southwest |

### Target Variable
| Feature | Type | Description |
|---------|------|-------------|
| `charges` | Numerical | Medical insurance charges in USD |

### Example Data Point
| Age | Sex | BMI | Children | Smoker | Region | Predicted Charges |
|-----|-----|-----|----------|--------|--------|-------------------|
| 35 | Male | 28.5 | 2 | Yes | Southeast | $32,000 |

## 🛠️ Technology Stack

- **Programming Language**: Python 3.13.5
- **IDE**: Jupyter Notebook
- **Core Libraries**:
  - `pandas 2.2.3` - Data manipulation and analysis
  - `numpy 2.1.3` - Numerical computing
  - `scikit-learn 1.6.1` - Machine learning algorithms
  - `matplotlib` - Data visualization
  - `seaborn` - Statistical data visualization
  - `joblib` - Model serialization
- **Optional Libraries**:
  - `xgboost` - Advanced gradient boosting
  - `shap` - Model explainability

## 📁 Project Structure

```
insurance-cost-prediction/
├── README.md                    # Project documentation
├── insurance.csv               # Dataset
├── insurance.ipynb            # Main Jupyter notebook
├── insurance.html            # HTML version of notebook
├── medical_cost_model.joblib # Trained model (saved)
└── requirements.txt          # Dependencies (create if needed)
```

## 🚀 Getting Started

### Prerequisites

- Python 3.7+
- Jupyter Notebook or JupyterLab

### Installation

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd insurance-cost-prediction
   ```

2. **Install required packages**
   ```bash
   pip install --upgrade pandas numpy scikit-learn matplotlib seaborn joblib
   
   # Optional (for advanced models)
   pip install xgboost shap
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook insurance.ipynb
   ```

### Running the Project

1. **Open the notebook**: `insurance.ipynb`
2. **Run all cells** to execute the complete pipeline:
   - Data loading and exploration
   - Preprocessing and feature engineering
   - Model training and evaluation
   - Model saving and testing

## 🔍 Methodology

### 1. Exploratory Data Analysis (EDA)
- Distribution analysis of medical charges
- Correlation analysis between features
- Visualization of key relationships (e.g., smoking vs charges)

### 2. Data Preprocessing
- **Numerical features**: Median imputation + Standard scaling
- **Categorical features**: Most frequent imputation + One-hot encoding
- Train-test split (80/20)

### 3. Model Development

#### Baseline Model: Linear Regression
- Simple linear relationship assumption
- Fast training and interpretable results
- Serves as performance benchmark

#### Advanced Model: Random Forest Regressor
- Ensemble method with 200 estimators
- Handles non-linear relationships
- Better performance on complex data patterns

### 4. Model Evaluation
- **Metrics**: Mean Absolute Error (MAE), Root Mean Square Error (RMSE), R²
- **Validation**: 5-fold cross-validation
- **Analysis**: Residual plots for model diagnostics

## 📈 Results

The project demonstrates improved performance with the Random Forest model compared to Linear Regression baseline. Detailed results are available in the Jupyter notebook.

### Key Insights
- Smoking status is the strongest predictor of insurance charges
- Age and BMI also significantly impact costs
- Regional differences exist in insurance pricing

## 💾 Model Deployment

The trained Random Forest model is saved as `medical_cost_model.joblib` and can be loaded for making predictions on new data:

```python
import joblib
import pandas as pd

# Load the model
model = joblib.load("medical_cost_model.joblib")

# Make predictions on new data
new_data = pd.DataFrame({
    "age": [25],
    "sex": ["female"],
    "bmi": [28.0],
    "children": [0],
    "smoker": ["no"],
    "region": ["southeast"]
})

prediction = model.predict(new_data)
print(f"Predicted medical cost: ${prediction[0]:,.2f}")
```

## 👥 Contributors

- **Mustafa Tariq** - [LinkedIn](https://www.linkedin.com/in/mustafa-tariq-b11834249)
- **Dr. Rao Muhammad Adeel Nawab** - [LinkedIn](https://www.linkedin.com/in/rao-muhammad-adeel-nawab)

## 📞 Contact

- **Email**: mustafacui119@gmail.com, info@ilmoirfan.ai
- **Website**: [ilmoirfan.ai](https://ilmoirfan.ai) | [ilmoirfan.com](https://ilmoirfan.com)

## 📝 License

This project is available for educational and research purposes.

## 🔗 Data Source

Dataset: Medical Cost Personal Dataset (Kaggle)

---

**Date of Completion**: September 25, 2025  
**Operating System**: macOS  
**Development Environment**: Jupyter Notebook