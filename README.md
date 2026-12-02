# Buy Low, Freeze, Sell High: Seasonal Price Arbitrage

Strawberry prices swing with the seasons. If you buy in-season, freeze them at $0.20 a pint per month, and sell later, **when should you buy and sell, and how much could go wrong?**

📓 [Notebook](price_arbitrage_forecaster.ipynb)

## Approach
1. **Backtest:** trained a seasonal model on 2020–2024 monthly prices and predicted 2025, then checked that residuals were centered near zero (no missed trend)
2. **Forecast:** refit on 2020–2025 and forecast all 12 months of 2026
3. **Optimize:** scored every buy/sell month pair, including freezing costs, to maximize expected profit
4. **Risk check:** re-priced the best plan with sell prices one backtest standard deviation off

## Result
Best plan: **buy in July, sell in December, for an expected profit of about $121K, give or take $38K** at one standard deviation of forecast error. That's a reminder that a profitable plan on paper still carries real risk.

**Skills:** time-series forecasting · backtesting · decision analysis under uncertainty

<sub>Built for AI in the Field (DX704), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026. Problem setup, simulators, and datasets provided by the course.</sub>
