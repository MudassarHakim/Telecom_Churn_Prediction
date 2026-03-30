# Telecom Churn Prediction

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)

A machine learning project to predict customer churn in the telecommunications industry using advanced analytics and predictive modeling techniques.

## Problem Statement

Customer churn is a significant concern in the telecom sector, with annual churn rates of 15-25%. Acquiring new customers costs 5-10x more than retaining existing ones. This project develops ML models to:

- **Predict** which high-value customers are likely to churn
- **Identify** key factors/variables that indicate churn
- **Recommend** strategies to reduce customer churn

## Project Structure

```
Telecom_Churn_Prediction/
├── Telecom_Churn_Case_Study_Mudassar_Mrudhul.ipynb  # Main analysis notebook
├── submission.csv                                    # Model predictions
├── requirements.txt                                  # Python dependencies
├── README.md                                         # Project documentation
├── LICENSE                                           # MIT License
└── .gitignore                                        # Git ignore file
```

## Methodology

### 1. Data Understanding & Preparation
- Loaded and explored telecom customer data (70K+ training samples, 170+ features)
- Analyzed customer behavior across 3 months (June, July, August)

### 2. Handling Missing Values & Data Splitting
- Applied appropriate imputation techniques
- Stratified train-test split for imbalanced churn data

### 3. Exploratory Data Analysis (EDA)
- Analyzed usage patterns (calls, data, recharges)
- Identified correlations with churn behavior

### 4. Feature Engineering & Selection
- Created derived features from usage metrics
- Applied dimensionality reduction using PCA

### 5. Model Training & Evaluation
Models implemented:
- **Logistic Regression** (with PCA)
- **Random Forest Classifier**
- **XGBoost Classifier**

Evaluation metrics:
- Accuracy, Precision, Recall, F1-Score
- ROC-AUC Score

## Key Features Analyzed

| Category | Features |
|----------|----------|
| Revenue | ARPU (Average Revenue Per User) |
| Usage | MOU (Minutes of Usage), Data volume |
| Calls | Local, STD, ISD, Roaming |
| Recharge | Amount, Frequency, Data packs |
| Network | 2G/3G usage, Night packs |

## Installation

```bash
# Clone the repository
git clone https://github.com/MudassarHakim/Telecom_Churn_Prediction.git
cd Telecom_Churn_Prediction

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Usage

1. **Run the Jupyter Notebook:**
   ```bash
   jupyter notebook Telecom_Churn_Case_Study_Mudassar_Mrudhul.ipynb
   ```

2. **Data Files Required:**
   - `train.csv` - Training dataset
   - `test.csv` - Test dataset
   - `data_dictionary.csv` - Feature descriptions

## Results

The model successfully predicts customer churn with optimized performance on key metrics. The submission file (`submission.csv`) contains predictions in the format:
- `id`: Customer identifier
- `churn_probability`: Binary prediction (0 = No Churn, 1 = Churn)

## Customer Lifecycle Phases

1. **Good Phase**: Customer is satisfied and behaves normally
2. **Action Phase**: Customer experience deteriorates (critical intervention window)
3. **Churn Phase**: Customer has churned

## Technologies Used

- **Python 3.8+**
- **Pandas & NumPy** - Data manipulation
- **Scikit-learn** - ML algorithms & preprocessing
- **XGBoost** - Gradient boosting
- **Matplotlib & Seaborn** - Visualization
- **Missingno** - Missing data visualization

## Authors

- **Mudassar Hakim**
- **Mrudhul K**

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Telecom industry case study data
- Scikit-learn and XGBoost communities
