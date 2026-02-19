# Hyperliquid Trader Behavior & Market Sentiment Analysis

## Overview
Analysis of how Bitcoin Fear/Greed sentiment relates to trader 
behavior and performance on Hyperliquid.

## Datasets
- fear_greed_index.csv — Daily Bitcoin Fear/Greed Index
- historical_data.csv — Hyperliquid historical trader data (211,224 rows)

## How to Run
1. Install requirements: pip install pandas numpy matplotlib seaborn
2. Place both CSV files in the same folder as solution.ipynb
3. Open solution.ipynb in Jupyter Notebook
4. Run all cells top to bottom

## Key Findings
1. Fear days generate higher average PnL than Greed days
2. Traders are structurally SHORT across all sentiment conditions
3. Frequent traders outperform most during Fear days
4. Greed days carry the biggest blowup risk (largest losses)
5. Winners stay profitable across ALL sentiment regimes

## Strategy Recommendations
1. Experienced traders should stay active on Fear days
2. Reduce position size on Greed days to avoid blowups
3. Maintain short bias as default positioning