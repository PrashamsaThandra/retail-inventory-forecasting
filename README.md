# Retail Inventory Optimisation & Demand Forecasting

A machine learning project that predicts retail store demand (units sold) using historical inventory, weather, seasonal, and regional data. Six regression models are benchmarked and the best-performing model is selected using hyperparameter tuning.

---

## Project Overview

Retail stockouts cost businesses significant revenue. This project builds a predictive pipeline that forecasts units sold at the product-store level, enabling smarter inventory decisions and reducing stockout risk.

**Key outcome:** Identified Random Forest as the best-performing model through systematic comparison, with hyperparameter tuning via GridSearchCV to optimise final predictions.

---

## Dataset

**Source:** [Retail Store Inventory Forecasting Dataset — Kaggle](https://www.kaggle.com/datasets/anirudhchauhan/retail-store-inventory-forecasting-dataset)

**File:** `retail_store_inventory.csv`

**Features include:**
- `Date` — transaction date
- `Store ID`, `Product ID` — identifiers
- `Units Sold` — target variable
- `Demand Forecast` — pre-existing forecast baseline
- `Weather Condition` — categorical (encoded)
- `Seasonality` — categorical (encoded)
- `Region` — categorical (encoded)
- `Category` — product category (encoded)

> **Note:** The dataset is not included in this repository. Download it directly from the Kaggle link above and place `retail_store_inventory.csv` in the root project folder before running the notebook.

---

## Workflow

```
Raw CSV → Feature Engineering → Encoding → Train/Test Split → Scaling → Model Training → Evaluation → Hyperparameter Tuning → Feature Importance
```

### Steps in the Notebook

| Step | Description |
|------|-------------|
| 1 | Load dataset and inspect structure |
| 2 | Parse dates and extract Day, Month, Year, DayOfWeek features |
| 3 | One-hot encode categorical columns (Weather, Seasonality, Region, Category) |
| 4 | Drop non-numeric and identifier columns |
| 5 | Define features (X) and target (y = Units Sold) |
| 6 | Train/test split (80/20, random_state=42) |
| 7 | StandardScaler normalisation |
| 8 | Train and evaluate 6 regression models |
| 9 | Visualise model comparison, correlation heatmap, seasonal trends, category analysis |
| 10 | GridSearchCV hyperparameter tuning on Random Forest |
| 11 | Feature importance analysis |

---

## Models Compared

| Model | Notes |
|-------|-------|
| Random Forest Regressor | Best performer; tuned with GridSearchCV |
| Support Vector Regressor (SVR) | |
| Decision Tree Regressor | |
| K-Nearest Neighbors (KNN) | |
| Ridge Regression | |
| Lasso Regression | |

**Evaluation metrics:** MAE, RMSE, R² Score

---

## Visualisations

- Bar charts comparing MAE, RMSE, and R² across all 6 models
- Correlation heatmap of numerical features
- Boxplot of Units Sold across seasons
- Bar chart of average units sold by product category
- Feature importance plot (Random Forest)

---

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/retail-inventory-forecasting.git
cd retail-inventory-forecasting
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Download the dataset
Go to [this Kaggle page](https://www.kaggle.com/datasets/anirudhchauhan/retail-store-inventory-forecasting-dataset), download `retail_store_inventory.csv`, and place it in the root project folder.

### 4. Run the notebook
Open `retail_inventory_code.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab and run all cells.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| Pandas | Data loading, transformation, feature engineering |
| NumPy | Numerical operations |
| Scikit-learn | ML models, scaling, GridSearchCV, metrics |
| Matplotlib | Visualisation |
| Seaborn | Statistical plots |

---

## Project Structure

```
retail-inventory-forecasting/
│
├── retail_inventory_code.ipynb   # Main notebook
├── requirements.txt              # Python dependencies
└── README.md                     # This file
```

---

## Author

**Prashamsa Thandra**  
MSc Business Analytics — University of Galway  
[LinkedIn](https://www.linkedin.com/in/prashamsa-thandra-618763204/) | [Email](mailto:prashamsathandra@gmail.com)
