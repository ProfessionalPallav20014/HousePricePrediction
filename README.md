# House Price Prediction & Model Evaluation

An analysis and comparison of predictive modeling techniques on a real estate dataset, discovering unexpected structural trends and architectural feature impacts on housing valuations.

## 📊 Executive Summary & Key Insights

Based on a clean, structured real estate dataset containing **545 properties and 13 distinct features** (zero nulls, zero duplicates), this project explores the core drivers behind property valuations. The target market prices exhibit a classic right-skewed distribution, peaking primarily between 3.5M and 4.5M, with high-end luxury outliers extending up to 13M.

### Key Takeaways:
1. **Dominant Valuation Drivers:** Total livable area (square footage) and the number of bathrooms emerged as the top two features heavily influencing house prices.
2. **The "Utility vs. Layout" Surprise:** The number of stories has a noticeably smaller impact on pricing than the number of bathrooms. This indicates that buyers heavily prioritize immediate functional utility and plumbing infrastructure over vertical architectural multi-story layouts. 
3. **The Shocking Performance Reveal:** In a major performance reversal, a simple **Linear Regression** baseline outperformed a much more sophisticated **Random Forest Regressor** ensemble ($R^2$ of 65.3% vs 61.0%). 

---

## 📈 Model Performance Comparison

The models were evaluated using standard regression metrics, showing that the underlying data dynamics are fundamentally linear, causing the "stair-step" decision boundaries of the Random Forest to fall short.

| Metric | Linear Regression (LR) | Random Forest (RF) |
| :--- | :---: | :---: |
| **Mean Absolute Error (MAE)** | 970,043.40 | 1,025,824.38 |
| **Root Mean Squared Error (RMSE)** | 1,324,506.96 | 1,404,074.82 |
| **$R^2$ Score (Accuracy)** | **65.29%** | **61.00%** |

### Why did Linear Regression win?
* **Linearity of the Domain:** The core features scale continuously and smoothly with price. Random Forest splits continuous space into jagged, step-wise thresholds, introducing localized errors.
* **Extrapolation Limitation:** As seen in evaluation plots, properties priced above 8M (luxury outliers) are capped or heavily under-predicted by Random Forest because tree-based models cannot extrapolate beyond the maximum value seen in their training splits. Linear Regression gracefully follows its continuous line ($y = mx + c$) outward.

---

## 💼 Strategic Business Recommendation

For a real estate investment or development enterprise seeking to optimize capital allocations:
* **Focus on Footprints over Floors:** Prioritize acquisitions or renovation projects directly aimed at expanding livable ground square footage and adding functional bathrooms.
* **Baseline Forecasting:** Rely on the robust linear baseline for long-term real estate valuation and trend forecasting, as complex ensemble metrics can overfit localized transactional noise in standard suburban housing markets.
