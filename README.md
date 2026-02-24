# Trader Performance vs Market Sentiment

## Objective

Analyze how Bitcoin market sentiment (Fear/Greed Index) influences trader behavior and performance on Hyperliquid. The goal is to uncover regime-based behavioral patterns and derive actionable trading strategy recommendations.


# Part A – Data Preparation

## Dataset Overview

- Fear & Greed dataset: 2,644 daily observations  
- Historical trades dataset: 211,224 trade-level records  

## Data Cleaning & Processing

- Verified missing values and duplicate records.
- Converted timestamp columns to datetime format.
- Aggregated trade-level data to daily account-level metrics.
- Merged daily trader metrics with daily sentiment classification.
- Confirmed proper alignment between sentiment and trading dates.

## Engineered Daily Metrics

The following daily per-account features were created:

- **daily_pnl** – Total realized profit/loss per account per day  
- **win_rate** – Proportion of profitable trades per day  
- **trade_count** – Number of trades executed per day  
- **avg_size_usd** – Average position size per day  
- **long_ratio** – Proportion of long trades (directional bias)  
- **pnl_std** – Daily PnL volatility proxy  

Note: The dataset did not contain leverage information; therefore leverage distribution analysis was excluded.



# Part B – Analysis

## 1. Performance Across Sentiment Regimes

Performance varies significantly across market sentiment regimes:

- Frequent traders generated the highest average daily PnL during Fear regimes.
- Infrequent traders performed strongest during Extreme Greed regimes.
- PnL volatility increases during extreme sentiment conditions.

This indicates that trader performance is regime-dependent and varies by activity level.

![PnL by Sentiment](./output/pnl_by_sentiment.png)

## 2. Behavioral Changes Across Sentiment

Trader behavior shifts across sentiment regimes:

- Trade frequency increases during Greed regimes.
- Long bias rises during Greed and Extreme Greed periods.
- Position sizing behavior varies with sentiment intensity.

This confirms that sentiment influences risk-taking and directional positioning.



## 3. Trader Segmentation

Two segmentation frameworks were applied:

### A. Frequent vs Infrequent Traders
- Frequent traders outperform in volatile (Fear) regimes.
- Infrequent traders benefit more from strong bullish momentum (Extreme Greed).

### B. Consistent vs Inconsistent Traders
- Consistent traders maintain relatively stable performance across regimes.
- Inconsistent traders show higher volatility and greater sensitivity to sentiment extremes.



# Key Insights

### Insight 1 – Volatility Advantage in Fear Regimes
Frequent traders generate their highest average daily PnL during Fear regimes (~8,672), outperforming their performance in Greed regimes (~5,494).

This suggests that active traders may be better equipped to exploit volatility and price dislocations during fearful market conditions rather than relying on bullish momentum.

### Insight 2 – Momentum Dependence in Extreme Greed
Infrequent traders perform strongest during Extreme Greed (~5,800 average daily PnL) but significantly underperform during standard Greed and Fear regimes.

This indicates reliance on strong directional momentum rather than adaptive trading behavior.

### Insight 3 – Sentiment-Driven Risk Behavior
Trade frequency and long bias increase during Greed regimes, demonstrating optimism-driven risk expansion.

However, profitability does not increase proportionally, suggesting that higher participation during Greed may reflect emotional positioning rather than disciplined strategy.



# Part C – Actionable Strategy Recommendations

### Strategy Rule 1 – Regime-Based Capital Allocation

During Fear regimes:
- Increase capital allocation to Frequent traders.
- Reduce exposure to Infrequent traders.

During Neutral regimes:
- Maintain balanced exposure.



### Strategy Rule 2 – Momentum Activation Filter

During Extreme Greed regimes:
- Allow increased participation from Infrequent traders.
- Cap average position size to control drawdown risk during sharp reversals.

These rules align trader segmentation with prevailing market sentiment to improve risk-adjusted performance.



# How to Run

## 1. Clone the Repository

git clone <your-repo-link>
cd Trader-Performance-vs-Sentiment

## 2. Install Dependencies

pip install pandas numpy matplotlib seaborn scikit-learn

## 3. Open the Notebook

Navigate to:

notebook/analysis.ipynb


## 4. Execute

Run all cells sequentially from top to bottom.

The notebook will:
- Load and clean the datasets
- Generate daily trader metrics
- Perform sentiment-based analysis
- Produce charts and summary tables



# Conclusion

This analysis demonstrates that trader performance and behavior are sentiment-dependent and segment-specific. Incorporating regime awareness into trader allocation and strategy design can improve capital efficiency and risk management on Hyperliquid.

