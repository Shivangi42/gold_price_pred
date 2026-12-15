# 🥇 Gold Price Prediction Using Machine Learning

## 📌 Project Overview

Gold Price Prediction is a Machine Learning project that aims to predict gold prices based on financial and economic indicators.

The project uses historical market data, including the S&P 500 Index (SPX), Gold ETF (GLD), Crude Oil ETF (USO), Silver ETF (SLV), and EUR/USD exchange rates to understand the factors influencing gold prices.

A regression-based Machine Learning approach is used to analyze relationships between these variables and predict gold prices.

## 🎯 Project Objectives

- Analyze historical gold price data.
- Understand relationships between gold prices and other financial indicators.
- Perform Exploratory Data Analysis (EDA).
- Identify important features affecting gold prices.
- Apply data preprocessing and feature selection techniques.
- Train and evaluate Machine Learning regression models.
- Predict gold prices using relevant financial indicators.

## 🛠️ Technologies & Libraries

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Development Environment:** Jupyter Notebook

## 📊 Dataset Description

The dataset contains 2,290 records and five numerical columns.

| Feature | Description |
|---|---|
| SPX | S&P 500 stock market index |
| GLD | Gold ETF price (Target Variable) |
| USO | United States Oil Fund ETF |
| SLV | Silver ETF |
| EUR/USD | Euro to US Dollar exchange rate |

### Dataset Statistics

| Statistic | SPX | GLD | USO | SLV | EUR/USD |
|---|---:|---:|---:|---:|---:|
| Count | 2290 | 2290 | 2290 | 2290 | 2290 |
| Mean | 1654.32 | 122.73 | 31.84 | 20.08 | 1.284 |
| Std | 519.11 | 23.28 | 19.52 | 7.09 | 0.132 |
| Min | 676.53 | 70.00 | 7.96 | 8.85 | 1.039 |
| Max | 2872.87 | 184.59 | 117.48 | 47.26 | 1.599 |

## 🔍 Project Workflow

1. **Data Collection:** Load the historical gold price dataset.
2. **Data Exploration:** Understand dataset structure, dimensions, and statistical information.
3. **Data Preprocessing:** Check for missing values and prepare the data.
4. **Exploratory Data Analysis:** Visualize distributions and relationships between financial indicators.
5. **Correlation Analysis:** Examine correlations between independent variables and gold prices.
6. **Feature Selection:** Identify relevant features for prediction.
7. **Train-Test Split:** Divide the dataset into training and testing sets.
8. **Model Training:** Train regression models.
9. **Model Evaluation:** Evaluate prediction performance using regression metrics.

## 📈 Machine Learning Approach

This project focuses on regression because the target variable, GLD, represents a continuous gold ETF price.

The objective is to learn relationships between the financial indicators and the target variable.

## 📏 Model Evaluation Metrics

The model can be evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

## 💡 Key Learnings

- Understanding financial market datasets.
- Performing Exploratory Data Analysis.
- Applying correlation analysis.
- Identifying relationships between financial indicators.
- Implementing regression-based Machine Learning.
- Evaluating model performance.

## 📁 Project Structure

```text
Gold-Price-Prediction/
│
├── gold_price_prediction.ipynb
├── gld_price_data.csv
├── README.md
└── requirements.txt
```

*Adjust the structure according to your actual repository.*

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd Gold-Price-Prediction
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the Jupyter Notebook**

```bash
jupyter notebook
```

## 👩‍💻 Author

**Shivangi Soni**

GitHub: [Shivangi42](https://github.com/Shivangi42)

---

⭐ If you find this project useful, consider giving it a star!
