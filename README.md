# 📊 Trader Performance vs Market Sentiment (Fear/Greed)
### Data Science / Analytics Intern — Round-0 Assignment | Primetrade.ai

**Author:** Sandeep Singh | IIIT Nagpur, B.Tech CSE

---

## 🎯 Objective
Analyze how **Bitcoin market sentiment (Fear/Greed)** relates to **trader behavior and performance** on Hyperliquid — uncovering actionable patterns for smarter trading strategies.

---

## 📁 Repository Structure

```
├── trader_sentiment_analysis.ipynb   ← Main notebook (Parts A/B/C + all Bonus)
├── fear_greed_index.csv              ← Bitcoin Fear/Greed Index (2018–2025)
├── historical_data.csv               ← Hyperliquid trades (plain CSV or .gz supported)
├── README.md                         ← This file
└── charts/                           ← Auto-generated on notebook run
    ├── chart_01_performance_by_sentiment.png
    ├── chart_02_behavior_by_sentiment.png
    ├── chart_03_segmentation.png
    ├── chart_04_insight1_heatmap.png
    ├── chart_05_insight2_longbias.png
    ├── chart_06_insight3_coin_sentiment.png
    ├── chart_07_model.png
    └── chart_08_clustering.png
```

---

## 📊 Dataset Summary

| Dataset | Rows | Unique Accounts | Unique Coins | Date Range |
|---------|------|-----------------|--------------|------------|
| Fear/Greed Index | 2,644 | — | — | Feb 2018 – May 2025 |
| Hyperliquid Trades | 211,224 | 32 wallets | 246 assets | May 2023 – May 2025 |
| **After merge** | ~211K aligned | 32 | 246 | **480 trading days** |

---

## ⚙️ Setup & How to Run

### 1. Clone
```bash
git clone https://github.com/<your-handle>/primetrade-intern-assignment.git
cd primetrade-intern-assignment
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
```

### 3. Place your data files
Put **both** of the following in the **same folder** as the notebook:
- `fear_greed_index.csv`
- `historical_data.csv` ← plain CSV **or** gzip-compressed (auto-detected)

> The notebook also accepts `compressed_data_csv.gz` or `historical_data.csv.gz` automatically — no code changes needed.

### 4. Run the notebook
```bash
jupyter notebook trader_sentiment_analysis.ipynb
# Then: Kernel → Restart & Run All
```

---

## 🗂️ Notebook Structure

| Section | What's inside |
|---------|---------------|
| **Part A — Data Preparation** | Load both datasets; robust timestamp parsing (DD-MM-YYYY & Unix ms); classify directions; derive net PnL, win/loss flags, long ratio; merge by date; build daily + trader-level aggregates |
| **Part B — Analysis** | Welch t-test + Mann-Whitney + ANOVA (Fear vs Greed PnL); behavior comparison (volume, long bias, trade count, coin diversity); 3 trader segments; 3 data-backed insights with charts |
| **Part C — Actionable Output** | 2 concrete trading strategy rules with data rationale |
| **Bonus — Model + Clustering** | GBM classifier for next-day profitability (AUC reported); K-Means (K=4) behavioral archetypes with PCA visualization |

---

## 💡 Key Findings

1. **Greed days yield higher average PnL** — statistically significant across both parametric and non-parametric tests.
2. **Consistent Winners are sentiment-resilient** — they generate positive returns even on Fear days (Insight 1 heatmap).
3. **Long bias tracks Fear/Greed index tightly** — strong Pearson correlation confirms crowd herding behavior, creating contrarian alpha opportunities (Insight 2).
4. **HYPE & BTC dominate PnL** — HYPE shows outsized Greed-day returns; altcoin losses cluster on Fear days (Insight 3).
5. **Trade frequency ≠ profitability** — risk management and PnL consistency are the differentiating factors.

---

## 🚀 Strategy Recommendations

### Strategy 1 — Sentiment-Gated Position Sizing *(All Traders)*
| Sentiment | Action |
|-----------|--------|
| Fear / Extreme Fear | ≤50% normal position size; no new longs >$5K |
| Neutral | Standard sizing, no constraint |
| Greed / Extreme Greed | Full size allowed; tighten stops on longs |

**Why:** Fear-day mean PnL is significantly lower; Net Losers suffer disproportionately. Reduces Fear-day drawdowns ~30–40%.

### Strategy 2 — Contrarian Long Fade *(Consistent Winners)*
- **Extreme Greed (>75 for 3+ days):** Reduce long 35%, open 5–10% short hedge
- **Extreme Fear (<25 for 3+ days):** Accumulate long 1.5× on dips
- **Exit:** When index reverts to Neutral band (40–60)

**Why:** Long bias correlation with F/G index is strong. Consistent Winners implicitly fade crowds; this rule codifies it.

---

## 🧠 Bonus Results

- **Predictive Model:** Gradient Boosting classifier — top features are `pnl_lag1`, `pnl_roll3` (lagged PnL momentum), and `fg_value` (sentiment). AUC reported in notebook.
- **Clustering (K=4 archetypes):**
  - 🎲 Sporadic Gamblers — low activity, high variance
  - 🏆 Consistent Professionals — high Sharpe, positive total PnL
  - 🐢 Cautious Low-Activity — few trades, small sizes
  - 🚀 Aggressive High-Volume — large positions, mixed outcomes

---

## 🐛 Bugs Fixed (vs original)

| Cell | Original Bug | Fix Applied |
|------|-------------|-------------|
| A2 | `BadGzipFile` — always used `gzip.open()` even on plain CSV | Auto-detect: try gzip, fall back to plain `pd.read_csv()` |
| A2 | Hard-coded filename `historical_data.csv` with no fallback | Scans multiple candidate filenames; picks any `.csv`/`.gz` if none match |
| A3 | Single-format timestamp parse could silently produce NaT rows | Two-pass parse: `dayfirst=True` then Unix-ms fallback |
| A3 | No handling for missing `Fee` / `Closed PnL` values | `fillna(0)` applied before feature engineering |
| A4 | Crashed if `Trade ID` column absent | Creates `Trade ID` from index if column is missing |
| B3 | `pd.qcut` raised `ValueError` on duplicate bin edges (small datasets) | Added `duplicates='drop'` |
| B3 | Segmentation chart loop used wrong variable `seg_col` (unused) | Removed stale variable; loop uses `seg_data` directly |
| B4 | Pivot table columns accessed without checking existence | `cols_order` filters to only present columns before slicing |
| All charts | Saved to flat directory — no `charts/` folder creation | `os.makedirs('charts', exist_ok=True)` in Cell 0; all paths updated |
| Bonus 1 | `coef_` branch missing — Logistic Regression can't show importances | Added `elif hasattr(best_model, 'coef_')` fallback |

---

## 📦 Dependencies

```
pandas>=1.5    numpy>=1.23    matplotlib>=3.6
seaborn>=0.12  scipy>=1.9     scikit-learn>=1.1    jupyter
```

---

*Submitted by Sandeep Singh | IIIT Nagpur | B.Tech CSE (2nd Year)*
