### Technology Stock Price Classification Using Quarterly Financial Indicators

**Author:** Rishi Maranabasari

#### Executive summary

This project investigates whether quarterly financial indicators can be used to classify technology stock prices into discrete tiers (low, medium, high). Using the Yahoo Finance API, quarterly income statements, balance sheets, and historical stock prices were collected for 20 major tech companies, yielding 116 quarterly observations. Through extensive feature engineering — including lagged values, rolling statistics, quarter-over-quarter and year-over-year changes, derived ratios, interaction features, and seasonality encodings — the dataset was expanded to 28 features. A Random Forest Classifier with GridSearchCV (5-fold cross-validation) was trained as a baseline model, achieving **75% accuracy** with best hyperparameters of `max_depth=10` and `n_estimators=200`. Key features correlated with stock price include PE Ratio, Quick Ratio, and Current Ratio.

#### Rationale

Data-driven approaches to capital allocation in the technology sector can move investors and analysts beyond intuition and subjective judgment. Understanding which quarterly financial indicators most strongly relate to stock price levels enables more systematic evaluation of tech companies, supports portfolio construction decisions, and provides quantitative frameworks for assessing company health across earnings cycles.

#### Research Question

How do quarterly financial indicators — such as revenue growth, gross margin, ROA, ROE, debt-to-equity, current ratio, quick ratio, and PE ratio — relate to stock price levels for major technology companies, and can we accurately classify stock prices into low, medium, and high tiers based on these metrics?

#### Data Sources

- **Yahoo Finance API (`yfinance`)**: Quarterly income statements (`get_income_stmt`), balance sheets (`get_balance_sheet`), and historical daily stock prices for 20 technology tickers: AAPL, MSFT, AMZN, GOOGL, NVDA, META, AMD, TSLA, NFLX, ADBE, CRM, SHOP, ZS, NOW, HOOD, DDOG, CRWD, PLTR, PANW, FSLR.

#### Methodology

1. **Data Collection**: Fetched quarterly financial statements and nearest-date stock prices for each company via `yfinance`.
2. **Feature Engineering**: Engineered 28 features across five categories:
   - Lagged and rolling features (e.g., `revenue_growth_lag_1`, `stock_price_rolling_mean`, `stock_price_rolling_std`)
   - Quarter-over-quarter and year-over-year changes (e.g., `revenue_growth_qoq`, `stock_price_yoy`)
   - Derived ratios (e.g., `profit_margin`, `liquidity_ratio`, `debt_to_asset`)
   - Interaction features (e.g., `roa_roe_interaction`, `debt_to_equity_roa`)
   - Seasonality adjustments (quarter indicator, `revenue_yoy_seasonality`)
3. **Target Variable**: Stock prices binned into three categories — low (0–100), medium (100–200), high (200+).
4. **Modeling**: Random Forest Classifier with a scikit-learn pipeline (preprocessing, `StandardScaler`, `RandomForestClassifier`), tuned via `GridSearchCV` with 5-fold cross-validation over `max_depth` [3, 5, 10] and `n_estimators` [50, 100, 200].

#### Results

The Random Forest baseline model achieved the following:

- **Overall Accuracy**: 75%
- **Best Hyperparameters**: `max_depth=10`, `n_estimators=200`

| Class  | Precision | Recall | F1-Score | Support |
|--------|-----------|--------|----------|---------|
| High   | 0.80      | 0.80   | 0.80     | 10      |
| Low    | 0.33      | 0.50   | 0.40     | 2       |
| Medium | 0.82      | 0.75   | 0.78     | 12      |

- **Key correlated features**: PE Ratio, Quick Ratio, Current Ratio, and several engineered rolling/lagged features.
- The model performs well on the high and medium classes but has limited precision on the low class due to small sample size (2 test observations).

#### Next steps

- Train and evaluate additional models: **Gradient Boosting, XGBoost, SVM, KNN, and Logistic Regression**.
- Compare all models using accuracy, precision, recall, F1-score, and ROC AUC.
- Analyze feature importance across the best-performing models.
- Address class imbalance in the low category through resampling or adjusted class weights.
- Present conclusions, future work, and the full capstone report.

#### Outline of project

- [Notebook 1: EDA and Baseline Model](Capstone-EDA.ipynb)

##### Contact and Further Information

Rishi Maranabasari
