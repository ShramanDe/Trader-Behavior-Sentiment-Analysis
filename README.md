# Trader Performance vs Market Sentiment

## Objective
Analyze how Bitcoin market sentiment (Fear & Greed Index) influences trader behavior and performance on Hyperliquid.

---

## Datasets
- Bitcoin Fear & Greed Index (daily sentiment)
- Hyperliquid historical trader data

---

## Methodology
1. Cleaned and aligned trader and sentiment data at daily level
2. Computed per-trader daily metrics (PnL, win rate, trade frequency)
3. Compared performance and behavior across Fear vs Greed regimes
4. Segmented traders based on frequency and consistency
5. Derived sentiment-aware strategy rules

---

## Key Insights
- Trader performance differs significantly between Fear and Greed days
- Frequent traders outperform during Greed sentiment
- Inconsistent traders incur higher losses during Fear regimes

---

## Strategy Recommendations
1. Increase trade frequency only during Greed days for frequent traders
2. Restrict exposure for inconsistent traders during Fear sentiment

---

## How to Run
1. Clone the repository
2. Install dependencies: pandas, numpy, matplotlib, seaborn
3. Open `notebook/Primtrade.ipynb`
4. Run all cells top to bottom
