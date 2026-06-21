A research notebook that builds two **smart-beta portfolio construction methods** on
end-of-day equity data and measures how well each tracks a market-cap-weighted index.
Part 1 weights stocks by dividend yield (_an alternative-weighting smart-beta ETF_); Part 2
solves a convex optimization that minimizes portfolio variance while staying close to the
index (_a minimum-volatility ETF_). The dataset is end-of-day data from Quotemedia.  

> Conclusion: I learned the two main ways to build a smart-beta fund, re-weighting an
> index by a fundamental signal versus optimizing weights directly, and how to express
> index-tracking as a convex objective that trades portfolio variance against distance
> from the benchmark. Furthermore, I judged a portfolio not just by returns but by its
> tracking error and rebalancing turnover.  

## What it does

**Part 1: Smart Beta Portfolio (dividend-weighted)**  
1. **Simulated index**: build a market-cap-style benchmark by weighting stocks on daily dollar volume (`generate_dollar_volume_weights`).  
2. **Dividend weighting**: weight the ETF by each stock's total dividend yield over time (`calculate_dividend_weights`).  
3. **Returns**: compute per-stock returns and roll them up into index/ETF returns (`generate_returns`, `generate_weighted_returns`).  
4. **Performance vs. index**: cumulative returns and the annualized **tracking error** between ETF and benchmark (`calculate_cumulative_returns`, `tracking_error`).  

**Part 2: Portfolio Optimization (minimum-volatility)**  
5. **Covariance**: estimate the covariance matrix of returns for the portfolio variance (`get_covariance_returns`).  
6. **Convex optimization**: with cvxpy, minimize `xᵀPx + λ‖x − index‖₂` subject to long-only, fully-invested weights, balancing low variance against tracking the index (`get_optimal_weights`).  
7. **Rebalancing**: re-optimize on a rolling look-back window every *n* days (`rebalance_portfolio`).  
8. **Turnover cost**: measure the annualized portfolio turnover from rebalancing (`get_portfolio_turnover`).  

## Selected results

All charts are interactive **Plotly** figures saved under [`graphs/`](graphs), open the
HTML files in a browser to zoom, pan, and hover.

**Index vs. ETF weights**: the dollar-volume index weights ([`IndexWeights.html`](graphs/IndexWeights.html))
and the dividend-weighted ETF weights ([`ETFWeights.html`](graphs/ETFWeights.html)), each
shown as a ticker-by-date heatmap so you can see where the two weighting schemes diverge.

**Returns**: per-stock closing returns ([`CloseReturns.html`](graphs/CloseReturns.html))
and the weighted index ([`IndexReturns.html`](graphs/IndexReturns.html)) and ETF
([`ETFReturns.html`](graphs/ETFReturns.html)) returns as heatmaps, used to compare
performance and read off the tracking error.

**Covariance structure**: the return covariance/correlation matrix rendered with
dendrograms ([`CovarianceReturnsCorrelationMatrix.html`](graphs/CovarianceReturnsCorrelationMatrix.html)),
surfacing clusters of stocks that move together, the structure the optimizer exploits to
minimize variance.

## Run it

Open the notebook for the full walkthrough, code, and interactive Plotly charts:

```bash
pip install -r requirements.txt
jupyter notebook smart_beta_and_portfolio_optimization.ipynb
```

> **Used:** python · pandas · numpy · cvxpy · scipy · plotly

See [`smart_beta_and_portfolio_optimization.ipynb`](smart_beta_and_portfolio_optimization.ipynb) for the complete analysis.
